# Range

A range argument, which is tagged by `!Range` is an argument which loops through a range, which can be specified in multiple ways. The range can be specified as a range of integers, a list of values, a separate file listing values, or metadata keys.

## Example use:

The first example creates an argument named `argument_3`, which ranges between 1 and 22 (inclusive). The range values are saved in the metadata with name `chromosome`
```yaml
  - !Range
    name: argument_3
    prefix: "-chromosome"
    start: 1
    end: 23
    metadata_rules:
      - !SaveValueInMetadata
        [ path: chromosome ]
```

The first example creates an argument named `argument_3`, which ranges over the values `Heart, Liver, Brain_Amygdala, Whole_Blood`. The range values are saved in the metadata with name `tissue`
```yaml
  - !Range
    name: argument_4
    prefix: "-tissue"
    values:
      - Heart
      - Liver
      - Brain_Amygdala
      - Whole_Blood
    metadata_rules:
      - !SaveValueInMetadata
        [ path: tissue ]
```
## Configuration Options

 - **name**: Specifies the name of the argument
 - **start**: If integer range is desired, specify `start` and `end`. Like python ranges, `start` is included, but `end` is not.
 - **end**: If integer range is desired, specify `start` and `end`. Like python ranges, `start` is included, but `end` is not.
 - **values**: Specify a list of values
 - **file_list**: If the list of values is long, consider saving it into a separate file, one list entry per line, and specifying the filename here.
 - **keys_from_metadata_path**: Make the range as all of the keys from a certain metadata path.
 - **prefix**: (Optional) specifies a prefix for the argument value, usually some type of command-line flag
 - **metadata_rules**: (Optional) applicable metadata rules are
    - `!SaveValueInMetadata`


## Special Metadata Operations

 - **!ExtractFromFileNameRegexpMetadata**: If one or more regexp capture groups are included in `regexp_filter`, then these capture groups can be saved in the metadata. Specify a name key for each capture group in the `paths` option. 
 