# What are product interpreters?

Product interpreters are natural language processing modules that extract product details from financial conversations and structure them into JSON fields.

For example, you can use a product interpreter to turn this inquiry:

```
can i get a price on 2mio OMAR 24s 1.2?
```

Into this JSON:

```
{
  "product": "OMAR 1.2 24",
  "ticker": "OMAR",
  "coupon": "1.2",
  "maturity": "2024",
  "quantity": "2M"
}
```

Product interpreters have several components:

1) Intent definitions

Each "product class" can be defined as a separate intent. A product class is typically a distinct structure of a financial instrument. For example, a swap, spread, and fly could all be different product classes and different intents. 

If you aren't sure what defines a product class, don't worry. Try to fit everything into a single intent model and break it up as needed.

2) Entity definitions

Entities are the elements that will fill the slots in your JSON schema.

**Product structures**

Product structures are complex entities that define rules for a large group of entities that are required for a product.

**Extending pre-built entities**

Discovery provides many entities [out of the box](Included-Entities)

3) Hyperparameters

Hyperparameters define conditions that influence how slots in the JSON are filled. In the example above, without any other context, 1.2 could be either a coupon rate or perhaps a price. Discovery's slot-filling algorithm disambiguates these possibilities in order to fill as many slots as possible by default. But, you can influence whether to prefer more entities, longer entities, or even entities closer together via these hyperparameters.

Most users will not have to change these. But, if you do, reach out to your gk representative for more information on how.

# Building a product interpreter

Similar to other Discovery interpreters, you'll want to:

1. Write your [tests](Testing-Interpreters) for what you wish to capture. We find that schema tests are best when building product interpreters.

1. Create a [definition file](Definition-File-Overview) or use one provided to you by a gk representative. Define your [schema](Customizing-Discovery-Payload) within your [intent](Intent-Definitions), then add [entities](Entity-Definitions) as you need.

1. Use our [interactive SDK](Interactive-SDK) to test your interpreter, make corrections, and iterate.

# Extending a gk product interpreter

## Adding examples to entities

1. Create a text file with the tokens you want to add to a specific entity (e.g. a ticker for a specific company). Optionally, you can add the mapping of word -> acronym.

Example file (store in client_provided_tickers.txt):

```
greenkey -> GK
green key -> GK
g k -> GK
gk
```

You can use our provided [generate_ticker_file](#scripts) script to create these files

You will need to rename the file based on instructions specific to your product class.

1. Copy your file into a custom Discovery image

```
echo "FROM docker.greenkeytech.com/discovery:latest \n COPY client_provided_tickers.txt [interpreter-path]" > Dockerfile \
  &&  docker build . -t docker.greenkeytech.com/discovery:[custom-tag]
```

The `[interpreter-path]` will be provided by a gk representative.

You can set `[custom-tag]` to any tag you would like.

1. Test your new interpreter

Set your custom tag as an environment variable, then follow the [interactive SDK] instructions to launch and test your interpreter:

```
export TAG=[custom-tag]
```

Once you launch the SDK, set the schema key on the side bar to `interpreted_quote`.

1. For voice interpreters, you may want to additionally:

* Test via the [Focus front-end](https://docs.greenkeytech.com/frontend/) to see if GK's automatic speech recognition (ASR) model can transcribe your tokens.

* Make error corrections to the transcript via Focus and retrain voice model using [scribetrain](https://docs.greenkeytech.com/transcription/#scribetrain).

* Add new tokens to the text file as you find alternative transcriptions. For example, if the word `air liquide` is frequently transcribed as `air liquid`, you may want to add `air liquid` to the text file containing new tokens.


# Evaluating accuracy of a product interpreter

With your test cases defined, follow our [testing instructions](Testing-Interpreters) to evaluate your interpreter after you feel comfortable having tested it via the interactive SDK.

---

# Scripts

#### `util/generate_ticker_file.py`

1) Create a companies.csv file with two columns for company name and ticker:

```
company name, ticker
corp one, ABC
corp two, DEV
three, GHI
```

2) Generate a company -> ticker mapping:

```
python util/generate_ticker_list.py companies.csv
```

and you get a file like this called `companies.txt`:

```
corp two -> DEV
corp one -> ABC
three -> GHI
```

3) Generate a ticker -> ticker mapping:

```
python util/generate_ticker_file.py companies.csv --tickers_only
```

and you'll get a file like this called `companies_tickers.txt`:

```
d e v -> DEV
a b c -> ABC
g h i -> GHI
```

4) If you wish to use both files for entity definitions, simply combine them.

```
cat companies_tickers.txt >> companies.txt
```

