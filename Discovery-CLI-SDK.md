Discovery has an interactive CLI SDK for rapid testing. You can launch it as follows:

```bash
$ export LICENSE_KEY=your_license_key
$ INTERPRETER_DIRECTORY=examples/calling_room python3
```

If you would like to test a pre-built model, make a local dummy directory:

```
$ mkdir -p models/equities/custom
$ INTERPRETER_DIRECTORY=models/equities python3
```

A python session will open up. From here, import the SDK into the main namespace:

```bash
Python 3.7.0
>>> from cli_sdk import *
```

From here, you can run several commands to interact with Discovery interpreters.

### Launch Discovery

```
>>> start()
Limiting domains to calling_room
Launching Discovery from Container: docker run --rm -d --name discovery-dev -v [REDACTED]:/custom -p 1234:1234 -e GKT_USERNAME=[REDACTED] -e GKT_SECRETKEY=[REDACTED] -e GKT_API=https://scribeapi.greenkeytech.com/ -e NUMBER_OF_INTENTS=1 -e MAX_NUMBER_OF_ENTITIES=100 -e LOG_LEVEL=debug -e TRAIN_MODELS=False -e PORT=1234 -e USE_BUILT_IN_INTERPRETERS=False -e DISCOVERY_DOMAINS=calling_room docker.greenkeytech.com/discovery:[REDACTED]

6edc608b87296e0f4f757cbe7659f43cb0f94280e720766c5225aacc2e5c2187
Discovery Launched!
```

### Run a transcript through Discovery

#### Full response
```
>>> get_response('calling_room', "i'm in eleven f")
{
  "calling_room": {
    "room_number": "11 F"
  },
  "intents": [
    {
      "entities": [
        {
          "label": "room_number",
          "matches": [
            {
              "endTimeSec": 0.0,
              "interpreted_transcript": "eleven f",
              "lattice_path": [
                [
                  2,
                  0,
                  null
                ],
                [
                  3,
                  0,
                  null
                ]
              ],
              "probability": 1.0,
              "startTimeSec": 0.0,
              "value": "11 F"
            }
          ]
        }
      ],
      "label": "calling_room",
      "probability": 1.0
    }
  ],
  "transcript": "i'm in eleven f"
}
```

##### Capture the response in a variable

```
>>> response = get_response('calling_room', "i'm in eleven f", raw_data=True)
>>> response
{'transcript': "i'm in eleven f", 'intents': [{'label': 'calling_room', 'probability': 1.0, 'entities': [{'label': 'room_number', 'matches': [{'value': '11 F', 'probability': 1.0, 'lattice_path': [[2, 0, None], [3, 0, None]], 'startTimeSec': 0.0, 'endTimeSec': 0.0, 'interpreted_transcript': 'eleven f'}]}]}], 'calling_room': {'room_number': '11 F'}, 'identified_quotes': [], 'identified_trades': []}
```

#### Schema response

```
>>> get_schema('calling_room', 'calling_room', "i'm in eleven f")
{
  "room_number": "11 F"
}
```

##### Capture the response in a variable

```
>>> response = get_schema('calling_room', 'calling_room', "i'm in eleven f", raw_data=True)
>>> response
{'room_number': '11 F'}
```

#### Entity list

```
>>> get_entities('calling_room', "i'm in eleven f")
        entity value    tokens indices
0  room_number  11 F  eleven f  [2, 3]
```

#### Token coverage
See how much of the transcript is recognized by defined entities

```
>>> get_token_coverage("calling_room", "I'm in room eleven f")

    Recognized parts of the transcript are denoted with '*'
    
    I'm in room eleven f
                ****** *
    
```

#### Token list

```
>>> get_tokens('calling_room', "i'm in eleven f")
==========================================================================================================================================================================
     start      stop                                                                   entities                                                                      words
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
       0.0       0.0                                                                       None                                                                        i'm
       0.0       0.0                                                                       None                                                                         in
       0.0       0.0                                                                        NUM                                                                     eleven
       0.0       0.0                                                                     LETTER                                                                          f
==========================================================================================================================================================================
```

### Reload the config as you make changes

```
>>> restart()
```

### Test a pre-built interpreter

Our financial interpreters use the `interpreted_quote` key to output common entities:

```
>>> get_schema("equities", "interpreted_quote", "AAPL @ 55.8 in 2m")
{
  "direction": "",
  "price": "55.80",
  "product": "AAPL",
  "product_class": {
    "label": "equities"
  },
  "quantity": "2M",
  "tickers": [
    "AAPL"
  ]
}
```

### Shutdown Discovery

```
>>> stop()
Shutting down Discovery
discovery-dev
```

#### Miscellaneous

To limit the number of entities printed set `DISCOVERY_DISPLAY_ROWS` to a positive integer.