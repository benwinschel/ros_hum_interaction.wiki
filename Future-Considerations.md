## Future Considerations

While the semester may be ending, we hope that the next generation of students will find this code useful and be able to expand on it. These are some additional features that we would have liked to implement but did not have the time to:
* Using a Priority Queue for the Anything to Say endpoint, so messages relating to obstacle avoidance, goal completion, or hardware state will take precedence over messages about location or interaction if such messages happen to arrive concurrently.
* Actually implement a voice synthesizer, perhapns with the help of the CompLing department, so that when the Anything to Say endpoint retrieves a message from the queue, it is able to present as HTML as well as speak it to the user. This would expand into STT as well, allowing an individual to speak a command or phrase, have some ML produce the potential text output and then have that text be PUT onto the web server.
