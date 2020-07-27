# ArgumentFromMetadata

An argument created from the metadata can be specified with the `!ArgumentFromMetadata` tag. This argument will range over all of the saved value(s) of the specified metadata path(s)
## Example use:

Here, we see two different range arguments saved to the metadata paths `chr` and `batch`. Then, the argument named `job_name` is constructed from both of these metadata paths. Because there are 22 values for `chr` and 100 values for `batch`, we can expect 220 values for `job_name`
```yaml
  - !Range
    name: argument_6
    prefix: "-chromosome"
    start: 1
    end: 23
    metadata_rules: [ !SaveValueInMetadata { path: chr }]

  - !Range
    name: argument_7
    prefix: "-sub_batch"
    start: 0
    end: 100
    metadata_rules: [ !SaveValueInMetadata { path: batch }]

  - !ArgumentFromMetadata
    name: job_name
    format_rule: "example-submission_chr-{chr}_batch-{batch}"
    sources: [ { path: chr, destination: chr },
               { path: batch, destination: batch } ]
```

## Configuration Options

 - **name**: Specifies the name of the argument
 - **sources**: Specifies which metadata paths to use, and the destination variable name for `format_rule`
 - **prepend**: (Optional) if specified, will prepend a filepath to `<value>`. The behavior is very similar to `os.path.join(<prepend>, <value>)`.
 - **format_rule**: (Optional) A formattable string that will be filled with the destination parameters from `sources`.
 - **options**: (Optional) specify pre-loaded metadata options (???)
 - **options_from_metadata_path**: (Optional) behavior is like that of `options` but from pre-saved metadata (???)
 - **sub_key**: (Optional) use to specify a sub-key with `options` or `options_from_metadata_path`
 - **keys_from_metadata_path**: Make the range as all of the keys from a certain metadata path.
 - **prefix**: (Optional) specifies a prefix for the argument value, usually some type of command-line flag
 - **metadata_rules**: (Optional) applicable metadata rules are
    - `!SaveValueInMetadata`


## Special Metadata Operations

