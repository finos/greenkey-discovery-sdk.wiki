# Best Practices for Developing Interpreters

## Command line SDK

The Discovery SDK offers a command line interface that makes it easy to test interpreters and evaluate sources of error. Documentation is available in the [Discovery SDK Wiki](https://github.com/finos/greenkey-discovery-sdk/wiki/Discovery-CLI-SDK). This document will reference methods listed in the documentation for the CLI SDK.

## How Discovery turns chats into JSON

This process assumes a single defined intent.

1. Tokenization

Chat transcripts are tokenized to split the transcript into individual pieces that entity recognition is performed on. 

NLP entity detection models all have definitions around chunking the input document into pieces that inference is run on. The tokenization strategy can affect how a transcript is viewed later in the process.

2. Entity detection

Entities are defined for the interpreter in a variety of ways: they can be built from pre-built models provided by gk, keyword mappings, regex patterns, or combinations of any other entities.

Entities will only be detected if they are defined as part of an intent under the `entity_patterns` key or under the `examples` key.

3. Slot filling

Many times, portions of a transcript may be identified as belonging to multiple entities. Discovery fills slots in a JSON structure such that the most likely combination of multiple, non-overlapping entities is used. The criteria for "most likely" is defined by a set of hyperparameters. 

These hyperparameters can be tuned individually. However, typically, the strongest default parameter is the length of the formatted version of the entity. The next strongest is how much of the input transcript is captured by entities. Discovery prefers to capture as much of the transcript with entities as possible, since that reflects greater understanding.

## Testing new failure cases

No model will be 100% accurate, but chat parsing can come very close to 100% accuracy (unlike voice, which is more ambiguous). 

Typically, if a set of test cases is found to fail when using a particular interpreter, the following practices can help resolve the issues in a way that ensures future test cases will also be handled:

### Classify the type of error

When classifying the type of error, a good starting point is simply describing the behavior. Examples could be "JSON field A was expected to be filled, but field B was instead". 

Ideally, the next step is to identify the source of the error. The source of the error typically relates to a failure of one of the three steps listed above.

**Note:** It's best practice to identify and classify the source of the errors before actually addressing them.

Using the CLI SDK, you can check the source of the error by checking which of the three above steps failed.

1) Launch the CLI SDK as shown in the documentation.

2) Set your transcript and intent

```
>>> transcript = "i'm in eleven f"
>>> intent = "calling_room"
```

3) Check whether the target part of your transcript was tokenized and captured as an entity:

```
>>> get_token_coverage(intent, transcript)

    Recognized parts of the transcript are denoted with '*'
    
    I'm in room eleven f
                ****** *
    
```

If the part of your transcript you expected to be interpreted is not part of the recognized region, you have a `token coverage` issue. If it is, keep following the next steps.

4) Check whether the entity you expected to capture the pattern was identified.

```
>>> get_entities(intent, transcript)
        entity value    tokens indices
0  room_number  11 F  eleven f  [2, 3]
```

If your entity label is not listed in the "entity" column, then you have an `entity extraction` issue.

If it is listed, keep following the next step.

5) Check whether the entity correctly filled the slot:

```
>>> get_schema('calling_room', 'calling_room', "i'm in eleven f")
{
  "room_number": "11 F"
}
```

If the JSON key does not appear with the correct value, you have a `slot filling` issue.

If Discovery did fill the slot with *something*, but it is not formatted correctly, it's likely an `entity validation` issue.

### Divide your tests based on type

Once you have classified your errors into groups, divide each group of error cases into a "development" set and a "testing" set. You'll use the development set to debug the errors, then run your testing set to see if your strategies solved those, too. 

There's a fine line here around using your test set to influence your interpreter changes. If you can continue to source further test examples, this is usually OK since you can continue to test on more and more unfamiliar data.

---

## Correcting interpreter errors

### Token coverage

If you have an token coverage issue, there are several possible reasons why you don't have coverage within the transcript:

#### The relevant entities are not enumerated in the `entity_patterns` under the intent.

As long as some entity under the `entity_patterns` captures part of the transcript, your token coverage should be ok.

#### The tokenization scheme needs to be adjusted to account for the pattern. 

The default tokenization scheme in Discovery was recently updated to ignore parentheses, commas, and question marks. Stray characters can trip up entity extraction. 

The tokenization scheme is simply a regex pattern for which boundaries to split transcripts on. Thus, additional characters can be added to the `TOKENIZATION_STRATEGY` environment variable to effectively ignore those characters (such as, perhaps, an exclamation point).

#### No entity exists that captures that pattern in the transcript

In this case, you'll want to add a new entity that can capture the relevant pattern. If you are already using all of the gk provided entities, then a regex pattern is a good place to start to capture the new information.

Note that if you are looking to capture patterns depending on case, you'll likely want to use a regex pattern. Keyword list and sequence mapping entities are case-sensitive and capture lowercase entities (commonly used for voice interpreters).

Many times for chat, patterns must also account for common typos depending on the frequency they may appear in real-world test cases.

### Entity extraction

If you have an entity extraction issue, then *some* entity is being identified in your transcript, but not the entity that you wish to label. At this stage of the process, entities can overlap, so most likely, you need to make sure your entities are adequately capturing the pattern. Some common mistakes are the need for a `spacing_threshold` on the entity greater than 1, a validation function on the entity that is too strict, and simple mislabeling / typos on entity names.

### Slot filling

If your entities are listed but the wrong one is filling a certain slot, then you need to boost the probability of the entity that you wish to fill the slot. This is a common error when two slots could have similar values, but one is "more important" than another. One easy way to boost the probability of an entity is by increasing its apparent length. This can be done provided the following conditions are met:

1. The entity has `component_list: true` enabled.
2. The component entities are the ones referenced in the JSON schema
3. The entity has a formatting function with the format `entity * X` where `X` is an integer value. The larger X is, the longer the apparent length of the entity, and the more likely it will be to fill a certain slot.

Alternatively, you can tune the hyperparameters for the intent. This shouldn't be necessary in most cases, but ask your gk representative if you're interested in exploring this for particular errors.

### Entity validation

If the right entity is filling the slot, but the value is wrong in some way, you probably need to either change your formatting or validation function for that entity. Invalidating false positives is a valuable tool in making sure your entities get formatted correctly once they appear in JSON slots.

---