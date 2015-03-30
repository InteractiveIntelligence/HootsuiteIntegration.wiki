# Table of Contents
* [Developer's Guide](#developers-guide)
  * [Overview](#overview)
  * [Send To ININ Plugin](#send-to-inin-plugin)
    * [Directory Structure](#directory-structure)
    * [Process Overview](#process-overview)
    * [Development Notes](#development-notes)
  * [Hootsuite Client Addin](#hootsuite-client-addin)
    * [Project Overview](#project-overview)
      * [HootsuiteClientAddin Project](#hootsuiteclientaddin-project)
      * [HootsuiteClientAddinInstaller](#hootsuiteclientaddininstaller)

# Developer's Guide
## Overview

The integration is composed of two primary pieces: the _Send To ININ Plugin_ and the _Hootsuite Client Addin_. 

The _Send To ININ Plugin_ is a Hootsuite App that allows a Hootsuite user to send a post to CIC to be ACD routed to an agent.

The _Hootsuite Client Addin_ is an addin for the Interaction Client .NET Edition that delivers Hootsuite information stored on an interaction to the agent; the agent is not required to be a Hootsuite user. 

## Send To ININ Plugin
### Directory Structure

[[img/devguide_1.png]]

* **img** - Images used in the integration. This includes logos and social media network icons.
* **scripts** - JavaScript files
  * **common.js** - Scripts used by the integration pages. Contains general functions as well as all ICWS related code.
  * **jquery-2.1.3.min.js** - jQuery version 2.1.3
  * **jquery.cookie-1.4.1.min.js** - jQuery Cookie add-on library version 2.1.3
* **login.html** - The login page. Redirects to _my\_handler.html_ on successful login
* **my_handler.html** - Collects information from the user and creates the generic interaction using ICWS. 
* **my_plugin.html** - The initial Hootsuite integration page. Contains the Hootsuite API event handlers to register and respond when a user clicks 'Send to ININ'. This action loads login.html in the popup window.

### Process Overview

1. _my\_plugin.html_ is loaded when the Hootsuite dashboard is loaded. This file registers for the _sendtoapp_ Hootsuite event. It also periodically checks for the session cookie to keep the ICWS session alive.
2. When _sendtoapp_ is invoked, the following actions are taken: 
  1. The Hootsuite social media post information is stored in a cookie. The name of the cookie is the ID of the social media post. Note that the _post.attachments_ and _post.conversation_ elements are cleared before storage. This is because neither are used and the additional data was causing the cookie to be greater than the maximum cookie size limit.
  2. A Hootsuite custom popup window is opened to _login.html_ with the post ID and the Hootsuite _pid_ specified in the querystring.
3. _login.html_ checks to see if an active session exists. If a session does not exist, it prompts the user to log in. Upon successful login or an existing session, the custom popup window is redirected to _my\_handler.html_ with the post Id and _pid_.
4. _my\_handler.html_ loads the Hootsuite post data from the post ID in the querystring. This data populates the create interaction form. When the user has completed the form and clicks the 'Create Interaction' button, the generic interaction is created via the following process:
  1. The generic interaction is created on the designated workgroup queue with the remote name set to "[Hootsuite][_\<priority>_] _subject_". The interaction ID is returned by the ICWS resource.
  2. The interaction ID is used to set the following attributes (in one POST message):
    * **Hootsuite_RawData** - The raw JSON data from Hootsuite
    * **Hootsuite_Subject** - The subject text
    * **Hootsuite_PriorityKey** - The key for the selected priority
    * **Hootsuite_Priority** - The text for the selected priority
    * **Hootsuite_ReasonKey** - The key for the selected reason
    * **Hootsuite_Reason** - The text for the selected reason
    * **Hootsuite_WorkgroupKey** - The key for the selected workgroup (this is the value used for the CIC workgroup queue name and must match the CIC workgroup name exactly)
    * **Hootsuite_Workgroup** - The text for the selected workgroup (this is a display name and does not need to match any workgroup name)
    * **Hootsuite_Notes** - The notes text
  3. After the attributes are set, the custom popup is cleared, a success message is displayed, and it closes itself automatically after three seconds.

### Development Notes
* The process to create an interaction is currently coded to create the interaction and then set the required attributes on the interaction. This approach _**will**_ create a race condition between ACD processing/assignment and when the attributes get set by the second ICWS call. This is currently coded this way to work around a bug where ICWS cannot set the attributes as defined in _additionalAttributes_ on the create interaction request. The suggested fix for the race condition is to put a sleep step (suggestd 0.5 second loop) in custom ACD processing handlers to wait for the attributes to be set before initiating ACD processing. This will allow the attributes to be used for both ACD routing and for the Hootsuite addin to display the Hootsuite data correctly.
* In _scripts/common.js_, te _dataFilter(data, type)_ function preprocesses all responses from ICWS. If there is no body, it returns an empty JSON body. Otherwise, it returns the body content untouched. This is necessary to prevent a jQuery error (Unexpected end of input) when parsing the response body. ICWS has a bug where it will send a response status of 200 and Content-Type header indicating a JSON body when there is [intentionally] no body in the response (it should return 204 "No Content" and no Content-Type header to indicate that there is no body). Because the status code and content type indicate that there should be a body, jQuery tries to parse the empty body and errors out without calling any of the callbacks (success, error, or complete). Setting the empty body works around this by allowing the body parsing to succeed even though there isn't supposed to be a body.
* As of this writing, the reasons, workgroups, and page URLs are hardcoded. These will need to be updated prior to deployment. _my\_handler.html_ contains the reasons (inin_reasonList) and workgroups (inin_workgroupList) defined in the page's inline JavaScript. All of the HTML pages have hardcoded URLs to refer to the next page in the sequence. These values will need to be changed prior to deployment.

## Hootsuite Client Addin
### Project Overview
The project is a Visual Studio 2013 project.

[[img/devguide_2.png]]

#### HootsuiteClientAddin Project
The client addin is a C# class library project. 

* The primary file is _HootsuiteAddin.cs_. This is the entry point for the client addin. The tab content is delivered by _view/HootsuiteInteractions.xaml_ and is hosted in an ElementHost (to allow WPF content in a WinForms application).
* _viewModel/AddinViewModel.cs_ is the primary view model and contains the IQueue object that watches the user's queue for incoming interactions. This class handles those interactions and adds new interactions to  AddinViewModel.Interactions as a _InteractionViewModel_ type (viewModel/InteractionViewModel.cs).
* Within _view/HootsuiteInteractions.xaml_, InteractionViewModel objects are presented by _view/InteractionView.xaml_.

#### HootsuiteClientAddinInstaller
The installer is a basic WIX installer.

* The _.wixproj_ file contains a custom _<Target>_ element to specify the filename of the MSI to include the version number from the addin DLL.
* _Product.wxs_ contains the WIX configuration to create the installer.









