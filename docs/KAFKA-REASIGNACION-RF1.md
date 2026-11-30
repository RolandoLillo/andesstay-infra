# Reasignación de réplicas para topics con RF=1

Procedimiento documentado, **no ejecutado** durante el ítem B. Aplicar solo con aprobación explícita.

`kafka-topics --create --if-not-exists` no modifica un topic que ya existe. Si `reservations.events` (o `reservations.activity`) fue creado con `RF=1`, se debe reasignar sus réplicas a los brokers `1,2,3`.

## Precondiciones

- Los 3 brokers (`kafka`, `kafka-2`, `kafka-3`) están `healthy`.
- El listener interno responde: `kafka-broker-api-versions --bootstrap-server localhost:29092`.
- Se acepta una ventana de reasignación con posible impacto en producción.

## 1. Estado actual

```bash
docker exec -it andesstay-kafka kafka-topics \
  --bootstrap-server localhost:29092 \
  --describe --topic reservations.events
```

## 2. Archivo de topics a mover

Crear `topics-to-move.json` en local:

```json
{"topics":[{"topic":"reservations.events"}],"version":1}
```

Copiarlo al contenedor:

```bash
docker cp topics-to-move.json andesstay-kafka:/tmp/topics-to-move.json
```

## 3. Generar el plan

```bash
docker exec -it andesstay-kafka kafka-reassign-partitions \
  --bootstrap-server localhost:29092 \
  --topics-to-move-json-file /tmp/topics-to-move.json \
  --broker-list "1,2,3" \
  --generate
```

Guardar el bloque `Proposed reassignment JSON` en `reassignment.json` y copiarlo:

```bash
docker cp reassignment.json andesstay-kafka:/tmp/reassignment.json
```

## 4. Ejecutar y verificar

```bash
docker exec -it andesstay-kafka kafka-reassign-partitions \
  --bootstrap-server localhost:29092 \
  --reassignment-json-file /tmp/reassignment.json \
  --execute

docker exec -it andesstay-kafka kafka-reassign-partitions \
  --bootstrap-server localhost:29092 \
  --reassignment-json-file /tmp/reassignment.json \
  --verify

docker exec -it andesstay-kafka kafka-topics \
  --bootstrap-server localhost:29092 \
  --describe --topic reservations.events
```

Repetir los pasos 1–4 para `reservations.activity` cambiando el nombre del topic. El resultado esperado es `ReplicationFactor:3` e `ISR` con al menos 2 réplicas (`min.insync.replicas=2`).
