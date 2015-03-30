# Table of Contents
* [Using the Hootsuite App](#using-the-hootsuite-app)
  * [Sending a post to ININ](#sending-a-post-to-inin)

# Using the Hootsuite App
## Sending a post to ININ
1. Find a post to send to the contact center. When hovering over the post, open the Hootsuite actions menu.

  [[img/hootsuite_4.png]]

2. If prompted, log in using your CIC credentials (Windows domain credentials will not work here). The session will be maintained while active in the Hootsuite dashboard. Note that the app will default to the default ICWS ports, based on the servername scheme, if no port is specified. This is 8018 for HTTP and 8019 for HTTPS. Note that HTTP typically won't work because Hootsuite requires HTTPS for the dashboard, and most browsers will block HTTP communication on a site that is using HTTPS.

  [[img/hootsuite_1.png]]

3. Fill out the _Create Interaction_ form and click the _Create Interaction_ button when finished. All fields are required.

  * **Subject** - A short message that will be used in the remote name of the interaction
  * **Priority** - Low, Medium, High, or Urgent. These options _can_ be used in custom ACD routing, but are not by default.
  * **Reason** - Configurable reasons for use by the agent. This data is not used for anything other than informational displays.
  * **Workgroup** - Configurable workgroup list. This is the CIC workgroup that will be used for routing.
  * **Notes** - Freeform notes for the agent. Put any verbose information here.
  * **Original Post** - This displays the contents of the original post for reference.

  [[img/hootsuite_2.png]]

4. The _Interaction Created_ screen will be displayed for three seconds. The _Click to close_ link can be used to close the window immediately.

  [[img/hootsuite_3.png]]