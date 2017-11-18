# General Report
## Objectives of Our Project
**Purpose:** To provide means for people on campus to interact with our TurtleBot3. 

**Description:** A robot that will eventually drive around campus delivering packages should be able to be given instructions by people (go to a specific destination, deliver this package for me, ask for status, etc.), and should also give people directions so that it can proceed (ask to open doors, ask for a reset/refresh, ask for emergency stop if it has fallen off the map or appear to be buggy, ask for return, etc.). Although we are far from reaching that point, our project consists of two special ways with ROS to communicate to the TurtleBot3. Much of this project was done considering the software and frameworks we have available to us. Hardware was always considered throughout the semester, although it could not be implemented due to limitations in budget, time, and research.

The two approaches that we had were:
1. ROS Kinetic Pocketsphinx and Pyttsx (Voice Interaction)
2. Robot API (Using Python, Flask, and ROS to establish a connection between web services and people)

## Learnings and Discoveries
As the human interaction team, we learned very early on that communicating with the robot in a meaningful way was much more difficult than it sounded. There were initially an overwhelming number of STT options that we wanted to explore, including options from Google, IBM, and Pocketsphinx. We envisioned having a corpus of various words and phrases that would enable us to effectively communicate with and command the TB3. However, the options we investigated either proved to be too robust or not robust enough. In the case of Pocketsphinx, the HMM model used to parse the speech was so inaccurate that we struggled to even greet the robot. In the case of Google's Speech SDK, our commands would trigger GPS directions and question and answer services, instead of just responding with a simple text string or ROS command. In short, there was no product that seemed more robust than Pocketsphinx but less robust than Google's Speech SDK.

During our investigation of these STT/TTS offerings we also learned just how expensive ROS is and how fragile it is when combined with external modules and packages. We discovered that the Raspberry Pi included on the TB3 was not nearly powerful enough to handle even the most basic two-way communication tasks. This hardware hurdle can be seen in all of our alternate attempts where we tried to circumvent the abundance of threading issues that came with running STT and TTS on the TB3.

In terms of human interaction, we ultimately discovered that there are only two effective methods that could allow any individual to interact with the TB3. We realized a few weeks into our project that voice and gestures are the only two modes of communication that everyone has in common. We were tempted to produce a solution that worked with a IR remote, or Bluetooth clicker, but we further realized that such solutions would only work for members of our class, which is an unacceptably small subset of the overall Brandeis population. This is why we chose to stick with the voice path, even though we encountered so many difficulties along the way.

From an organizational level, we discovered that human interaction was a bit more abstract than the indoor and outdoor navigation teams, since our direction was somewhat dependent on the needs of the other teams. Since we never truly discussed integration fully, we remained somewhat segregated throughout the semester and our progress was a best guess as to what the other teams might find useful. This made it difficult at times to pick a new direction, since we didn't have a lot of input as to what the other teams would like to see. We are in no way insinuating that the other teams did not support us when we had questions or asked for suggestions. We are simply highlighting the fact that our lack of continuous integration magnified the dependent nature of the human interaction team. 

## Successes and Failures
### Successes
**Pocketsphinx, Pyttsx, and ROS Kinetic**  
_Functioning Model and POC for Future Usage_  
We've created and configured Pocketsphinx with ROS Kinetic. The code should work with a stronger processor, such as a computer's.  

**Robot API**  
_Flask and ROS_  
We've created a website that can be accessible via the robot's IP address. This website can give commands to the robot or hear back from the robot.  

### Failures
**Preexisting APIs**  
_Google API Minor Failure_  
We used the Google API, but a lot of existing clouds and APIs are activated by hot words. We seemed to rig it so that we only have to say it one time, but we began to wonder if api.ai (DialogFlow) would be the best solution moving forward. The reason why we thought this was risky was because of request/client/server_session tokens and complications with the internet. Thus, our conversation in one meeting led us to want to produce our own self-contained voice recognition project.  
  
