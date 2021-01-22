<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

An overview and best practices for using GreenKey natural language processing (NLP) services to find and interpret patterns in human conversations.

These NLP services can be useful for a variety of applications such as:

- Powering a voice command or chat bot interface
- Converting audio into search queries
- Populating forms with a voice or text command
- Analyzing the content of conversations


## What Does NLProcessor Do?

NLProcessor performs intent-classification and named entity recognition using machine-learning models based on transformers.

* Intent classification is the task of identifying the intent behind a sentence.
The intent might be something like buying a stock or offering market color around a security.

* Named entity recognition is the task of identifying those important persons, places, or things which need to be extracted from unstructured data.

## What Does Discovery Do?

Discovery performs a natural language processing task sometimes referred to as intent-slot filling.
It can take unstructured segments of conversation, extract relevant information, and turn it into structured, JSON data.

## How These Services Work as Part of the GK Stack

At GK, our stack performs several steps in intent-slot filling:

1. NLProcessor takes a transcription as input, and determines the "intent" of that transcript.
If you enable a relevant model, NLProcessor will also search for entities at this time.

1. Discovery then searches for relevant "entities" and formats and validates them.

1. Finally, Discovery uses an algorithm to pick the set of all recognized entities and populates a JSON schema with this information.

### Quick start

Our [Discovery SDK](https://github.com/finos-voice/greenkey-discovery-sdk) gives you complete end-to-end examples to get you started building your own interpreter.

The Discovery engine is packaged as part of our GreenKey [Focus](https://docs.greenkeytech.com/) product offering. 

A condensed overview of common operations is below.

You'll want to update your `client.env` file to reflect the docker images you're using.

A typical workflow may include the following:

1. Test discovery interactively using the `cli_sdk.py` while still developing an interpreter.
1. Systematize those tests into text files. Invoke them periodically with pytest to check that changes to your interpreter do not break discovery.
1. Integrate your interpreter into discovery as part of your greenkey deployment

#### Using the cli_sdk to interactively test your interpreter
```python
>>> import cli_sdk
>>> cli_sdk.start("examples/digit/custom")
[VERBOSE_LOGGING]
>>> cli_sdk.get_response("digit","please dial eight", raw_data=True)
{'transcript': 'please dial eight',
 'intents': [{'label': 'digit',
   'probability': 1.0,
   'entities': [{'label': 'room_number',
     'matches': [{'value': '8',
       'probability': 1.0,
       'lattice_path': [[2, 0, None]],
       'startTimeSec': 2.0,
       'endTimeSec': 3.0,
       'interpreted_transcript': 'eight'}]}]}]}
>>> cli_sdk.get_token_coverage("digit","please dial eight")
    Recognized parts of the transcript are denoted with '*'

    please dial eight
                *****
>>> cli_sdk.stop()
[VERBOSE_LOGGING]
```

#### Running tests (automatically starts and stops discovery)
```bash
python3 test_nlp.py --durations=5 --interpreter-directory examples/digit/custom --tests examples/digit/tests.txt
```

#### Launching discovery to test with an HTTP client like cURL
```bash
python3 launch.py discovery --interpreter-directory examples/digit
```

#### Shutdown discovery
```bash
python3 shutdown.py
```

## Key NLP terms to know

### Intents
The GreenKey service NLProcessor classifies strings into "intents."
An "intent" is a command that gets triggered by a particular set of words.
For example, imagine a user says, "Open Google Chrome." The intent of this sentence is for the computer to open an application.

Intents can be *any* label attached to unstructured text. You can leverage intents to tag events in a conversation like client inquiries or classify a portion of the conversation into a topic.

GreenKey's Intent models are machine-learned, [transformer-based](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html) models.

### Entities
The GreenKey services NLProcessor and Discovery extract out "entities" from a sentence.

An "entity" is an individual piece of a command statement that provides details about the command.
In the previous example, we would say there is one entity, "Google Chrome".
The command to "open" a program is meaningless without the detail of which program to open.

GreenKey's Entity models combine both rule-based entities and machine-learned, [transformer-based](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html) entities.
Discovery even allows you to apply rule-based formatting and validation rules on-top of transformer-based entity models from NLProcessor, so you can set logical guidelines for what data is acceptable.

### Slot-filling
For many conversational segments, a single entity form could map to many meanings, and vice-versa. However, applications are typically looking for a set number of structured fields. In our example of "Google Chrome", both "Google" and "Chrome" could be viable entities on their own, but "Google Chrome" is obviously the preferred entity in this case. Discovery uses an algorithm with several hyperparameters that decide that "Google Chrome" is the best entity to choose over the individual components. These hyperparameters may differ from one context to another.

---

## Why Does Discovery Work Well with Voice Transcription?

If you're interested in building a voice command or searching for a particular pattern from transcription, you may assume you can work off of a transcript like:

```text
Turn right and stop at nine west monroe street
```

In reality, noisy environments and dense language can reduce transcription accuracy. Our transcription engines produce a large number of phonetic possibilities. Scribe Discovery searches this network of phonetic possibilities to find your target phrases or voice commands even in inaccurate transcripts. In the example above, Discovery could handle for transcription errors like these:

```text
Turn right and stop at none west monroe street
Turn rite and stop at none best monroe sweet
```

---
To get the most out of Discovery, you will need to know how to define your own intents, which is done with a `definitions.yaml` file. You will also need to know how to define the entities associated with your intents before Discovery can properly find and label them.

To learn how to make your own `definitions.yaml` file, click [here](Definition-File-Overview).
