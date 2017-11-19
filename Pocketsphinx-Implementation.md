We envisioned our Pocketsphinx implementation to be able to take simple voice commands and subsequently trigger appropriate ROS commands based on the STT result. This was done by running the **recognizer.py** file which published the STT results to a predetermined ROS topic and then subscribing to the topic in another node. We essentially tried to create a chain that originated with the voice command of the user and ended with the execution of the ROS command:

_Human Speech_ --> _Pocketsphinx(recognizer.py)_ --> _ROS topic_ <-- _ROS subscriber (Appropriate command triggered in callback)_ <-- _Optional usage of **pyttsx** to perform TTS_

With this structure, we wanted Pocketsphinx to wait for our full command and then publish the whole string to our ROS topic. Unfortunately, Pocketsphinx does not possess an _endOfUtterance_ type of command, so it ended up publishing single words instead of complete phrases to the ROS topic. We had to compensate for this by constructing a phrase out of the individual wordss until we heard the _endOfUtterance_ keyword that we had chosen. This was all done on the subscriber side, which made our code a bit cumbersome.

In order for Pocketsphinx to work, we needed a corpus, which was a special language model file that was generated from a text file using this tool: http://www.speech.cs.cmu.edu/tools/lmtool-new.html. This meant that every time we needed Pocketsphinx to recognize a new word, we needed to add the word to our text file and then regenerate the **.lm** file using CMU's tool.

Pocketsphinx also needs a model to perform STT. We do not have any background in CompLing, so we were only comfortable using the preexisting models. Unfortunately, the given HMMs given had extremely poor performance, which made testing and new approaches very difficult to implement.

We also tried to use the *pyttsx* TTS module in order to go in the other direction. This would allow us to communicate with the TB3 as well as issue it commands.