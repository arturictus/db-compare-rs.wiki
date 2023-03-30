Welcome to the db-compare-rs wiki!

## How to get missing rows for a single table

### Missing in Replica

```shell
db-compare --db1 $MASTER --db2 $REPLICA --jobs all_columns --tables users --diff-file tmp/master_to_replica_all_users.diff
```
### Missing in Master

```shell
db-compare --db1 $REPLICA --db2 $MASTER --jobs all_columns --tables users --diff-file tmp/replica_to_master_all_users.diff
```

### Count missing rows

```shell
cat tmp/master_to_replica_all_users.diff | grep -e '^-\s' | wc -l
```

### Get the list of id affected

```shell
cat tmp/master_to_replica_all_users.diff | grep -e '^-\s' | grep -o 'id\":\d*' | grep -o '\d*'
```