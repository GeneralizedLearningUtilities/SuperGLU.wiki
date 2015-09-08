A common case where the functionality of the SuperGLU library is to allow many different iframes to be embedded as activities into a single learning system, such as a learning management system (LMS). This shows a two-frame example of this functionality, which can be quickly adapted by someone with 

Skills Needed: Basic HTML and JavaScript proficiency
Hardware Needed for Tutorial: None
Hardware Needed for Real-Life Use: A web server able to host static files for HTML and JavaScript (e.g., even a DropBox 'public' folder which can host an HTML file will work)

## Testing and Understanding the Example
This example can be tested easily.  First, download the source code from the GIT repository.  Since this example depends only on JavaScript, it can be run directly on any machine with a modern browser, without any additional installation.
1. Download the source code as a <a href="https://github.com/GeneralizedLearningUtilities/SuperGLU/archive/master.zip">zip file</a> or through a git pull.
2. Navigate to <download location>/SuperGLU/Examples/SimpleParentChildHTML
3. Open "Parent.html"

When you open this page, it will have three main states, from the standpoint of the Parent page.  These states are each associated with a specific message:
1. `Loaded` Message - Waiting for the child page activity to be `Loaded`
2. `Heartbeat` Messages - Monitoring that the child page has not failed or broken during the activity, by monitoring a heartbeat message. 
3. `Completed` Message - Receiving a message that the child page activity is `Completed` and has some score.

