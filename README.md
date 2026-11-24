# vacio

Este repositorio guarda, una vez por día hábil, el ancla de una cadena de hashes SHA-256.

Cada ancla es un archivo `anchors/AAAA-MM-DD.json` con:

- `anchor_date`: el día del ancla;
- `last_seq` y `last_chain_hash`: el número y el hash de la última fila de la cadena ese día;
- `genesis` y `genesis_hash`: el punto de partida (el `prev_hash` de la fila 1 es el SHA-256 del génesis);
- `spec_version` y `algoritmo`: cómo se calcula cada hash.

Al lado de cada ancla está su prueba de [OpenTimestamps](https://opentimestamps.org) (`anchors/AAAA-MM-DD.json.ots`): la ata a un bloque de
Bitcoin y demuestra que el archivo existía ese día.

## Verificación

1. Se recorren las filas publicadas por `seq`. En cada una, `chain_hash = sha256(prev_hash || JSON canónico de la fila sin prev_hash ni
   chain_hash)` (claves ordenadas, sin espacios, UTF-8). La primera usa `prev_hash = sha256(genesis)`; las demás, el `chain_hash` de la anterior.
2. La fila `last_seq` tiene que tener ese mismo `last_chain_hash`. Si lo tiene, ninguna fila anterior a esa fecha cambió, apareció ni
   desapareció después.
3. La prueba de tiempo: `ots verify anchors/AAAA-MM-DD.json.ots`.

No hay señales ni datos de operación acá: sólo las anclas.
