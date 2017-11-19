## Launching/Running Nodes and Publishing to the Topic:
Change the _roslaunch launch file_ in the _launch_ subdirectory to only include _dict arg, pointing it to where the _.dic_ file is as generated from the above site. The other arguments will be referenced from inside the recognizer.py file itself.

Individual words will be published to the 'voice' topic, as specified in recognizer.py. This can be changed to any topic that you would like, and you just have to change to subscribers to that topic.

To launch everything as a ROS node, just run roslaunch *name_of_ROS_package* *name_of_launch_file*. This will start the publishing of pocketsphinx data onto the specified topic, which you can subscribe to. An example of this is in voice.py, which sets up a subscriber to the voice node and has a callback which calls the pyttsx runAndWait() method to respond. __Important Note: This method of feeding data from pocketsphinx into a ROS callback does not work on the Raspberry Pi. This is due to a threading issue with the pyttsx runAndWait() method.__

Apart from the _pyttsx_ threading problem, everything else ran on the TB3. Unfortunately, it did not run well enough to serve as a realistic option for our team. Pocketsphinx was not only slow but it was also wildly inaccurate. The HMM we used performed so poorly that we even had trouble with commands such as "go" and "stop". The only realistic solution to fix the accuracy was to train our own custom model with our particular vocabulary. However, no one in our group had any experience with speech models, so we were essentially stuck with the poorly performing model.

Another long term performance issue was vocabulary expansion. If we ever wanted to add a command to be recognized, we would have to regenerate the dictionary and language model files and even retrain the speech model, which was unrealistic given the variability and demands of the other teams.

Overall, the lackluster performance from Pocketsphinx combined with the threading problems of _pyttsx_ made this option too difficult to use, which is why we changed directions to a web based approach.