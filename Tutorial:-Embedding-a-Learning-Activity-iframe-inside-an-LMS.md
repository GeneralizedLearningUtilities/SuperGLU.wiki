# Overview
A common issue for learning management systems (LMS) and other learning environments is that it is hard to embed arbitrary web resources whose scores and behavior feeds back into the larger record of the learner's progress.  The original solutions to this problem developed standards such as the ADL SCORM and IMS Global Common Cartridge formats, which essentially allowed an LMS to act as a "web player" for the object. Given the relative non-standardization browsers for JavaScript and HTML in the early 2000's, it could be argued that approach made sense at that time. Unfortunately, these approaches struggled significantly to accommodate adaptive or highly-dynamic content meaningfully (e.g., intelligent tutoring systems and simulations).

However, by leveraging HTML5 `postMessage` functionality, it is now possible to embed essentially any web-based resource into an LMS with relatively little modification to the HTML and typically no modification to server-side code for the learning resource.  An example of this kind of functionality is shown in the reference implementation example <a href="https://github.com/GeneralizedLearningUtilities/SuperGLU/tree/master/Examples/SimpleParentChildHTML">Simple Parent-Child HTML</a>.  In this example, the Parent represents an LMS page that opens some arbitrary child activity in an iframe embedded into its main site. This Parent frame waits for certain messages from the child activity to determine if the learner is still working on the activity and their score when they are done.

This requires only one type of Message Gateway: an HTML5 `postMessage` gateway.  The `postMessage` protocol allows sending JavaScript object messages between a browser frames that live on different web sites (e.g., cross-domain communication).  In the past, such communication was not possible due to security concerns.  However, this protocol allows accepting messages only from special sites (i.e., a whitelist) and also does not allow any website to directly view or run code on a different website page (i.e., messages are just data, no code).

# Testing the Example
This example can be tested easily.  First, download the source code from the GIT repository.  Since this example depends only on JavaScript, it can be run directly on any machine with a modern browser, without any additional installation.
1. Download the source code as a <a href="https://github.com/GeneralizedLearningUtilities/SuperGLU/archive/master.zip">zip file</a> or through a git pull.
2. Navigate to <download location>/SuperGLU/Examples/SimpleParentChildHTML
3. Open "Parent.html"

You should now see a page that looks like:
![Waiting for Activity to Finish](http://postimg.org/image/5u4vee8pf/)

http://postimg.org/image/4dtcw95sj/
http://postimg.org/image/gv00jf0yb/