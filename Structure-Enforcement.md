<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="300" />

# Structure Enforcement

By default, Discovery will look for entities for a given intent regardless of what order they show up in the dictation file.
If Discovery was set up to look for a person's name and a vehicle description, then it would perform equally well on the dictation "Bob drives a gray Honda", and "the gray Honda is driven by Bob".

There are some circumstances where the order that entities show up in a dictation does matter, however.
Discovery provides a structure enforcement feature for such circumstances.

### Coordinates Example

Imagine if someone was reading latitude and longitude coordinates.
The coordinates for Chicago, Illinois are  "41.88, -87.63".
Someone might read this aloud as "forty one eighty eight negative eighty seven sixty three."

To detect latitude and longitude, we would create very similar entity definitions for both.
According to how our example reader prefers to read the coordinates, the entity definition for latitude or longitude would basically be a series of numbers, optionally proceeded by a plus or minus sign.
For this example, how would Discovery know which number patterns are latitude, and which are longitude?

#### We solve this problem with "structure enforcement."

If a given intent uses structure enforcement, then an entity is only valid if it adheres to a given pattern in the intents configuration file.
Let's construct an intent definition for the example above.

`definitions.yaml`
```yaml
intents:
  coordinates:
    entity_patterns:
      - "@latitude @longitude"
    structure_enforcement: true
```

By setting the `structure_enforcement` property to `true`, Discovery now knows that the entities it detects must show up in a particular order.
For structure enforcement to work, you must specify the valid arrangements of entities.
In the example above, we specify an `entity_patterns` property indicating that latitude has to occur before longitude.

In the above dictation, "forty one eighty eight" will be classified as both a latitude and longitude, as will the second half of the transcript "negative eighty seven sixty three."
The only classification for them that follows a valid entity pattern, however, is for "forty one eighty eight" to be classified as a latitude, and "negative eighty seven sixty three" to be classified as a longitude.

### Structure Confidence

Discovery will give the found entities a score to indicate how well the entities adhered to any patterns provided in the intent definition.
If the previous example was submitted to Discovery, we would get the following JSON returned.

```json
{
  "intents": [
    {
      "label": "coordinates",
      "entities": [
        {
          "label": "latitude",
          "matches": [
            [
              {
                "value": "forty one eighty eight",
                "probability": 1.0,
                "start_time": 1.65,
                "structure_confidence": 1.0,
                "end_time": 4.32
              }
            ],
            [
              {
                "value": "negative eighty seven sixty three",
                "probability": 1.0,
                "start_time": 4.63,
                "structure_confidence": 0,
                "end_time": 7.14
              }
            ]
          ]
        },
        {
          "label": "longitude",
          "matches": [
            [
              {
                "value": "forty one eighty eight",
                "probability": 1.0,
                "start_time": 1.65,
                "structure_confidence": 0,
                "end_time": 4.32
              }
            ],
            [
              {
                "value": "negative eighty seven sixty three",
                "probability": 1.0,
                "start_time": 4.63,
                "structure_confidence": 1.0,
                "end_time": 7.14
              }
            ]
          ]
        }
      ],
      "probability": 1
    }
  ]
}
```

As you can see, the return structures for `"latitude"` and  `"longitude"`, are almost identical.
The only difference is that the structure confidence is 100% for the values that match the given entity pattern, and is zero for those that do not.

If you do not want values with low structure confidence to be returned, you can set the threshold with an environment variable when you start your Discovery container. Set `STRUCTURE_CONFIDENCE_THRESHOLD` to a float between 0 and 1 to determine at what point entities are not relevant to your result set. This value is set to `0.01` by default.

### Specifying Valid Entity Patterns

There are multiple ways that you can specify which entity patterns are valid.

If you are using the `examples` property in your intent definition, this can double as your definition for valid intent structure.
Simply make sure that all the possible valid arrangements of entities are represented in your example sentences, and specify the `structure_enforcement` property as `true`.

If you do not have an `examples` property, because you are not using Discovery to classify your intent, you can specify an `entity_patterns` property.
This property is an array of strings.
Each string should list out the entities in the order that they must show up in order to be considered valid.
Each entity string must have a corresponding entity definition file of the same name.

Just as is the case with the `examples` property, you may [use regex with your patterns](Entity-Regex-Patterns).

