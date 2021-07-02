In order to leverage the "slot-filling" aspect of Discovery, you can specify custom JSON fields. Discovery will then use an algorithm to populate those fields with the best choice of entities from the array of entities found.

## Defining your custom JSON schema
Discovery output for an intent can be customized to contain entity names by specifying the `schema` property in the intent definition.
This property in turn has a `return_json` property where you can add the keys/values you wish to exist in the payload from Discovery.

```yaml
intents:
  food_order:
    entities:
      - food_item
    schema:
      return_json:
        formatted_transcript: formatted_transcript
        food: "@food_item"
```

The above would result in the following payload from discovery:
```json
{
  "food": "salad"
}
```

The `formatted_transcript` key exposes your entities under the `formatted_entities` JSON key and the resulting formatted values in the `formatted_transcript`. This key is required if you want to export your custom entities under your JSON schema into CSV format.

### Interpolating

You can use multiple entities per string. They will get interpolated into whatever other contents are in the string.

```yaml
intents:
  food_order:
    entities:
      - food_item
      - table_number
    schema:
      return_json:
        food: "The customer wants a @food_item for table @table_number"
```

The above would result in the following payload from discovery:

```json
{
  "food": "The customer wants a salad for table 3"
}
```

### Nesting Data

The `return_json` structure can contain nesting of data structures. 

```yaml
intents:
  food_order:
    entities:
      - food_item
    schema:
      return_json:
        version: "1.0"
        information:
          food: "@food_item"
          region: "us"
```

The above would result in the following payload from discovery:

```json
{
  "version": "1.0",
  "information": {
    "food": "salad",
    "region": "us",
  }
}
```
### Array of Entities

You can expand an array of entities with the following syntax:

```yaml
intents:
  food_order:
    entities:
      - food_item
    schema:
      return_json:
        food: ["@food_item"]
```

This would list all matching entities that were discovered. Note that the list of "matching entities" will only include unique, non-overlapping matches. A `food_item` entity detecting `apple`, `green apple`, and `orange` on the transcript `green apple and orange` would return:

```json
{
  "food": ["green apple", "orange"]
}
```

### Default Entity Values

You can supply default entity values to the schema, and Discovery will use these to populate entity slots for entities that did not appear in the transcript.

> NOTE: For default entities to work, Discovery must find at least one valid entity in your transcript. If no entities were found at all, Discovery will not return your custom json for a given intent.

Default entities are illustrated here, where the `food_order` intent assumes the customer wants a "water" with their order, unless otherwise specified:

```yaml
intents:
  food_order:
    entities:
      - food_item
      - drink_item
    schema:
      return_json:
        food: "@food_item"
        drink: "@drink_item"
      default_entity_values:
        drink_item: water
```

### Accessing Entity Properties with Dot Notation

#### Composite Entities

If you create an entity out of other entities, and then would like to use one of the component entities in your custom json payload, use "dot notation" to access the component entities:

```yaml
intents:
  food_order:
    entities:
      - food_item
    schema:
      return_json:
        food: "@food_item.type"
        size: "@food_item.size"
entities:
  food_item:
    - "@size @type"
  size:
    - small
    - large
  type:
    - salad
    - pasta 
```

If you define an entity in terms of other entities, you can access those with repeated periods. For example, this is how you might reference components of components.

```
intents:
  food_order:
    entities:
      - order
    schema:
      return_json:
        food: "@order.food_item.type"
        size: "@order.food_item.size"
entities:
  order:
    - "@food_item"
  food_item:
    - "@size @type"
  size:
    - small
    - large
  type:
    - salad
    - pasta 
```


#### Interpreted Transcript

Entities also come with an 'interpreted_transcript' property, that can be used to see un-formatted utterances. These are accessed with the same "dot notation".

```yaml
intents:
  food_order:
    entities:
      - food_item
    schema:
      return_json:
        food: "@food_item"
        spoken_utterance: "@food_item.interpreted_transcript"
```

```json
{
  "food": "3 Bananas",
  "spoken_utterance": "three bananas"
}
```

## Using Discovery in production

Please note that there are restrictions around using schema population in production with the rest of the GreenKey stack.

1. Only certain key:value pairs under the `interpreted_quote` field are allowed. The allowed keys under `interpreted_quote` are `imString`, `product_class`, the `product`, `price`, `direction`, `quantity`, `tickers`, and `product_details`.
1. Arbitrary JSON can only be stored under the `interpreted_fields` key for each segment. No other arbitrary keys are persisted by the GK data model.