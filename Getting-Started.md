# Table of Contents
* [Overview](#overview)
* [Deployment](#deployment)
  * [Hosting the Plugin](#hosting-the-plugin)
  * [Deploying the Hootsuite App](#deploying-the-hootsuite-app)

# Overview

The Hootsuite Integration is an open source starter project that provides functionality to send a social media interaction from Hootsuite to be ACD routed in the contact center. The project contains a plugin for Hootsuite and an addin for the .NET and Interaction Desktop clients. 

# Deployment

Hootsuite apps are typically installed from the [Hootsuite App Directory](http://appdirectory.hootsuite.com/), but this integration is not published. To use this integration in Hootsuite, there are two primary tasks that must be completed:

## Hosting the Plugin

The [plugin page](https://github.com/InteractiveIntelligence/HootsuiteIntegration/tree/master/src/sendToIninPlugin) must be hosted on a secure (HTTPS) web server. The choice of web server is arbitrary as long as it is capable of serving the required files via HTTPS (Hootsuite requires all apps to be served via HTTPS).

## Deploying the Hootsuite App

The app must be deployed to Hootsuite before it can be used. There are two options:

* **Public App** - A public app is available to any Hootsuite user via the [Hootsuite App Directory](http://appdirectory.hootsuite.com/). This option is primarily suited for a partner that has made modifications to the integration and wishes to resell and support the integration for use by any customer.

* **Private App** - A private app is available only to specific named users. This allows the app to be deployed to only selected employees and does not make it generally available to other Hootsuite users. This option is primarily suited for single-customer deployments that have customer-specific features or where the partner/customer simply does not wish to resell and support the app for use by the entire Hootsuite user base.