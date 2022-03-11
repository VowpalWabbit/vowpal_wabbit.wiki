This feature is [experimental](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Experimental).

You can supply the option `--dump_json_weights <file>` to produce a JSON formatted representation of the contents of the model file.

An example of a produced JSON file:
```json
{
    "weights": [
        {
            "terms": [
                {
                    "name": "originethiopia",
                    "namespace": "j",
                    "string_value": null
                }
            ],
            "offset": 0,
            "index": 6311,
            "value": -0.08266454935073853
        },
        {
            "terms": [
                {
                    "name": "roastdark",
                    "namespace": "j",
                    "string_value": null
                }
            ],
            "offset": 0,
            "index": 15410,
            "value": -0.10173855721950531
        },
        {
            "terms": null,
            "offset": null,
            "index": 11230,
            "value": -0.41232412
        }
    ]   
}
```

- For scalar features terms is a single value
- For interactions (`-q ::`), terms describes each component of the interaction
- `string_value` is null unless `--chain_hash` is used
- If there is no available inverse hash information for a given feature `terms` and `offset` will be null
- Enabling `--dump_json_weights` will implicitly enable recording hash the lookup table like in `--invert_hash`. So there is the same costs as using `--audit` or `--invert_hash`.
- Currently can only be used when `GD` is the base learner

### Potential future changes:
- Have two modes of operation:
    - equivalent to `readable_model` where index and value is saved but not feature names
    - equivalent to `invert_hash` (current implementation) where index, value, offset and terms are saved
- When `save_resume` is enabled potentially output additional extra learner state
    - Potentially hide this behind an extra flag due to the advanced nature of it
    - Generically implementing this is essentially impossible so perhaps we only support GD?