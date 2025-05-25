Regarding Carola's question of running stimuli in a batch. There are two options:
(1) The most recent QDSpy version contains an MQTT version (for details, see https://github.com/eulerlab/QDSpy/wiki/Running-QDSpy-as-MQTT-client). You start the MQTT client (QDSpy_MQTT_main.py) on the stimulus PC, which connects to some MQTT broker - your own or some free one in the internet). Then you can send MQTT commands (e.g., load stimulus, run it etc.) from any other PC that has access to the same MQTT broker. A demo command client is test_mqtt.py. Since you can check the status of the current stimulus played, you can write Python scripts that send a list of stimuli (one by one) the the stimulus PC.
(2) I added an "environment setting" to QDSpy (>= v0.9.6, experimental branch), which allows writing "meta" stimulus scripts, such as this:
import QDS
QDS.environ["BATCH_MODE"] = True

import noise_Colored1
import Cricket_1
If you run uv run batch.py it will play all stimuli that are imported.
Caveats of this quick solution:
(a) All stimuli need to be already compiled, otherwise they are not presented.
(b) Starting such a batch stimulus from the GUI: It will be presented already on pressing "compile" and the "play" key will not become enabled.
These caveats can be addressed, once the batch option turns out to be useful.
Please test and give me feedback!