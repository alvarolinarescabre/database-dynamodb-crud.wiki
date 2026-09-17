# Database — Tablas, claves primarias y operaciones CRUD básicas

## Objetivo

Crear una tabla DynamoDB con clave primaria compuesta, entender la diferencia entre **Partition Key** y **Sort Key**, y dominar las operaciones CRUD básicas vía CLI — sentando las bases conceptuales antes de entrar en índices secundarios y Streams.

## Claves primarias en DynamoDB

A diferencia de RDS (donde la clave primaria es solo un identificador único), en DynamoDB **la clave primaria determina cómo se distribuyen físicamente los datos** y qué consultas son eficientes:

| Tipo de clave | Composición | Uso típico |
|---|---|---|
| **Simple** (Partition Key only) | Solo `PK` | Acceso directo por un identificador único (ej. `usuario_id`) |
| **Compuesta** (Partition Key + Sort Key) | `PK` + `SK` | Agrupar y ordenar elementos relacionados bajo la misma partición (ej. todos los pedidos de un cliente, ordenados por fecha) |

**Regla práctica:** en DynamoDB, **la tabla se diseña en función de cómo se va a consultar**, no en función de cómo se modelarían las entidades en un diagrama entidad-relación tradicional. Es el cambio de mentalidad más grande al pasar de SQL a NoSQL, y esta práctica es donde empieza a notarse.

## Arquitectura de la práctica

```
Tabla DynamoDB: Practica2-Pedidos
    PK: cliente_id       (Partition Key)
    SK: pedido_id         (Sort Key)
    ─────────────────────────────────
    cliente_id=C001, pedido_id=P001, producto="Laptop", total=999.99
    cliente_id=C001, pedido_id=P002, producto="Ratón", total=25.50
    cliente_id=C002, pedido_id=P003, producto="Teclado", total=75.00
```

## Paso 1: Plantilla CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Practica 2 - Bases de Datos: DynamoDB - tablas, claves primarias y CRUD basico.

Resources:

  PedidosTable:
    Type: 'AWS::DynamoDB::Table'
    Properties:
      TableName: 'Practica2-Pedidos'
      BillingMode: 'PAY_PER_REQUEST'
      AttributeDefinitions:
        - AttributeName: 'cliente_id'
          AttributeType: 'S'
        - AttributeName: 'pedido_id'
          AttributeType: 'S'
      KeySchema:
        - AttributeName: 'cliente_id'
          KeyType: 'HASH'
        - AttributeName: 'pedido_id'
          KeyType: 'RANGE'
      PointInTimeRecoverySpecification:
        PointInTimeRecoveryEnabled: true
      SSESpecification:
        SSEEnabled: true
      Tags:
        - Key: Practica
          Value: 'BasesDatos-02'

Outputs:
  TableName:
    Value: !Ref PedidosTable
  TableArn:
    Value: !GetAtt PedidosTable.Arn
```

**Puntos clave de la plantilla:**

- **`BillingMode: PAY_PER_REQUEST`** (antes llamado "On-Demand") — se paga solo por las lecturas/escrituras reales, sin aprovisionar capacidad. Ideal para prácticas de laboratorio y cargas impredecibles; el modo `PROVISIONED` (con `ReadCapacityUnits`/`WriteCapacityUnits` fijos) es más económico solo con tráfico constante y predecible.
- **`AttributeDefinitions`** solo declara los atributos que **forman parte de alguna clave** (primaria o índice) — no es el "esquema" completo de la tabla. Esto sorprende a quien viene de SQL: DynamoDB es *schemaless* para el resto de atributos, cada ítem puede tener campos completamente distintos.
- **`HASH`** = Partition Key, **`RANGE`** = Sort Key — la terminología de CloudFormation usa los nombres internos de DynamoDB (herencia de versiones antiguas del servicio).
- **`PointInTimeRecoveryEnabled: true`** — el equivalente en DynamoDB al PITR de RDS: backups continuos con restauración a cualquier segundo de los últimos 35 días.

## Paso 2: Desplegar

```bash
aws cloudformation deploy --template-file practica2-dynamodb.yaml --stack-name Practica2-BasesDatos --region eu-west-1
```

## Paso 3: CREATE — Inserta elementos

```bash
TABLE_NAME=$(aws cloudformation describe-stacks --stack-name Practica2-BasesDatos --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='TableName'].OutputValue" --output text)

aws dynamodb put-item --table-name $TABLE_NAME --item '{
  "cliente_id": {"S": "C001"},
  "pedido_id": {"S": "P001"},
  "producto": {"S": "Laptop"},
  "total": {"N": "999.99"},
  "estado": {"S": "enviado"}
}' --region eu-west-1

aws dynamodb put-item --table-name $TABLE_NAME --item '{
  "cliente_id": {"S": "C001"},
  "pedido_id": {"S": "P002"},
  "producto": {"S": "Raton inalambrico"},
  "total": {"N": "25.50"},
  "estado": {"S": "pendiente"}
}' --region eu-west-1

