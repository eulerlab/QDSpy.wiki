- [How it works](https://github.com/eulerlab/QDSpy/wiki/Running-QDSpy-as-MQTT-client#how-it-works)
- [Testing QDSpy via MQTT](https://github.com/eulerlab/QDSpy/wiki/Running-QDSpy-as-MQTT-client#testing-qdspy-via-mqtt)

## How it works

The __QDSpy client__ (`QDSpy_MQTT_main.py`) receives commands via the MQTT broker. These commands are published by the server as messages under the topic 

    `qds/<UUID>/srv`. 

The messages have the format:    

    `<command>,<message index>,<value1>[,<value2], ...]`

with:
- `UUID` is the unique ID of the client-server connection (see below)
- `command` tells the client to load a stimulus, run it, etc.
- `message index` is steadily increasing, allowing to match commands with replies (not yet used).
- `value1`, ... are parameters (e.g., a stimulus file name).

Any programs that can publish and subscribe MQTT messages can serve as __QDSpy server__. For the examples below, we will use a small test program (`test_mqtt.py`).

The client replies to every command in a similar format: The topic is `qds/<UUID>/cli`, the message `<reply>,<message index>,<value1>[,<value2], ...]`. 
- `reply` can be `ok`, `error` (followed by an error code and an error message), or `state` (followed by a state ID and the state name).

## Testing QDSpy via MQTT

The following was tested with the QDSpy client running on a Raspberry Pi 5. It is assumed that QDSpy was installed following [these instructions](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)).

1. In the configuration file (`QDSpy.ini`), the MQTT broker and a unique ID are defined:
   ```
   [MQTT]
   str_mqtt_broker_address = test.mosquitto.org
   str_mqtt_uuid = d6d09beb68a3448a
   ```
   Both parameters must be the same on 

2. Start the client on the Raspberry Pi. Open a terminal and run:
   ```
   source qdspy/bin/activate
   cd QDSpy
   python QDSpy_MQTT_main.py 
   ```
   QDSpy starts and outputs a lot of text, which should at the end look something like:
   ```
   20250330_175919   DEBUG   Initiating MQTT ...
   20250330_175919   DEBUG   MQTT|Connecting to `test.mosquitto.org` ...
   20250330_175920   DEBUG   ... done
   20250330_175920   DEBUG   MQTT|Start listening ...
   20250330_175920      ok   MQTT|Connected to `test.mosquitto.org`
   ```


