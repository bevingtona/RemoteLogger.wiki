# Postgres

```
[root@localhost data]# which psql
/usr/bin/psql
```

```
[root@localhost /]# find / -name psql
/usr/edb/as11/bin/psql
```

Connect to db:
```
psql -h localhost -p 5432 -d omineca_hydro -U USERNAME
```

List tables: 
```
\dt
```

List tables with details: 
```
\dt+
```

List tables with details: 
```
\d table_name
\d+ table_name
```

