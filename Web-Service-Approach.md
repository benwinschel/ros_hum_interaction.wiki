## Purpose
The purpose of this section is to document a more complete, web based implementation of the features that have been described in the web-src/README and the homepage README.

After running into challenges on the TTS and STT side, we decided to make a web server that would run on the TB3, instead of trudging through ROS and pyttsx problems. Ultimately, this implementation will allow a client to handle voice syntehsis, such as a phone or laptop. This way, the TB3 does not have to handle ROS in addition to the computationally expensive TTS and STT modules that we tried.