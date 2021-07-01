# Creating Valid Entity Definitions

There is more than one way to create an entity definition.
They are listed below.

## Entity types
### List of Words

The first way to define an entity is to provide a list of words that Discovery should identify as belonging to an entity.
Anytime Discovery finds any of the words from this bank in a transcript, they will be returned to the user with the respective entity label in the Discovery response payload.

The following example demonstrates how to create an entity with a word bank.
```yaml
entities:
  animals:
    - cat            # words are listed below the entity label
    - french poodle  # entity words may have spaces in them
    - hedgehog       # quotes are not needed
```

### Regex Entities
Discovery also allows you to define your entities with a regex pattern.
Instead of providing a word bank for your entity definition, include the key `regex` followed by a valid regex string.
Due to the limitations of yaml, it is best to wrap your regex string in single quotes.

```yaml
entities:
  id_entity:
    regex: '\w+-\d+'  # wrap your regex string in single quotes!
```

If you'd like to utilize regex patterns across spaces, it's best to have multiple regex tokens that act on a single string (without spaces) and then apply more complex logic via formatting or validation using a composite entity comprising your individual regex entities.


### Built-in Entities

Discovery ships with some built-in entity definitions.
You can use these to compose custom entity definitions.
The following definition is looking for any two or three numbers followed by any two letters.

```yaml
entities:
  model_number:
    - "@num @num @letter @letter"          # "num" and "letter" are built-in entity definitions
    - "@num @num @num @letter @letter"     # we let Discovery know they are entities with the "@" sign
    - "@num @num @letter @letter @letter"  # make sure to put entity patterns inside of quotes
```

Any built-in entities must be prefaced with an `@` sign the same as they were with custom defined entities.
The entire pattern must also be inside of quotes because `@` is a reserved symbol in yaml.

For a full list of the built-in entities, click [here](Included-Entities).


### Composing Entities from Other Entities

You can use entities you have defined to create new ones.

```yaml
entities:
  color:
    - red
    - blue
    - purple
  size:
    - big
    - small
    - medium
  description:
    - "@size @color"  # an entity can be composed of other entities
```

Entities that are referenced in other entity definitions must be prefaced with an `@` sign to demarcate them.
The entire pattern must also be inside of quotes because `@` is a reserved symbol in yaml.

There is no limit to how deeply you can "nest" entity definitions in each other, although there will be more processing time required as entity references pile up.


### Regex *With* Entity Patterns

Discovery definitions allow you to use regex when composing entities out of other entities.
For more information on regex patterns, click [here](Entity-Regex-Patterns).


# Entity Definition Options and Parameters

## `spacing_threshold`

```yaml
entities:
  office_number:
    - "@num @num @letter"
    - spacing_threshold: 2
```

When you are composing an entity out of other entities, you can add the optional property `spacing_threshold`.
This allows for extra utterances in the transcript between the entities.

All entities have a default `spacing_threshold` of `0`.
As entity definitions get longer, the odds of the speaker putting in an extra "um" or "uh" increase.
Avoid putting a spacing threshold that is too high, as this will increase computation time, and increase false positives.
For long phrases, A `spacing_threshold` of `1` or `2` is usually appropriate.

## `file`

```yaml
entities:
  street_name:
    - file: "street_names.txt"
```

`street_names.txt`
```
addison
archer
armitage
belmont
blue island
broadway
# etc.
```

If you have an extremely large list of words, it might be more convenient to save these words in a separate text file.
If this is the case, save a text file with your word bank in your custom directory next to your definitions file.
The text file should create a new line for each word or words that should be identified as an entity.

## `spacer`

```yaml
entities:
  combination:
    - "@num @num @num"
    spacer: "-"  # will return the three numbers with a "-" between them. e.g "10-3-2"
```

You can control how entities get connected to each other with the `spacer` property.
By default, a single space will be used.
If you would like the entities collapsed (with no space between them), set the spacer to an empty string:

```yaml
spacer: ""
```

## `formatting`

```yaml
entities:
  color:
    - red
    - blue
    - purple
    formatting: "entity.upper()"
```

You can optionally provide a function to apply formatting to your entity.
By default, every entity will have its first letter capitalized.
In the example above, we call the `upper()` function on our entity before returning it to force all the letters to be upper-cased.

Formatting functions use Python expressions.
The entity is available in the expression as the variable `entity`.

Here are some more examples:
```yaml
formatting: "entity.replace(' ', '')"  # removes all spaces from an entity

formatting: "int(entity) + 100"  # Returns the entity with 100 added to it

formatting: "."  # ignores the entity value and will always return a "." for the discovered entity
```

## `validation`

```yaml
entities:
  year:
    - "@num{4}"
    validation: "int(entity) > 1990"
```

You can optionally provide a function to apply validation to your entity.
In the example above, we check that the year is after 1990 to be considered valid.

Validation functions use Python expressions.
The entity is available in the expression as the variable `entity`.

## `->` (replacements)

```yaml
entities:
  ticker:
    - apple -> AAPL
    - microsoft -> MSFT
    - netflix -> NFLX
```

If you would like to replace any found entities with some formatted representation of the entity, simply add the replacement arrow `->` followed by the word you wish to have returned from Discovery.

In the above example, the user can say "apple", but the payload from Discovery will contain "AAPL".


## case_sensitive


```yaml
  entities:
    fruit:
      - apple
      - pear
      - banana
      - case_sensitive: false
```

By default, discovery will lowercase input tokens and only match lowercased input text. For instance, '"apple"' would be matched by default (`case_sensitive: true`) but `"Apple"` would not.
It's possible to specify explicit strings via regex, but if you'd like to avoid using regex and still manually specify a list of tokens to match in a case-insensitive manner, you can specify `case-sensitive: false` for the entity.

In the above example, text input containing `"apple","pear", "BANANA"` would all be matched by the `fruit` entity thanks to the `case_sensitive: false` option for that entity. 

## Exposing entity components in returned JSON

The returned json from discovery can be customized through defining the schema to be output. Our [example](https://github.com/finos-voice/greenkey-discovery-sdk/wiki/Complete-Example#step-9-customizing-your-return-json-from-discovery) demonstrates how to add custom json output using a schema.

Named components of entities can be referenced in the schema  (e.g. `instrument.ticker`). In order to make these available to the discovery output, be sure to add `component_list: true` in the yaml definition for the 'parent' entity that contains the component (e.g. instrument: - component_list: true).