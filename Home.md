## Jobs


## Format and File manipulation

### Split into independent files per `job`-`table`

```shell
csplit tmp/master_to_replica_all_users.diff '/@@ #start#/'
```

### Missing and Added rows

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

- Split files with a pattern

You can use the `csplit` command in shell script to split a file into multiple files based on a regex pattern. Here's an example command:

```
csplit {{filename}} '/{{regex_pattern}}/' '{*}'
```

This command will split the file `filename` into multiple files based on the regex pattern `regex_pattern`. The `'{*}'` argument tells `csplit` to split the file as many times as possible.

For example, if you have a file called `data.txt` with the following contents:

```
apple
banana
cherry
date
elderberry
```

And you want to split it into multiple files based on the letter "b", you can use the following command:

```
csplit data.txt '/b/' '{*}'
```

This will create four new files: `xx00` (containing "apple"), `xx01` (containing "banana"), `xx02` (containing "cherry" and "date"), and `xx03` (containing "elderberry").