# General Report
## Objectives of Our Project
**Purpose:** To provide means for people on campus to interact with our TurtleBot3. 

**Description:** A robot that will eventually drive around campus delivering packages should be able to be given instructions by people (go to a specific destination, deliver this package for me, ask for status, etc.), and should also give people directions so that it can proceed (ask to open doors, ask for a reset/refresh, ask for emergency stop if it has fallen off the map or appear to be buggy, ask for return, etc.). Although we are far from reaching that point, our project consists of two special ways with ROS to communicate to the TurtleBot3. Much of this project was done considering the software and frameworks we have available to us. Hardware was always considered throughout the semester, although it could not be implemented due to limitations in budget, time, and research.

The two approaches that we had were:
1. ROS Kinetic Pocketsphinx and Pyttsx (Voice Interaction)
2. Robot API (Using Python, Flask, and ROS to establish a connection between web services and people)

## Learnings and Discoveries


## Successes and Failures


## Final Result(s)
Two emerging results have been uploaded to this repo and are discussed in detail outside of the general report.
That is, we have established a Proof of Concept for compatibility of ROS Kinetic using Pocketsphinx and Pyttsx as well as a Robot (Web) API.

## Restart? (What would we do differently if we started over? Team dynamics, pursuing different approaches, etc.)
We had a healthy balance of workloads and strong urge to get things done quickly in this group. We always felt, though, that if one of our group members had stayed, we could've been a strong team that produced significant output.

Aside from that note, we felt that we could have completely avoided speech entirely since future generations may not find it useful outdoors. It could make noises at most, but even after discussion with PhD students, we had concluded that the big frontier is noise interference outside of buildings. 

Within our last two weeks, we have observed that the web API was the most effective in getting anyone to communicate to the robot. Anyone with access to a web browser (phone, tablet, laptop, etc.) would be able to talk to the robot and get it to do tasks. Furthermore, it is a great set up for next generation to use since there is an "Anything to Say" section in which a queue of the robot's prompts are outputted based on messages it could get from other modules. If we had fleshed out this idea a lot more, it could have provided room for integration and bridging both the indoor and outdoor teams during the last iteration.

This isn't to say that text-to-speech (TTS) and speech-to-text (STT) was a bad idea. In fact, we had learned a lot about the nooks of ROS due to many ups and downs regarding this section of our project. With additivity of future campus rover models, there will be a more effective way to use our self-contained mechanism with stronger hardware. 

The last thing that we would like to have used was the wit.ai campus map project. Another student in our class had created an API to recognize buildings all over campus. We looked into it for a small time frame and it was compatible with ROS, but extremely out of date. The owner of the Wit ROS repo had only responded to me now with a possible solution of fixing his package. If we considered this earlier, we might have been able to get a solution from the owner a lot sooner and use it during one of our iterations.

## Improvements for the Course
## ROS as a Framework
## Moving Forward (thoughts for the next generation)