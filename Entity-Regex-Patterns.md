<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="300" />

# Using Regex With Entity Patterns

Discovery definitions allow you to use regex on entities.
Regex can be used when declaring an entity pattern that is composed of other entities, or when declaring an intent definition whose examples use entities.
These are the usual regex notations that are supported.

## Repetition `{1,10}`

```yaml
entities:
  address_number:
    - "@num{1,4}"
```

If an entity can show up multiple times, follow the entity with bracket syntax to indicate the minimum and maximum number of times the entity can show up.
The above pattern is looking for any occurrence of numbers showing up between one and four times.

## Either/or `(|)`

```yaml
entities:
  number_or_letter:
    - "(@num|@num_ord|@letter)"
```

Use a `|` to divide two or more entities, when any single one can be used.

## Optional `?`
```yaml
entities:
  apartment_number:
    - "@num @letter?"
```

Use a `?` after an entity if it's presence is optional.

## Combine regex freely

You may use as much regex as you need in a single expression.

```yaml
entities:
  address:
    - "@address_number @direction? (@street_name|@num_ord) @street_type?"
```
