# Complete Example: A Request For Directions

Let's create a complete example to demonstrate how to customize Discovery to interpret transcripts.
For this example, we will create an interpreter that can create directions for a user.

## Step 1: Create a "custom" directory

We will need to create a directory to hold our custom "intents" and "entities" definition file.
You can name this directory anything you like, but this needs to be mounted to the `custom` inside the Discovery container.

You will also need a file called `definitions.yaml` to store your intents definitions.

Navigate to the project directory where you will be running your command to launch Discovery.
Then run the following commands:

```bash
mkdir -p custom
cd custom
touch definitions.yaml
```

We now have our `custom` folder set up to start customizing Discovery.

## Step 2: Create an entity

A user would expect different directions to an address depending on their means of transportation.
The first bit of information we will therefore need from the user is their means of transportation.
We will be looking for words like, "bicycle", "car", "train".
An individual piece of information like this is labeled an "entity".

To get Discovery to understand this entity, we must create an entity definition in our `definitions.yaml`.
Let's do that now.

In your definitions file (`definitions.yaml`), add the following code:

```yaml
entities:
  transportation_method:
    - foot
    - walk
    - walking
    - bicycle
    - bike
    - bus
    - train
    - car
```

The above entity definition tells Discovery to identify any words that it finds that match a value in the `transportation_method` world bank.


## Step 3: Create an Intent Definition

Before Discovery can go and find any instances of the `transportation_type` entity in our audio files, we must first associate this entity with an intent.
We do this in the same `definitions.yaml` that we put our entities in.

Open `definitions.yaml` and add in the following:

```yaml
intents:
  directions:
    entities:
      - transportation_type
entities:
  transportation_type:
    - foot
    - walk
    - walking
    - bicycle
    - bike
    - bus
    - train
    - car
```
This tells Discovery that you will be looking for an intent of type `directions` which contains an entity of type `transportation_type`.
The label you use in this file to label the entity must be the exact same string that you used to name your entity file.
We named our entity `transportation_type`, so the entity we put in the `"entities"` array must be `transportation_type`.


## Step 4: Giving Our Custom Definitions To Discovery

The `definitions.yaml` we created in step 3 is technically all we need to start using Discovery to detect intents and entities.
Let's upload this to Discovery now.

Navigate to the parent directory of your newly created `custom` directory.
Let's create a shell script to launch our container called `run_discovery.sh`

```bash
touch run_discovery.sh
```

Inside `run_discovery.sh`, add these contents:

```sh
#!/bin/bash

docker run --rm -d \
  --name=discovery \
  -e GKT_API="https://scribeapi.greenkeytech.com/" \
  -e GKT_USERNAME=$GKT_USERNAME \
  -e GKT_SECRETKEY=$GKT_SECRETKEY \
  -p 8000:8000 \
  -v "$PWD/custom":/custom \
  docker.greenkeytech.com/discovery && \
  echo "Discovery instance running on http://localhost:8000"
```

The line `-v "$PWD/custom":/custom \` is what mounts our custom definitions into the Discovery container.

Before we start the container, verify that your file structure looks like this:
```
your_project_directory
|   run_discovery.sh
|
└───custom
    │   definitions.yaml
```

Let's start Discovery by running `sh run_discovery.sh`
After the container finishes booting up, we are ready to test out our custom entity.


## Step 5: Testing Out Our Container

Send the following request from the command line.
```bash
curl -X POST http://localhost:8000/process \
     -H "Content-type: application/json" \
     -d '{"middlewareConfig": {"DISCOVERY": {"models": ["directions"], "enabled": true}}, "transcript": "I need directions to get to the bank by car"}'
```

You should get this response back from Discovery:

```json
{
  "intents": [
    {
      "entities": [
        {
          "label": "transportation_type",
          "matches": [
            [
              {
                "endTimeSec": 0.00,
                "lattice_path": [
                  [9, 0]
                ],
                "probability": 1.00,
                "startTimeSec": 0.00,
                "value": "car"
              }
            ]
          ]
        }
      ],
      "label": "directions",
      "probability": 1.0
    }
  ],
  "interpreted_quote": {}
}
```

## Step 6: Adding Entities For An Address

A street address is generally composed of a building number and a street name, and optionally a direction for the street name and street type.
Let's create entities for all of these pieces.

Add the following code to the `definitions.yaml` file under `entities`:
```yaml
  direction:
    - north
    - south
    - east
    - west
  street_name:
    - abbott
    - baker
    - cabrini
    - dakin
    - eastgate
    - fairbanks
    - garfield
    - monroe
  street_type:
    - alley
    - avenue
    - street
    - boulevard
    - way
    - ave
    - place
    - highway
    - lane
    - drive
    - route
    - square
    - road
    - expressway
  address_number:
    - "@num{1,4}"
    - spacer: ''
```

All of the above definitions point to word banks except for `address_number`, which has the definition `@num{1,4}`.
`@num` Is using the built-in entity type to look for any number.
The bit that comes after that, `{1,4}`, is regex that tells Discovery to look for a range of one to four numbers.
The `spacer` property tells Discovery to collapse any numbers it finds.

## Step 7: Creating Entities Out Of Other Entities

We would like to be able to combine the previously created entities together to create an address.
This is accomplished by composing entities out of other entities.
Open your `definitions.yaml` file and add the following definition for an `address` entity:

```yaml
  address:
  - "@address_number @direction? (@street_name|@num_ord) @street_type?"
  - spacing_threshold: 2
