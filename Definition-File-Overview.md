<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

# Creating a Definition File

Discovery can be used to find custom "intents" and "entities".
This page gives you an overview on how to configure Discovery with a definition file.

When you launch Discovery, you will need to mount a shared volume to the container.
This volume is how you will provide Discovery with your own custom intents and entities.

The first thing you will need in this folder is a definition file called `definitions.yaml`.
This file is expected to be valid YAML.

## Creating a `definitions.yaml` File To Classify Intents

Let's take a look at an example definition file that identifies speakers talking about hotdogs.

`definitions.yaml`
```yaml
intents:
  hot_dog:
    examples:
      - "i would like to order a hot dog"
      - "how many hot dogs can ten dollars buy"
      - "later today I am going to grill and eat some hotdogs"
  not_hot_dog:
    examples:
      - "this salad sure is delicious"
      - "there is a snow leopard in the tundra"
      - "I have low cholesterol"
```

The above definition file contains a single key, `intents`, which contains intent definitions.

The `intents` property is made of two intent definitions: `hot_dog` and `not_hot_dog`.
Each intent definition then has a series of examples.

Discovery will use these examples to learn what instances of `hot_dog` and `not_hot_dog` look like.

If we start up Discovery with the above definition, we can then use Discovery to classify intents.
We can send Discovery a transcript `"i ate three hot dogs for lunch today"`, and it will successfully identify the "intent" of the transcript as `hotdog`.

The above definition file only has three example sentences per intent.
In practice, you will want many more examples to improve accuracy in your definition file.

For a more detailed explanation of the available options for creating custom intent definitions, see the [Intent Definitions Documentation](Intent-Definitions).

## Adding Entities to the `definitions.yaml`

Once we have pinpointed the intent of an expression, it is possible to analyze the expression for entities.

Here is an example of a definition file that includes entities.

`definitions.yaml`
```yaml
intents:
  food_order:
    examples:
      - "i would like to order a @food_item"
      - "how much is it for a @food_item"
      - "i ate a @food_item for lunch today"
entities:
  food_item:
    - hot dog
    - salad
    - taco
    - pad thai
    - chana masala
```

This definition starts out very similar to the prior example.
The first top level key, `intents`, contains a single definition for a `food_order` intent.

Notice the use of the special symbol `@` inside of the `examples` sentences.
By prepending an `@` to the word `food_item`, we have told Discovery to look for an entity, and to label that entity as `food_item`.

As you can see, we also added a top level key `entities` to our definition file.
This property should contain an item for each entity that you wish Discovery to identify.
Because we specified `@food_item` in our example sentences, we must have a corresponding entry for `food_item` under our `entities` property.

The definition for `food_item` is a word bank of possibilities.
If Discovery happens to find any of the items in the entity word bank, they will be returned to the user with the corresponding entity label.

For a more detailed explanation of the available options for entity definitions, see the [Entity Definitions Documentation](Entity-Definitions).

## Sending a Request to Discovery

Let's take a quick look at the Discovery resquest/response cycle.

We can send a request to Discovery using curl.
To test out Discovery with the sentence, "I ate a hot dog today," we would format our request as follows.

```bash
curl --header "Content-Type: application/json" \
  -d '{"transcript":"I ate a hot dog today"}' \
  localhost:8000/process
```

If Discovery was configured with the previous definition file for food items, it would respond with the following payload:

```
{
  "intents": [
      {
        "label": "food_order",
        "probability": 1,
        "entities": [
          {
            "label": "food_item",
            "matches": [
              [
                {
                  "value": "Hot dog",
                  "probability": 0.85,
                  "lattice_path": [
                    [3,2]
                  ],
                  "startTimeSec": 0,
                  "endTimeSec": 0
                }
              ]
            ]
          }
        ]
      }
    ],
}
```

This payload contains a lot of information, but for now notice that it was able to identify `food_item` with the value `Hot dog`.

For a more detailed explanation of setting up and configuring Discovery, see the full [Deployment Documentation](https://transcription.greenkeytech.com/discovery-1890af/deploying).
