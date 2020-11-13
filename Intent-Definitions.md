<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

# Creating Valid Intent Definitions

## Parameters

The available parameters to use in intent definition are listed below.
At the very least, an intent must either have an `examples` property, an `entities` property, or an `entity_patterns` property.

[`examples`](#examples)
[`entities`](#entities)
[`entity_patterns`](#entity_patterns)
[`required_entities`](#required_entities)
[`schema`](#schema)
[`domain`](#domain)
[`hyperparameters`](#hyperparameters)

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

You can also specify your examples in a file:

```yaml
intents:
  trade:
    examples:
      file: file_with_examples_one_per_line.txt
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

### `entity_patterns`

If your intent does not have `examples`, specify valid arrangements of entities in this property.
If your intent does have `examples`, and all of the valid entity structures are represented in your example sentences, then you do not need this property. 

```yaml
intents:
  time_range:
    entity_patterns:
      - "@starting_time @ending_time"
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

#### NOTE: Domains are now *required* for all intents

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

### `hyperparameters`


The slot-filling heuristic used in discovery for schema population can be tuned using several hyperparameters. The heuristic scores sets of entities using these hyperparameters, where a positive value increases the score and the likelihood that that set of entities will be used to populated the slots discovery is attempting to fill in the schema. These parameters should be tuned to increase coverage for a development or test set. A brief description of these options is below.

#### Available options
parameter|default|description
-|-|-
prefer_longer_output|1.0|With this set to a positive value, entities with longer output are preferred. An entity with output `ABC corporation` would be preferred over one that merely outputs `ABC`.
prefer_capturing_interpreted_transcripts|0.0|A positive value for this parameter biases the slot-filling heuristic to capture or cover more of the input transcript.
prefer_ordered_matches|1.0|A positive value for this parameter biases the slot-filling heuristic toward entities which are ordered.
prefer_longer_lattices|1.0|This parameter biases our heuristic toward entities with longer lattices.
prefer_more_entities|1.0|This biases the heuristic toward capturing more entities. Three entities `A`, `B`, and `C` would be prefered over one entity `ABC` with this set to a positive value.
prefer_fewer_gaps|0.0|A positive value biases the heuristic against entities which interlock. Given input `ABC`, this would penalize entities `AC` and `B` as candidates.
entity_tuple_threshold|0.5|This threshold discards possible candidates with fewer than the threshold times the maximum number of possible, non-overlapping entities.
greedy_entity_population|true|When true, a greedy algorithm is used selecting entities for slot filling. When false, an exhaustive combinatorial search is performed.
beam_width|200|This chooses the maximum number of possible sets of entities to consider for slot filling when the greedy algorithm is active.
relative_entity_weights  | None | When specified as a dictionary of entity_label:value, this allows one to rank which entities should be preferred during slot filling.

#### Example usage
Here is a example for how slot-filling hyperparameters are provided inside the intent yaml file.
```yaml
intents:
  my_intent:
    domain: a_domain
    file:
      - examples_file.txt
    examples:
      - "@entity_A @entity_B?"
    schema:
      return_json:
        entity_A: "@entity_A"
        entity_B: "@entity_B"
    required_entities: "@entity_A"
    discovered_entities_validation: "my_intent_validation.py"
    hyperparameters:
      - prefer_fewer_gaps: 6.0
      - prefer_longer_lattices: 1.0
      - prefer_capturing_interpreted_transcripts: 1.0
      - prefer_longer_output: 0.0
      - prefer_ordered_matches: 1.0
      - prefer_more_entities: 1.0
      - greedy_entity_population: false
```

#### Using relative_entity_weights to direct slot filling preferences

If the same string matches multiple possible entities (as is common for street names or interest rate swaps), you may wish to direct discovery to prefer to match one kind of entity over another.

You can direct discovery how to do this with `relative_entity_weights`.

For a maturity `3m` and a quantity `3m`, you can prefer the maturity over the quantity with the following:

```json
---
entities:
  dummy_maturity:
    - 3m
  dummy_quantity:
    - 3m
intents:
  foo:
    domain: foo
    entity_patterns:
      - "@dummy_maturity @dummy_quantity"
    schema:
      return_json:
        formatted_transcript: formatted_transcript
        maturity: "@dummy_maturity"
        quantity: "@dummy_quantity"
    hyperparameters:
      relative_entity_weights:
          dummy_quantity: 0.9
          dummy_maturity: 1.0
      prefer_more_entities: 0.0
      prefer_longer_output: 0.0
      prefer_ordered_matches: 0.0
      prefer_longer_interpreted_transcript: 0.0
      prefer_fewer_gaps: 0.0
      prefer_longer_lattices: 0.0
```
Conversely, you can prefer the quantity over the maturity as follows:

```json
---
entities:
  dummy_maturity:
    - 3m
  dummy_quantity:
    - 3m
intents:
  foo:
    domain: foo
    entity_patterns:
      - "@dummy_maturity @dummy_quantity"
    schema:
      return_json:
        formatted_transcript: formatted_transcript
        maturity: "@dummy_maturity"
        quantity: "@dummy_quantity"
    hyperparameters:
      relative_entity_weights:
          dummy_quantity: 1.0
          dummy_maturity: 0.9
      prefer_more_entities: 0.0
      prefer_longer_output: 0.0
      prefer_ordered_matches: 0.0
      prefer_longer_interpreted_transcript: 0.0
      prefer_fewer_gaps: 0.0
      prefer_longer_lattices: 0.0
```