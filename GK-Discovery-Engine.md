<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

An overview and best practices for using Discovery to find and interpret patterns in human conversations.

## What Does Discovery Do?

Discovery performs a natural language processing task sometimes referred to as intent-slot filling. It can take unstructured segments of conversation, extract relevant information, and turn it into structured, JSON data.

Discovery can be useful for a variety of applications such as:

- Powering a voice command or chat bot interface
- Converting audio into search queries
- Populating forms with a voice or text command
- Analyzing the content of conversations

## How Discovery Works as Part of the GK Stack

At GK, our stack performs several steps in intent-slot filling:

1) NLProcessor takes a transcription as input, and determines the "intent" of that transcript.

2) Discovery then searches for "entities" relevant to that intent.

3) Finally, Discovery uses an algorithm to pick the set of all recognized entities and populates a JSON schema with this information.

### Intents
First, NLProcessor classifies strings into "intents."
An "intent" is a command that gets triggered by a particular set of words.
For example, imagine a user says, "Open Google Chrome." The intent of this sentence is for the computer to open an application.

Intents can be *any* label attached to unstructured text. You can leverage intents to tag events in a conversation like client inquiries or classify a portion of the conversation into a topic.

GreenKey's Intent models are machine-learned, [transformer-based](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html) models.

### Entities
Next, Discovery extracts out "entities" from a sentence.
An "entity" is an individual piece of a command statement that provides details about the command.
In the previous example, we would say there is one entity, "Google Chrome".
The command to "open" a program is meaningless without the detail of which program to open.

GreenKey's Entity models combine both rule-based entities and machine-learned, [transformer-based](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html) entities. Discovery allows you to even apply rule-based formatting and validation rules on-top of transformer-based entity models, so you can set logical guidelines for what data is acceptable.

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

### Getting Started

If you want to try it out, read about how to quickly [Deploy Discovery](https://docs.greenkeytech.com/discovery-1890af/) on your own machine to develop against it.

Our [Discovery SDK](https://github.com/finos-voice/greenkey-discovery-sdk) gives you complete end-to-end examples to get you started building your own interpreter.

The Discovery engine is packaged as part of our GreenKey [Focus](https://docs.greenkeytech.com/) product offering. 
