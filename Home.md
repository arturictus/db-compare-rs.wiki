Welcome to the db-compare-rs wiki!

## How to get missing rows for a single table

### Missing and Extra rows

```shell
db-compare --db1 $MASTER --db2 $REPLICA --jobs all_columns --tables users --diff-file tmp/master_to_replica_all_users.diff
```
#### Patters to filter the type of changes

- Removed in replica: `^-\s`
- Added in replica: `^+\s`
- Existing in both but changed: `^>\s`

##### Commands

All the examples are with a removed type of change, `^-\s`.

- Count rows

```shell
cat tmp/master_to_replica_all_users.diff | grep -e '^-\s' | wc -l
```

- Get the ids

```shell
cat tmp/master_to_replica_all_users.diff | grep -e '^-\s' | grep -o 'id\":\d*' | grep -o '\d*'
```