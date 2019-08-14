<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

# Creating Valid Intent Definitions

## Parameters

The available parameters to use in intent definition are listed below.
At the very least, an intent must either have an `examples` property, an `entities` property, or an `entity_patterns` property.

[`examples`](#examples)
[`entities`](#entities)
[`structure_enforcement`](#structure_enforcement)
[`entity_patterns`](#entity_patterns)
[`required_entities`](#required_entities)
[`schema`](#schema)
[`domain`](#domain)

### `examples`

Each intent object can have a set of `examples`.
These are meant to give Discovery an idea of what the sentence structure looks like for given intent, so that Discovery can automatically detect an intent from a transcription.

Example definition with `examples` property.
```yaml
intents:
  trade_history:
    examples:
      - "pull up my @number_of_trades @trade_value_filter for @corporate_bond"
      - "show me my @number_of_trades for @corporate_bond"
      - "show the @number_of_trades that were @trade_value_filter for @corporate_bond"
```

The examples can also optionally be used to generate data for the scribe transcription engine.
Scribe can learn to prefer certain specialized phrases and words that occur for a particular use case to further increase transcription accuracy.

It also informs Discovery which entities are associated with each intent.

The entities that are to be searched for should be used in the format `@entity_name`, where "entity_name" would correspond with the name of an entity definition.
Discovery will automatically look up the definition for this entity, and train its model based on the entity definition found therein.

For more information on how to create an entity definition, click [here](Entity-Definitions).

You can use regex with the entities in the intent examples.

```yaml
intents:
  trade:
    examples:
      - "@confirm_word? I'll sell you @product for @price"
```

For more information on how to use regex with Discovery definitions, click [here](Entity-Regex-Patterns).

### `entities`

You may decide that you do not need Discovery to classify your intents for you.
In this case, you can skip the training of intent classification that happens on the container startup.

To do this, simply omit the `examples` property.
Instead, provide an `entities` property that contains a list of the entities that you would like Discovery to detect in a particular intent.

Example intent with `entities` property defined instead of `examples`
```yaml
intents:
  trade_history:
    entities:
      - trade_history
      - trade_value_filter
      - corporate_bond
```

### `structure_enforcement`

If you require that entities occur in the order to specify in your `examples` or `entity_patterns` properties, set `structure_enforcement` to `true`.

The payload from discovery will contain the key structure confidence with the returned entities if `structure_enforcement` is set to `true`.

```yaml
intents:
  time_range:
    structure_enforcement: true
    examples:
      - "I'll be at work from @starting_time and @ending_time"
```

To learn how to structure an entity definition, click [here](TODO.md),

### `entity_patterns`

This property should be used in conjunction with `structure_enforcement`.
If your intent does not have `examples`, specify valid arrangements of entities in this property.
If your intent does have `examples`, and all of the valid entity structures are represented in your example sentences, then you do not need this property. 

```yaml
intents:
  time_range:
    entity_patterns:
      - "@starting_time @ending_time"
    structure_enforcement: true
```

### `required_entities`

List any entities that must be present for an intent to be considered valid.
If any entities listed under the `required_entities` are not present in the transcript, then no entities will be returned.
The required entities will be searched for first, and can therefore be used as a speed boost to eliminate unnecessary processing time.

```yaml
intents:
  trade_history:
    examples:
      - "pull up my @number_of_trades @trade_value_filter for @corporate_bond"
      - "show me my @number_of_trades for @corporate_bond"
      - "show the @number_of_trades that were @trade_value_filter for @corporate_bond"
    required_entities:
      - corporate_bond
```

### `schema`

Discovery output for an intent can be customized to contain entity names by specifying the `schema` property.
You can find more information on this on the [Customizing Discovery Payload](Customizing-Discovery-Payload) page.

### `domain`

```yaml
intents:
  location:
    domain: directions
    examples:
      - "I live at @address"
      - "Turn right at @address"
      - "Please take me to @address"
  license_plate:
    domain: safety
    examples:
      - "in pursuit of vehicle license @license_plate"
      - "the plates are @license_plate"
      - "he is driving a red car @license_plate"
```

Intents can also be grouped into "domains."
This can be useful for aiding Discovery in intent classification for users that have many different intents.
You can include the domain in a request to Discovery, which will limit Discovery to only search for intents that belong to that particular domain.

The following shows an intent configuration file with two different intents that belong to two different domains.
In actual practice, you would not need to specify domain unless you had many more intents.


```bash
curl -X POST http://localhost:1234/discover \
     -H "Content-Type: application/json" \
     -d '{"retainLattice":"false", "domains":["directions"], "transcript": "drive me to fifty five west monroe"}'
```
