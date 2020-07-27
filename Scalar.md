# Scalar

A scalar, which is tagged by `!Scalar` is an argument which stays constant for all jobs.

## Example use:

The first example creates an argument named `argument_1`, and fills that argument with `-frequency_filter 0.01`
```yaml
  - !Scalar { name: argument_1, prefix: "-frequency_filter", value: 0.01 }
```

The second example creates an argument named `parsimony` and fills that argument with `-parsimony 9`. It then saves this value in the metadata.
```yaml
- !Scalar
  name: parsimony
  prefix: "-parsimony"
  value: "9"
  metadata_rules:
    - !SaveValueInMetadata
      path: parsimony
```

## Configuration Options

 - **name**: Specifies the name of the argument
 - **value**: Specifies the value of the argument
 - **prefix**: (Optional) specifies a prefix for the argument value, usually some type of command-line flag
 - **prepend**: (Optional) if specified, will prepend a filepath to `<value>`. The behavior is very similar to `os.path.join(<prepend>, <value>)`.
 - **metadata_rules**: (Optional) applicable metadata rules are
    - `!SaveValueInMetadata`


## Special Metadata Operations

 - **!SaveValueInMetadata**: This operation saves a key/value pair in the metadata.