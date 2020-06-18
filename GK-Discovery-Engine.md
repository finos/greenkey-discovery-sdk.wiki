<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

An overview and best practices for using Discovery to find and interpret patterns in human conversations.

## What Does Discovery Do?

Discovery performs a natural language processing task sometimes referred to as intent-slot filling. It can take unstructured segments of conversation, extract relevant information, and turn it into structured, JSON data.

Discovery can be useful for a variety of applications such as:

- Powering a voice command or chat bot interface
- Converting audio into search queries
- Populating forms with a voice or text command
- Analyzing the content of conversations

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

## How Discovery Works

Discovery performs several steps in intent-slot filling:

1) Discovery takes a transcription as input, and determines the "intent" of that transcript.

2) Discovery then searches for "entities" relevant to that intent.

3) Finally, Discovery uses an algorithm to pick the set of all recognized entities and populates a JSON schema with this information.

### Intents
Discovery works by first classifying strings into "intents."
An "intent" is a command that gets triggered by a particular set of words.
For example, imagine a user says, "Open Google Chrome." The intent of this sentence is for the computer to open an application.

Intents can be *any* label attached to unstructured text. You can leverage intents to tag events in a conversation like client inquiries or classify a portion of the conversation into a topic.

GreenKey's Intent models are machine-learned, [transformer-based](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html) models.

### Entities
The next step is to extract out "entities" from a sentence.
An "entity" is an individual piece of a command statement that provides details about the command.
In the previous example, we would say there is one entity, "Google Chrome".
The command to "open" a program is meaningless without the detail of which program to open.

GreenKey's Entity models combine both rule-based entities and machine-learned, [transformer-based](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html) entities. Discovery allows you to even apply rule-based formatting and validation rules on-top of transformer-based entity models, so you can set logical guidelines for what data is acceptable.

### Slot-filling
For many conversational segments, a single entity form could map to many meanings, and vice-versa. However, applications are typically looking for a set number of structured fields. In our example of "Google Chrome", both "Google" and "Chrome" could be viable entities on their own, but "Google Chrome" is obviously the preferred entity in this case. Discovery uses an algorithm with several hyperparameters that decide that "Google Chrome" is the best entity to choose over the individual components. These hyperparameters may differ from one context to another.

---

### Example: Giving Directions
Sometimes entities are easy to determine.
Consider the command, "Turn right."
We can deduce that for the command "Turn" there will be only one entity, which will be the direction one is meant to turn.
For this entity, there are only two possible options, "right" and "left."
Interpreting a command like "Turn right" would therefore be relatively easy to code with a handful of `if` statements.

Now consider the command, "Turn right and stop at nine west monroe street" This command contains an address as a entity.
Detecting an address is a much more difficult entity to manage.
We can imagine it would be possible to do so successfully if the address was always presented correctly and in a predetermined format, however, with text transcribed from audio this is not always the case.


There is a chance that the prior command could have been transcribed as, "Turn right and stop at *none* west monroe street," because of the similarities in pronunciation of the words "nine" and "none".
This is where the Discovery Engine becomes essential in parsing out entities of commands.

Scribe's Discovery Engine uses fuzzy logic to detect patterns in text, even on audio that has been incorrectly transcribed, so long as the audio was transcribed with the Scribe Voice-to-Text Service.

---
To get the most out of Discovery, you will need to know how to define your own intents, which is done with a `definitions.yaml` file. You will also need to know how to define the entities associated with your intents before Discovery can properly find and label them.

To learn how to make your own `definitions.yaml` file, click [here](Definition-File-Overview).

### Getting Started

If you want to try it out, read about how to quickly [Deploy Discovery](https://docs.greenkeytech.com/discovery-1890af/) on your own machine to develop against it.

Our [Discovery SDK](https://github.com/finos-voice/greenkey-discovery-sdk) gives you complete end-to-end examples to get you started building your own interpreter.

The Scribe Discovery engine is packaged as part of our GreenKey [Focus](https://docs.greenkeytech.com/) product offering. 
