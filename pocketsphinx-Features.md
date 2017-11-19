The features we would have liked to have in our Pocketsphinx implementation were:
* An ability to speak a small, but precise set of commands that would trigger various actions at the ROS level.
* An ability to communicate with the TB3 and have it speak back meaningful information that it pulled from its ROS state.
* The option for the other teams to easily add a phrase to be spoken. (TTS)
* Having Pocketsphinx publish data to various ROS topics to be used by the other teams after a particular phrase has been spoken. (STT)

Obviously, many of these features were not implemented, given the failures we suffered with this approach. We believed, and still do believe, that if these features were to be successfully implemented they would make for a robust ROS voice interaction system.