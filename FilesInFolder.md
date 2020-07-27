# FilesInFolder

A files in folder argument, which is tagged by `!FilesInFolder` is an argument which loops through all files in the folder.

## Example use:

This example creates an argument named `argument_3`, which searches through the folder `test/resources/dummy_files` and lists all filenames with regex matches to `file_name_pattern_one_(.*).txt`. The capture group is saved in the metadata under the variable `chromosome`. 

```yaml
  - !FilesInFolder
    name: argument_3
    prefix: "-chromosome"
    folder: "test/resources/dummy_files"
    regexp_filter: "file_name_pattern_one_(.*).txt"
    metadata_rules:
      - !ExtractFromFileNameRegexpMetadata
        paths: [ chromosome ]
```

## Configuration Options

 - **name**: Specifies the name of the argument
 - **folder**: Specifies the folder to search
 - **regexp_filter**: If regexp_filter is specified, filenames will be matched to the regexp and only matching filenames will be added to the argument list.
 - **prefix**: (Optional) specifies a prefix for the argument value, usually some type of command-line flag
 - **metadata_rules**: (Optional) applicable metadata rules are
    - `!ExtractFromFileNameRegexpMetadata`


## Special Metadata Operations

 - **!ExtractFromFileNameRegexpMetadata**: If one or more regexp capture groups are included in `regexp_filter`, then these capture groups can be saved in the metadata. Specify a name key for each capture group in the `paths` option. 
 