```

When composing an entity out of other entities, you can use regex like we did with `address_number` to denote entities that are optional or might repeat (or any other pattern you can create with regex).

The `spacing_threshold` allows for up to `2` extra utterances in between the entities in the pattern.
This is useful in case the speaker stutters or says "um" during an expression.

Here is what your complete `definitions.yaml` file should look like:

```yaml
intents:
  directions:
    entities:
      - transportation_type
      - address
entities:
  address:
    - "@address_number @direction? (@street_name|@num_ord) @street_type?"
    - spacing_threshold: 2
  direction:
    - north
    - south
    - east
    - west
  street_name:
    - abbott
    - baker
    - cabrini
    - dakin
    - eastgate
    - fairbanks
    - garfield
    - monroe
  street_type:
    - alley
    - avenue
    - street
    - boulevard
    - way
    - ave
    - place
    - highway
    - lane
    - drive
    - route
    - square
    - road
    - expressway
  address_number:
    - "@num{1,4}"
    - spacer: ''
  transportation_type:
    - foot
    - walk
    - walking
    - bicycle
    - bike
    - bus
    - train
    - car
```

Let's try this out.

## Step 8: Sending A Request With An Address

If you still have you container running from step 4, stop it, and start it again now that we have changed our definitions.

```bash
docker stop discovery
sh run_discovery.sh
```

After the container boots up, send the following request from the command line.
```bash
curl -X POST http://localhost:8000/process \
     -H "Content-type: application/json" \
     -d '{"middlewareConfig": {"DISCOVERY": {"models": ["directions"], "enabled": true}}, "transcript": "I need directions to fifty five um west monroe by bus"}'
```

You should get this response back from Discovery:

```json
{
  "intents": [
    {
      "entities": [
        {
          "label": "complete_address",
          "matches": [
            [
              {
                "endTimeSec": "0.00",
                "lattice_path": [[4, 0], [5, 0], [7, 0], [8, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "55 West Monroe"
              },
              {
                "endTimeSec": "0.00",
                "lattice_path": [[4, 0], [7, 0], [8, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "50 West Monroe"
              },
              {
                "endTimeSec": "0.00",
                "lattice_path": [[5, 0], [7, 0], [8, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "5 West Monroe"
              },
              {
                "endTimeSec": "0.00",
                "lattice_path": [[4, 0], [5, 0], [8, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "55 Monroe"
              },
              {
                "endTimeSec": "0.00",
                "lattice_path": [[4, 0], [8, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "50 Monroe"
              },
              {
                "endTimeSec": "0.00",
                "lattice_path": [[5, 0], [8, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "5 Monroe"
              }
            ]
          ]
        },
        {
          "label": "transportation_type",
          "matches": [
            [
              {
                "endTimeSec": "0.00",
                "lattice_path": [[10, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "Bus"
              }
            ]
          ]
        },
        {
          "label": "direction",
          "matches": [
            [
              {
                "endTimeSec": "0.00",
                "lattice_path": [[7, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "West"
              }
            ]
          ]
        },
        {
          "label": "street_name",
          "matches": [
            [
              {
                "endTimeSec": "0.00",
                "lattice_path": [[8, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "Monroe"
              }
            ]
          ]
        },
        {
          "label": "address_number",
          "matches": [
            [
              {
                "endTimeSec": "0.00",
                "lattice_path": [[4, 0], [5, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "55"
              },
              {
                "endTimeSec": "0.00",
                "lattice_path": [[4, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "50"
              },
              {
                "endTimeSec": "0.00",
                "lattice_path": [[5, 0]],
                "probability": "1.00",
                "startTimeSec": "0.00",
                "value": "5"
              }
            ]
          ]
        }
      ],
      "label": "directions",
      "probability":
        1.0
    }
  ],
  "interpreted_quote": {}
}
```

The top result for `complete_address` is "55 West Monroe". Success!

## Step 9: Customizing Your Return JSON From Discovery

Depending on your needs, the json response we just received might be more information than you need from Discovery.
We can greatly simplify the return json by creating a `schema` property to our intent definition to create our own return format.

Open `definitions.yaml` and add the following `schema` content to the `directions` definition:

```yaml
intents:
  directions:
    entities:
      - transportation_type
      - address
    schema:
      return_json:
        destination_address: "@complete_address"
        transportation_method: "@transportation_type"
```

Now, modify your run script to contain `USE_CUSTOM_JSON_SCHEMA="True"`.
It should look like the following:

`run_discovery.sh`
```sh
#!/bin/bash

docker run --rm -d \
  --name=discovery \
  -e GKT_API="https://scribeapi.greenkeytech.com/" \
  -e GKT_USERNAME=$GKT_USERNAME \
  -e GKT_SECRETKEY=$GKT_SECRETKEY \
  -e USE_CUSTOM_JSON_SCHEMA="True" \
  -p 8000:8000 \
  -v "$PWD/custom":/custom \
  docker.greenkeytech.com/discovery && \
  echo "Discovery instance running on http://localhost:8000"
```

Restart your container to try out the custom json schema definition.

```bash
docker stop discovery
sh run_discovery.sh
```

After the container boots up, resend the following request from the command line to see how the output has changed.

```bash
curl -X POST http://localhost:8000/process \
     -H "Content-type: application/json" \
     -d '{"middlewareConfig": {"DISCOVERY": {"models": ["directions"], "enabled": true}}, "transcript": "I need directions to fifty five um west monroe by bus"}'
```

Your return json should look like the following:

```json
{
  "destination_address": "55 West Monroe",
  "transportation_method": "Bus"
}
```
