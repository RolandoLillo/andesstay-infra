# Reasignación de réplicas para topics con RF=1

Procedimiento para migrar un clúster que hoy tiene topics con `RF=1` al cluster de 3 brokers. **No ejecutar en EC2 sin aprobación explícita** (se aplicaría en el ítem F).

## Riesgo

Los defaults nuevos (`default.replication.factor=3`, `offsets.topic.replication.factor=3`, `transaction.state.log.replication.factor=3`, `min.insync.replicas=2`) **no modifican topics ya creados**. `kafka-topics --create --if-not-exists` tampoco los cambia.

Si se sube `min.insync.replicas=2` mientras un topic sigue en `RF=1`, un productor con `acks=all` falla con `NotEnoughReplicas`; los commits de offsets a `__consumer_offsets` también fallan porque usan `acks=all`. Por eso el orden importa.

Afecta a:
- `reservations.events`
- `reservations.activity` si existe
- `__consumer_offsets` si existe
- `__transaction_state` si existe

Listar topics presentes:

```bash
docker exec -it andesstay-kafka kafka-topics --list \
  --bootstrap-server localhost:29092 | grep -E '^(reservations\.(events|activity)|__consumer_offsets|__transaction_state)$'
```

## Orden seguro

### Fase 1 — ampliar el cluster con `min.insync.replicas=1`

Desplegar los 3 brokers con la variable parametrizada en `1`:

```bash
export KAFKA_MIN_INSYNC_REPLICAS=1
docker compose --env-file .env -f apps/compose.yml up -d --no-deps zookeeper zookeeper-2 zookeeper-3 kafka kafka-2 kafka-3
```

Si el broker 1 cambia de listeners, recrearlo conservando `kafka_data`; no se pierden topics ni offsets.

Verificar que los 3 brokers responden por el listener interno:

```bash
docker exec -it andesstay-kafka kafka-broker-api-versions \
  --bootstrap-server kafka:29092,kafka-2:29092,kafka-3:29092
```

En esta fase los topics siguen en `RF=1`, pero `acks=all` y los commits de offsets continúan funcionando.

### Fase 2 — reasignar todos los topics a `RF=3`

Crear `topics-to-move.json` solo con los topics que existan:

```json
{"topics":[{"topic":"reservations.events"},{"topic":"reservations.activity"},{"topic":"__consumer_offsets"},{"topic":"__transaction_state"}],"version":1}
```

Generar y ejecutar el plan:

```bash
docker cp topics-to-move.json andesstay-kafka:/tmp/topics-to-move.json

docker exec -it andesstay-kafka kafka-reassign-partitions \
  --bootstrap-server localhost:29092 \
  --topics-to-move-json-file /tmp/topics-to-move.json \
  --broker-list "1,2,3" --generate
```

Esta versión no acepta `--replication-factor` (`joptsimple.UnrecognizedOptionException`). El bloque `Proposed reassignment JSON` conserva el RF actual: editar cada entrada `replicas` para que tenga 3 brokers (por ejemplo `[1,2,3]`) y `log_dirs` con tres `"any"`. Guardarlo como `reassignment.json`, copiarlo y aplicarlo:

```bash
docker cp reassignment.json andesstay-kafka:/tmp/reassignment.json

docker exec -it andesstay-kafka kafka-reassign-partitions \
  --bootstrap-server localhost:29092 \
  --reassignment-json-file /tmp/reassignment.json --execute

docker exec -it andesstay-kafka kafka-reassign-partitions \
  --bootstrap-server localhost:29092 \
  --reassignment-json-file /tmp/reassignment.json --verify
```

Verificar `RF=3` e `ISR` completo con `kafka-topics --describe` para cada topic, incluidos los internos.

### Fase 3 — subir `min.insync.replicas` a 2 con rolling restart

Quitar el override de la Fase 1 (o fijar `KAFKA_MIN_INSYNC_REPLICAS=2`) y recrear **un broker a la vez**:

```bash
export KAFKA_MIN_INSYNC_REPLICAS=2
for b in kafka kafka-2 kafka-3; do
  docker compose --env-file .env -f apps/compose.yml up -d --force-recreate --no-deps "$b"
  docker exec -it andesstay-kafka kafka-topics --describe \
    --bootstrap-server localhost:29092 --topic reservations.events
done
```

Tras cada broker, confirmar que el ISR tiene al menos 2 réplicas. Solo al finalizar los 3 se da por completada la migración.
