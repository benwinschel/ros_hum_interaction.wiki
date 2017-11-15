## Dependencies

The dependencies for the API can be found at the top of the **api.py** file:

```
from flask import Flask, request, render_template, make_response
from flask_restful import Resource, Api
import rospy
import Queue
from geometry_msgs.msg import Twist
from std_msgs.msg import String
from multiprocessing import Process
from threading import Thread
from playsound import playsound
```
All the python dependencies can be found on the Python 2.7 documentation. To install playsound run `sudo pip install playsound`. Its usage can be seen in **api.py** as well.