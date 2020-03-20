# Productionizing your own intent classification models

This procedure is designed for clients with domains containing more than one intent who would benefit from having an intent classifier. While this classifier will be re-built on discovery launch, you can package this into your discovery image to reduce the time to container readiness to make your intent classifier production ready.

We strongly recommend collapsing to one intent wherever possible to avoid text classifier errors impacting performance in production.

> Note that intents will work with your text classifier if they have either `examples` or `entity_patterns` defined.

## 1. Extracting your intent classification model

First, launch discovery with your custom intent using the tooling from the greenkey-discovery-sdk.
```shell
DISCOVERY_DOMAINS=[DOMAIN] python3 launch_discovery.py [interpreter-folder]
```

Second, watch the discovery docker container until you see the message `Starting up discovery server on port [PORT]`.

Third, docker copy the model out of the container to your working directory.
```shell
docker cp discovery-dev:/scribe/discovery_models/models/model_[DOMAIN].bin ./
```

## 2. Preparing your model for production

Since docker images are the primary way to publish an artifact to go into production with the gk k8s stack, the following steps describe how to make a docker image that includes your new classifier model.

First, make a dockerfile to add in your model.

```Dockerfile
FROM docker.greenkeytech.com/discovery:[GK_IMAGE_TAG]
COPY ./model_[DOMAIN].bin /scribe/discovery_models/pre-trained-models/
```

Second, build the image locally.

```shell
docker build . -f [DOCKERFILE] -t [DOCKER_REGISTRY]/[IMAGE_NAME]:[IMAGE_TAG]
```

Third, push the new docker image to a registry.

```shell
docker push [DOCKER_REGISTRY]/[IMAGE_NAME]:[IMAGE_TAG]
```
