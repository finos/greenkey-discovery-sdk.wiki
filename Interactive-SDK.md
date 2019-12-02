The Discovery Interactive SDK allows you to test interpreters in real-time.

## Launching the SDK

1. Launch discovery with your interpreter:

```
$ export LICENSE_KEY=your_license_key
$ export IN_A_CONTAINER="False"
$ python launch_discovery.py your_interpreter/custom
```

1. Wait for your container to report `healthy`

```
$ watch docker ps
...
CONTAINER ID        IMAGE                                      COMMAND                  CREATED             STATUS                             PORTS                    NAMES
b1543e89f222        docker.greenkeytech.com/discovery:latest   "/scribe/discovery/r  "   58 seconds ago      Up 57 seconds (health: starting)   0.0.0.0:1234->1234/tcp   discovery-dev
```

1. Set your domain in your environment

```
$ export DISCOVERY_DOMAINS=your_domain
```

1. Launch the interactive SDK

```
$ streamlit run interactive_sdk.py
```

Your browser should launch with the interactive SDK. If it doesn't, navigate to the address provided (i.e. `http://10.0.1.153:8501`)

## Using the interactive SDK

1. Select your domain and intent

1. Set the schema key on the left-hand side

1. Type a transcript and press CTRL (or COMMAND) + Enter

Recognized entities from our entity library will be listed in a table. Populated JSON will be shown at the bottom.

## Reloading an interpreter

If you make changes to an interpreter and want to test the new changes, you can press `Reload Discovery Config`. In about 10 - 15 sec, the configuration will reload. If you want to test the same transcript, you may have to change one character to invalidate browser cache. 