_Wit.ai_  
We were also guided to use wit.ai because someone had a project of a Campus Map that we might have been able to implement using ROS. When we discovered a ROS package for wit, it was 4 versions old, and a lot of wit/ROS syntax had changed. It would have been a great solution because of an already trained AI, but it may take time for it to be reused in the ROS world again. (wait for it to be updated, but also see an issue that the owner had resolved for me at: https://github.com/LoyVanBeek/wit_ros/issues/4#event-1335996298).  
  
**Pocketsphinx, Pyttsx, and ROS Kinetic**  
_Publisher and Subscriber_  
The architecture of a publisher/subscriber should be very simple. We tried passing in a string from the webcam so that a response would be outputted by a speaker, and having a callback, but that produced an odd threading value.  
  
_Espeak, Festival, Sound_Play_  
We tried using espeak and festival to see if it would speak using that package. They didn’t work as well, and provided the same issue. sound_play was a package from ROS, but it only plays audio files, so we don't really want to be using that. 
   
_Python Threading_  
We tried to use “from multithreading import Process” and see if we could start separate processes with the parameters to have the Turtlebot say more. With this method, the code doesn’t say anything at all.
We then tried to use “from threading import Thread,” but it delivers the same output that espeak and pyttsx did. We tried joining, terminating threads after a while, blocking threads and none of those solutions worked. 
   
_Failure of Action Servers as Discussed in The Following Email: (THE Final Voice Recognition Trial)_
> We've tried using the pyttsx action server and as a result have more proof that we may need to invest in a more powerful board for the next generation of students. Here are the tests that we ran on Leonardo yesterday (some of which are recorded with discussion between Ben and I on what the cause might be):

> 1. Tried one request for an action using the basic action_request and wait_for_server commands. Everything worked fine.

> 2. Ambitiously tried to use pocketsphinx with the actions provided. It only worked one time. We thought it was pocketsphinx so it led us to...

> 2.5. Well actually we side tracked a bit and tried to test multiple requests at one time, just by request of the user. So, we tested 3 or 4 simple requests from the server. The first 2 were fine, but we observed that as we kept requesting, it got slower and slower to respond. Around the 5th request it completely stopped, and we thought it was frozen at that time. In fact, it responded randomly around five minutes later, and this observation has led us to think that it the power of the pi can't handle the multi-threading and blocking as well as our computers.

> 3. (stemming off Step 2)...create a dummy node that feeds a string to our "action client" node. We noticed that it failed very quickly, but in our video it's creating so many threads that it interferes with the computer's processing (due to all the context switching).

> 3.5. Tried using sleep and delayed timing. Same result as 3.

> Interesting observation: In steps 2 - 3.5, if we reset the server, we'd get a bunch of "Hi I am Leonardo" responses that weren't complete from the previous iteration. Dealing with a lot of threads over a long continuous time results in errors, especially on a board that's not powerful enough.

The above failure is associated with our trial to use services. Services and actions go hand in hand in the example.  

**Robot API**  
_Raspberry Pi Express_  
Having no prior knowledge on network concepts, we were guided to use Express. We later came to discover that Flask and Express work basically the same way, Express was just out of convenience of the pi. However, we wanted to do all of our scripting with Python so that it may work with ROS. Flask was the best solution, which provided us with the success described above.  
  
*There are many failures, but in the end, no one is going to see your failures except yourself.* We've struggled a lot throughout the project iterations but we've brought so much to the table, and we've learned so much. Our failures have led to discovery and success in such an early stage of this project, so keep trying.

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
Possible improvements suggested by the Human Interaction Team include:
* _Live coding and learning in class._ Students follow along on their laptops. Include a "structured practice" segment in the class where the TAs and professors are their for guidance, but students could practice the concepts they learned in class by practicing themselves. (Ex: A lesson would be "learning to create your own ROS package" and a structured practice would be "create your own ROS package using...(insert task requirements here)").
* _An ease into class._ The course should NOT feel like a weed-out. Students are enthusiastic coming into the class and selected based on merit and passion. Thus, there needs to be a little spoon-feeding with lectures early on, then gradually an independence into their own projects. (We'd suggest that the ROS programming assignment marks this transition).
* _Possible Pre-work._ Maybe it'll be more effective to get students knowing concepts before class starts so that class starts out strong.
* _Git and Arduino Intros._ IF Arduino mBot coding stays in the course, partner it with an _Intro to Git_ because students will find it useful IF they never used git before (or in the correct way).
* _ROS Configurations._ Everyone uses the same virtual machine with ROS where all packages and such are determined beforehand. This will save a lot of time and frustration from students and it that can be allocated to something more useful. Note that we know that this is still currently being worked on, but should be finalized for next semester.
* _Team Formation._ Teams should be formed beforehand based on skills and such, but their projects should be proposed to the staff based on their interest and abilities.
* _Changing Class Times_. Possibly, two classes a week would be better than 3 hour meetings. That would account for mid-week deliverables and let students manage their time better. There should also be dedicated lab time (reserve a room and work with the robots altogether). 
* _Advanced Notice._ Resources such as the papers that we had to read would be more effective in discussion if we were assigned that task in a class meeting rather than over email. Everything specified to do should be determined earlier.

## ROS as a Framework
ROS is an effective way to start software engineers in robotics without any prior experience of hardware and electronics concepts. It has an active community, constant additions to packages, documentation from a lot of users, and more. In the future, it may be necessary to have a Computer Science hardware course that is a pre or co-requisite to this course. That may be the only time where it's appropriate to incorporate hardware into software. Other than that, additivity of the robot should be the only thing considered so that more processing power could be added as more module are added.

ROS also reinforces the concepts of what robotics should be. It should be short, concise, and simple code, where nodes are in their own world and cohesively interact with each other to make complex software. Furthermore, consider the current prerequisites of this course as well as the pool of students to be admitted: Data Structures and Algorithms and Advanced Programming in Java. This is a good way to practice code that you can see have results effectively in the real world. Some ways of modeling ROS frameworks can also be depicted by detailed graphs with edges, vectors, and nodes. Overall, we believe that ROS should not be removed from the curriculum any time soon. It is the right direction with our resources at the moment.

## Moving Forward (thoughts for the next generation)
We have designed an architecture that should be easy to pick up again at a later date, with the intention of being able to integrate/bridge interior and exterior navigation (or whatever the future focuses are).

Voice interaction should work fine when a stronger processor is being used. There needs to be a way to figure out how to deal with noise interference when using this module with exterior navigation. Additionally, the tweaks that may have to be dealt with are changing the dictionary and language models files, and adding a NLP processor to understand directions specifically for our API.

Our Robot API is good to go, with need of implementation of a possible priority queue and request/text handling and better UI design. For instance, our ATS section expects a bunch of strings coming in from time to time from different modules. (which one gets the higher priority? Think of it as a brain—the robot will have many thoughts but they would want to say the most important thing in their minds today. Or...you can have an output of many thoughts all on one page.) You may also consider publishing to different topics on the robot if you want to add new features.

Going forward, you, as the next generation, will have to decide which is best to use. If you realize substantially that there is a better way, then by all means use that. 

A final remark: the most important thing is that the human interaction team bridges all modules together. There's no way for a robot to do something right without human intervention (yet!). Ensure that you are constantly communicating with other projects to figure out ideas on how to link everything together.