aws dynamodb put-item --table-name $TABLE_NAME --item '{
  "cliente_id": {"S": "C002"},
  "pedido_id": {"S": "P003"},
  "producto": {"S": "Teclado mecanico"},
  "total": {"N": "75.00"},
  "estado": {"S": "enviado"}
}' --region eu-west-1
```

**Nota sobre la sintaxis `{"S": "..."}`, `{"N": "..."}`** — DynamoDB requiere especificar el tipo de dato explícitamente (`S`=String, `N`=Number, `B`=Binary, `BOOL`, `L`=List, `M`=Map, entre otros). Es distinto de JSON estándar; forma parte del "API nativo" de DynamoDB frente al formato simplificado que usan SDKs de alto nivel (boto3 `resource`, por ejemplo).

## Paso 4: READ — Consultas de tres tipos distintos

**4.1 — GetItem: acceso directo por clave primaria completa (el más eficiente posible)**

```bash
aws dynamodb get-item --table-name $TABLE_NAME --key '{
  "cliente_id": {"S": "C001"},
  "pedido_id": {"S": "P001"}
}' --region eu-west-1
```

**4.2 — Query: todos los pedidos de un cliente (usa solo la Partition Key)**

```bash
aws dynamodb query --table-name $TABLE_NAME \
  --key-condition-expression "cliente_id = :cid" \
  --expression-attribute-values '{":cid": {"S": "C001"}}' \
  --region eu-west-1
```

Esto devuelve **P001 y P002**, ambos pedidos de C001 — y es una operación eficiente porque DynamoDB solo necesita mirar dentro de una partición.

**4.3 — Scan: recorre TODA la tabla (evitar en producción salvo que sea imprescindible)**

```bash
aws dynamodb scan --table-name $TABLE_NAME --region eu-west-1
```

**Punto pedagógico crítico:** `Scan` lee **cada ítem de la tabla entera**, independientemente de cuántos resultados se necesiten — el coste crece linealmente con el tamaño de la tabla, no con el tamaño de la respuesta. En una tabla de producción con millones de ítems, un `Scan` puede ser lentísimo y carísimo. `Query` es casi siempre la herramienta correcta; `Scan` debería ser la excepción, no la norma. Este es el motivo de ser de los índices secundarios: permiten seguir usando `Query` eficiente incluso al consultar por atributos que no son la clave primaria.

## Paso 5: UPDATE — Modifica atributos sin sobrescribir el ítem completo

```bash
aws dynamodb update-item --table-name $TABLE_NAME \
  --key '{"cliente_id": {"S": "C001"}, "pedido_id": {"S": "P002"}}' \
  --update-expression "SET estado = :nuevo_estado" \
  --expression-attribute-values '{":nuevo_estado": {"S": "enviado"}}' \
  --region eu-west-1
```

Verifica el cambio:

```bash
aws dynamodb get-item --table-name $TABLE_NAME --key '{
  "cliente_id": {"S": "C001"},
  "pedido_id": {"S": "P002"}
}' --region eu-west-1 --query "Item.estado"
```

**Actualización condicional (evita condiciones de carrera):**

```bash
aws dynamodb update-item --table-name $TABLE_NAME \
  --key '{"cliente_id": {"S": "C001"}, "pedido_id": {"S": "P001"}}' \
  --update-expression "SET #t = :nuevo_total" \
  --condition-expression "estado = :estado_esperado" \
  --expression-attribute-names '{"#t": "total"}' \
  --expression-attribute-values '{":nuevo_total": {"N": "899.99"}, ":estado_esperado": {"S": "enviado"}}' \
  --region eu-west-1
```

Este `--condition-expression` es un patrón muy usado en producción: solo aplica el update si el estado actual coincide con lo esperado — evita que dos procesos concurrentes se pisen el uno al otro sin necesidad de bloqueos explícitos.

## Paso 6: DELETE

```bash
aws dynamodb delete-item --table-name $TABLE_NAME --key '{
  "cliente_id": {"S": "C001"},
  "pedido_id": {"S": "P001"}
}' --region eu-west-1 --query "Item.total"
```

Verifica que ya no existe:

```bash
aws dynamodb query --table-name $TABLE_NAME \
  --key-condition-expression "cliente_id = :cid" \
  --expression-attribute-values '{":cid": {"S": "C001"}}' \
  --region eu-west-1
```

Debería devolver `"Items": []` — vacío.

## Paso 7: BatchWriteItem — inserta varios ítems en una sola llamada

Útil para cargas iniciales de datos, evitando el overhead de múltiples llamadas API individuales:

```bash
cat <<'EOF' > /tmp/batch-items.json
{
  "Practica2-Pedidos": [
    {"PutRequest": {"Item": {"cliente_id": {"S": "C003"}, "pedido_id": {"S": "P004"}, "producto": {"S": "Monitor"}, "total": {"N": "199.00"}}}},
    {"PutRequest": {"Item": {"cliente_id": {"S": "C003"}, "pedido_id": {"S": "P005"}, "producto": {"S": "Webcam"}, "total": {"N": "45.00"}}}},
    {"PutRequest": {"Item": {"cliente_id": {"S": "C004"}, "pedido_id": {"S": "P006"}, "producto": {"S": "Auriculares"}, "total": {"N": "89.99"}}}}
  ]
}
EOF

aws dynamodb batch-write-item --request-items file:///tmp/batch-items.json --region eu-west-1
```

> ⚠️ `BatchWriteItem` tiene un límite de **25 ítems por llamada** y **400 KB por ítem** — para cargas masivas mayores se usa normalmente un script que trocee en lotes, o `AWS Data Pipeline`/`S3 import` para volúmenes muy grandes.

## Paso 8: Limpieza

```bash
aws cloudformation delete-stack --stack-name Practica2-BasesDatos --region eu-west-1
aws cloudformation describe-stacks --stack-name Practica2-BasesDatos --region eu-west-1
```