You should now see a page that looks like:
![Waiting for Activity to Finish](http://postimg.org/image/5u4vee8pf/)

You can change the score and press the button and it should then look like:
![Activity Done and Score Displayed](http://postimg.org/image/4dtcw95sj/)

You have now submitted a score from the internal frame, based on your behavior.  I hope you gave yourself a good score, because this will go on your permanent record! Just kidding. Actually, because the Parent.html page has no server associated with it, this score is not recorded. In a real life application, the LMS or other learning environment would log this score in their database for later display and analysis.

Clicking the button calls: 
    var onClickTheOnlyButton = function(){
        var score = parseFloat(document.getElementById("MyScore").value);
        SIMPLE_ACTIVITY_SERVICE.sendCompletedMessage(score);
        HEARTBEAT_SERVICE.stop();
    };
Two services are called during this function. One sends a score and one shuts off the heartbeat for the activity, indicating that it is done.

### Submitting a Score
The first one sends the score out, so that it can be recorded.  This is done using a function on a simple custom service for the frame, the SimpleActivityService class.  It has a function:
    self.sendCompletedMessage = function sendCompletedMessage(score){
        var actor = getParameterByName('student'),
            itemId = window.location.protocol + window.location.pathname,
            context = {};
            context['classId'] = getParameterByName('class');
            context['groupId'] = getParameterByName('group');
            context['referrerId'] = getParameterByName('referrerId');
        var msg;
        msg = SuperGLU.Messaging.Message(actor, COMPLETED_VERB, itemId, 
                                         score, Messaging.INFORM_ACT, context);
        self.sendMessage(msg);
   };

This function creates a message with the score (`SuperGLU.Messaging.Message`), and then sends it (`self.sendMessage`).  Each message is in the form `Message(actor, verb, object, result, speechAct, context)`.  This is called the `Completed' message.  All messages will be named after their verb, which is the second parameter. You will notice that the parameters for the `Completed` message are:
* actor (str): The name or id for the student
* verb (str): "Completed", because we are saying the student completed this activity
* object (str): The activity that the student completed.  In this case, it is some `itemId`, like a problem number.
* result (float): The score for the activity.  Typically this is chosen to range between 0 and 1 for convenience.
* speechAct (str): "Inform", because we are informing anyone who reads this message about this event.
* context (mapping): A mapping in the form {'key' : value} that contains extra information relevant to what occurred.  In this example, we have a `classId` (e.g., a unique id for the students' classroom), a `groupId` (e.g., their school, perhaps), and a `referrerId` (e.g., a unique id for the system that hosts the parent page). Any extra information that might be useful can be stored in the context object.

The item identifier could be anything appropriate to link to that activity (i.e., not just an href). We have the extra context fields in a dictionary to include all sorts of other useful data.  Other popular things to send along things like the browser type (JavaScript: `navigator.UserAgent`) or a session unique ID.  Timestamps are already added automatically to every message, so you know when the message was created. It is the responsibility of destination services to record when they received those messages, if that is important.

In this example, we have taken much of the information 

### Sending a Heartbeat Message
SIMPLE_ACTIVITY_SERVICE.sendLoadedMessage();
http://postimg.org/image/gv00jf0yb/

### Sending a Loaded Message

# Rationale for this Example
A common issue for learning management systems (LMS) and other learning environments is that it is hard to embed arbitrary web resources whose scores and behavior feeds back into the larger record of the learner's progress.  The original solutions to this problem developed standards such as the ADL SCORM and IMS Global Common Cartridge formats, which essentially allowed an LMS to act as a "web player" for the object. Given the relative non-standardization browsers for JavaScript and HTML in the early 2000's, it could be argued that approach made sense at that time. Unfortunately, these approaches struggled significantly to accommodate adaptive or highly-dynamic content meaningfully (e.g., intelligent tutoring systems and simulations).

However, by leveraging HTML5 `postMessage` functionality, it is now possible to embed essentially any web-based resource into an LMS with relatively little modification to the HTML and typically no modification to server-side code for the learning resource.  An example of this kind of functionality is shown in the reference implementation example <a href="https://github.com/GeneralizedLearningUtilities/SuperGLU/tree/master/Examples/SimpleParentChildHTML">Simple Parent-Child HTML</a>.  In this example, the Parent represents an LMS page that opens some arbitrary child activity in an iframe embedded into its main site. This Parent frame waits for certain messages from the child activity to determine if the learner is still working on the activity and their score when they are done.

This requires only one type of Message Gateway: an HTML5 `postMessage` gateway.  The `postMessage` protocol allows sending JavaScript object messages between a browser frames that live on different web sites (e.g., cross-domain communication).  In the past, such communication was not possible due to security concerns.  However, this protocol allows accepting messages only from special sites (i.e., a whitelist) and also does not allow any website to directly view or run code on a different website page (i.e., messages are just data, no code).A common case where the functionality of the SuperGLU library is to allow many different iframes to be embedded as activities into a single learning system, such as a learning management system (LMS). This shows a two-frame example of this functionality, which can be quickly adapted by someone with 

Skills Needed: Basic HTML and JavaScript proficiency
Hardware Needed for Tutorial: None
Hardware Needed for Real-Life Use: A web server able to host static files for HTML and JavaScript (e.g., even a DropBox 'public' folder which can host an HTML file will work)

# Testing and Understanding the Example
This example can be tested easily.  First, download the source code from the GIT repository.  Since this example depends only on JavaScript, it can be run directly on any machine with a modern browser, without any additional installation.
1. Download the source code as a <a href="https://github.com/GeneralizedLearningUtilities/SuperGLU/archive/master.zip">zip file</a> or through a git pull.
2. Navigate to <download location>/SuperGLU/Examples/SimpleParentChildHTML
3. Open "Parent.html"

You should now see a page that looks like:
![Waiting for Activity to Finish](http://postimg.org/image/5u4vee8pf/)

You can change the score and press the button and it should then look like:
![Activity Done and Score Displayed](http://postimg.org/image/4dtcw95sj/)

You have now submitted a score from the internal frame, based on your behavior.  I hope you gave yourself a good score, because this will go on your permanent record! Just kidding. Actually, because the Parent.html page has no server associated with it, this score is not recorded. In a real life application, the LMS or other learning environment would log this score in their database for later display and analysis.

Clicking the button calls: 
    var onClickTheOnlyButton = function(){
        var score = parseFloat(document.getElementById("MyScore").value);
        SIMPLE_ACTIVITY_SERVICE.sendCompletedMessage(score);
        HEARTBEAT_SERVICE.stop();
    };
Two services are called during this function. One sends a score and one shuts off the heartbeat for the activity, indicating that it is done.

## Submitting a Score
The first one sends the score out, so that it can be recorded.  This is done using a function on a simple custom service for the frame, the SimpleActivityService class.  It has a function:
    self.sendCompletedMessage = function sendCompletedMessage(score){
        var actor = getParameterByName('student'),
            itemId = window.location.protocol + window.location.pathname,
            context = {};
            context['classId'] = getParameterByName('class');
            context['groupId'] = getParameterByName('group');
            context['referrerId'] = getParameterByName('referrerId');
        var msg;
        msg = SuperGLU.Messaging.Message(actor, COMPLETED_VERB, itemId, 
                                         score, Messaging.INFORM_ACT, context);
        self.sendMessage(msg);
   };

This function creates a message with the score (`SuperGLU.Messaging.Message`), and then sends it (`self.sendMessage`).  Each message is in the form `Message(actor, verb, object, result, speechAct, context)`.  This is called the `Completed' message.  All messages will be named after their verb, which is the second parameter. You will notice that the parameters for the `Completed` message are:
* actor (str): The name or id for the student
* verb (str): "Completed", because we are saying the student completed this activity
* object (str): The activity that the student completed.  In this case, it is some `itemId`, like a problem number.
* result (float): The score for the activity.  Typically this is chosen to range between 0 and 1 for convenience.
* speechAct (str): "Inform", because we are informing anyone who reads this message about this event.
* context (mapping): A mapping in the form {'key' : value} that contains extra information relevant to what occurred.  In this example, we have a `classId` (e.g., a unique id for the students' classroom), a `groupId` (e.g., their school, perhaps), and a `referrerId` (e.g., a unique id for the system that hosts the parent page). Any extra information that might be useful can be stored in the context object.

The item identifier could be anything appropriate to link to that activity (i.e., not just an href). We have the extra context fields in a dictionary to include all sorts of other useful data.  Other popular things to send along things like the browser type (JavaScript: `navigator.UserAgent`) or a session unique ID.  Timestamps are already added automatically to every message, so you know when the message was created. It is the responsibility of destination services to record when they received those messages, if that is important.

In this example, we have taken much of the information 

## Sending a Loaded Message
SIMPLE_ACTIVITY_SERVICE.sendLoadedMessage();
http://postimg.org/image/gv00jf0yb/

## Sending a Loaded Message

# Rationale for this Example
A common issue for learning management systems (LMS) and other learning environments is that it is hard to embed arbitrary web resources whose scores and behavior feeds back into the larger record of the learner's progress.  The original solutions to this problem developed standards such as the ADL SCORM and IMS Global Common Cartridge formats, which essentially allowed an LMS to act as a "web player" for the object. Given the relative non-standardization browsers for JavaScript and HTML in the early 2000's, it could be argued that approach made sense at that time. Unfortunately, these approaches struggled significantly to accommodate adaptive or highly-dynamic content meaningfully (e.g., intelligent tutoring systems and simulations).

However, by leveraging HTML5 `postMessage` functionality, it is now possible to embed essentially any web-based resource into an LMS with relatively little modification to the HTML and typically no modification to server-side code for the learning resource.  An example of this kind of functionality is shown in the reference implementation example <a href="https://github.com/GeneralizedLearningUtilities/SuperGLU/tree/master/Examples/SimpleParentChildHTML">Simple Parent-Child HTML</a>.  In this example, the Parent represents an LMS page that opens some arbitrary child activity in an iframe embedded into its main site. This Parent frame waits for certain messages from the child activity to determine if the learner is still working on the activity and their score when they are done.

This requires only one type of Message Gateway: an HTML5 `postMessage` gateway.  The `postMessage` protocol allows sending JavaScript object messages between a browser frames that live on different web sites (e.g., cross-domain communication).  In the past, such communication was not possible due to security concerns.  However, this protocol allows accepting messages only from special sites (i.e., a whitelist) and also does not allow any website to directly view or run code on a different website page (i.e., messages are just data, no code).