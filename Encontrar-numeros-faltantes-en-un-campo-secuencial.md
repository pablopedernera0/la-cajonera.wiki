# Buscando el hueco

## El problema

La tabla 'entidades' tiene un campo no autonumérico secuencial, el que asociado con el campo 'tipo_entidad_id' debe respetar la correlativdad de los nros de legajo que se van asignando.

Durante la puesta en marcha del proyecto, se hizo una migración de los datos existentes en el anterior sistema hacia el nuevo.

Seguramente las fechas de corte entre la copia de seguridad para la migración y la puesta efectiva en funcionamiento del nuevo sistema no coincidieron, y hubo datos que no pasaron al nuevo sistema.


## La solución

Para buscar los datos faltantes, se usa la sigiente consulta SQL

<pre>
SELECT (t1.legajo + 1) as gap_starts_at,

       (SELECT MIN(t3.legajo) -1 FROM entidades t3 WHERE t3.legajo > t1.legajo AND t3.tipo_entidad_id = 1) as gap_ends_at

FROM entidades t1

WHERE NOT EXISTS (SELECT t2.legajo FROM entidades t2 WHERE t2.legajo = t1.legajo + 1 AND t2.tipo_entidad_id = 1) AND t1.tipo_entidad_id=1

HAVING gap_ends_at IS NOT NULL
</pre>



##Inspirado en https://intellipaat.com/community/16302/how-to-find-gaps-in-sequential-numbering-in-mysql