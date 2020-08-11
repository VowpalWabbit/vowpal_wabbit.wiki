The DJSON format is geared towards expressing Contextual Bandits problems (CB, CCB and Slates currently).

All elements at the top level are problem specific properties. In particular:

`Version` - must be the string `1` and indicates the version of the format to use.
`c` - contains the shared context example.
`_multi` - an array of examples with one per action.
`_slots` - an array of example with one per slot, to be used with problems that requires those such as CCB and Slates.

Features are JSON strings, integer, float, boolean, arrays of integers and/or floats.
Namespaces are defined using objects where the namespace is the field name.


Example of CB payload:
```json
{
    "Version": "1",
    "c": {
        "a": 1,
        "namespace": {
            "b" : "val"
         }    
     },
     "_multi": [
            {
                "TAction": {
                    "value=0.000000": 1
                }
            },
            {
                "TAction": {
                    "value=1.000000": 1
                }
            },
        ],
}
```