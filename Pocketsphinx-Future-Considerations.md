Although we were forced to abandon Pocketsphinx, we still feel that it could be used in a successful voice interface. 
* We imagine that this would require someone on the team to be an expert in CompLing or Natural Language Processing. 
* A successful Pocketsphinx approach would also require substantially faster hardware, in order to prevent some of the threading issues that we encountered during our trials. 
* There would also need to be a more streamlined method to allow new commands to be added, since retraining the model every time a new word or phrase is added is highly unrealistic.
* To make the STT result easier to parse, we would need a way to check that the user has finished his or her utterance, so that entire sentences could be published to the ROS node instead of individual words that would then have to be stitched together on the callback side.

If all of these features were implemented successfully, then there is little doubt that Pocketsphinx would represent a useful voice solution for all teams to take advantage of.