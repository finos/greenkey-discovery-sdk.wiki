<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

# Dealing with Capitalization

When adding words to an entity definition, words should be lower-cased. 

Any uppercase characters that are added will be treated as if they are lower-cased during processing. 
So rather than declare "New York", "New york", and "new york" in your definition, you need only contain the lowercase variety, "new york", and Discovery will be able to detect the utterance when combined with GreenKey's voice transcription service.

If you are dealing with chat transcriptions, capitalization can become an important means of distinguishing valid entities from invalid entities. 
For example, Agilent Technologies has a stock ticker that is just the letter "A".
In cases where you want to specify the capitalization of an entity, you must use the `regex` property of the entity definition.

For example, consider the following definition:
```yaml
entities:
  agilent:
    regex: A
```

Because the above definition declares the `agilent` entity as a capital letter "A" with `regex`, Discovery will only look for capital letter "A"s in an analyzed message. 

If you want Discovery to detect entities from messages that may have an entity capitalized or lower-cased, you can use the "case-insensitive" flag in your regex.

```yaml
entities:
  agilent:
    regex: (?i)A
```

The above definition would capture all capital letter "A"s and all lower-case "a"s in a transcription.

> NOTE:
This means that if you do not use `regex` for your entity definition, Discovery will NOT detect any entities that contain uppercase characters in an analyzed message.
This is not an issue if Discovery is used with GreenKey's transcription engine, but it means that Discovery will not find entities in your messages if the target entity has any capitalized characters.