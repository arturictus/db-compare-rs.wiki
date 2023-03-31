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

## File manipulation utils

- remove empty lines:

> You can use the `sed` command to remove empty lines from a file. Here's an example command:

> ```shell
> sed -i '' '/^$/d' {{file_path}}
> ```

> This command uses the `sed` command with the `-i` flag to edit the file in place. The `''` argument is required on MacOS to specify that no backup file should be created. The regular expression `/^$/` matches empty lines, and the `d` command deletes them. The `{{file_path}}` parameter should be replaced with the path to the file you want to remove empty lines from.