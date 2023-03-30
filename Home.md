Welcome to the db-compare-rs wiki!

## How to get missing rows for a single table

### Missing and Extra rows

```shell
db-compare --db1 $MASTER --db2 $REPLICA --jobs all_columns --tables users --diff-file tmp/master_to_replica_all_users.diff
```


#### Count missing rows

```shell
cat tmp/master_to_replica_all_users.diff | grep -e '^-\s' | wc -l
```
#### Get the ids

```shell
cat tmp/master_to_replica_all_users.diff | grep -e '^-\s' | grep -o 'id\":\d*' | grep -o '\d*'
```