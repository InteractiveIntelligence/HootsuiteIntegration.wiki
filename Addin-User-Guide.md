# Table of Contents
* [Addin User Guide](#addin-user-guide)
  * [Installation](#installation)
  * [Adding the addin page to the .NET client](#adding-the-addin-page-to-the-net-client)
  * [Using the addin](#using-the-addin)

# Addin User Guide
## Installation
To install the addin, see the [Addin Installation and Configuration Guide](https://github.com/InteractiveIntelligence/HootsuiteIntegration/wiki/Addin-Installation-and-configuration)

## Adding the addin page to the .NET client

1. Right click in the client and select _New View..._
2. Select the _Hootsuite_ category, select the _Hootsuite Addin_ view, then click _OK_ to add the addin page.

  [[img/addin_usersguide_1.png]]

3. The Hootsuite addin tab will be added to the client

  [[img/addin_usersguide_2.png]]

## Using the addin
Hootsuite interactions in queue will show as generic interactions and will have the remote name set to the following format: "[Hootsuite][_\<priority>_] _subject_". The example image has a priority of _Medium_ and a subject of _Opportunity for review_ and thusly the subject: "[Hootsuite][Medium] Opportunity for review"

  [[img/addin_usersguide_3.png]]

For Hootsuite interactions in My Interactions (assigned to a user), the addin will display information about the interaction. All of the content in the addin is read-only, but the globe-arrow button in the lower right hand corner of the social media post will open the post on the social media site (facebook.com or twitter.com) in the user's default browser. Note that the user must be able to see the post with their logged in social media account. For example, facebook posts might have been posted privately to a corporate account but the agent's personal account does not have access to see private messages to the corporate account.

  [[img/addin_usersguide_4.png]]

A full view of the client with a Hootsuite interaction

  [[img/addin_usersguide_5.png]]

When a second Hootsuite interaction is handled by the agent, a second tab will be added in the Hootsuite addin. When the interactions are selected by the user, the corrosponding tab will be shown in the Hootsuite addin.

  [[img/addin_usersguide_6.png]]
