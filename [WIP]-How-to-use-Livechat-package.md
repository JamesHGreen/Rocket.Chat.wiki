Rocket.Chat had LiveChat integration as a feature for a long time.  

Recently, the demand for production-grade LiveChat has increased, and we started a completely rewrite of the package.

This document is instructions on setting up the new LiveChat  _work-in-progress_ version.
 
**_IMPORTANT Warning: this new livechat package is still under heavy development, it's not recommended for production._**

**Livechat package is only on develop builds at the moment**

# Introduction

Livechat package adds the ability to embed a pop-up support chat to your website.

# How to use it

First, you have enable Livechat support on your Rocket.Chat instance. Go to `Administration > Settings > Livechat` and enable it.

After enabled, the admin will have access to *Livechat manager* through a new menu called `Livechat` at the top left corner drop down menu.

At *Livechat manager* you'll have the following options:

## User management

You can add new livechat manager users and agents.

In order to start receiving incoming live chats you need to include some livechat agents.

## Departments

You can have the following behavior according on how many department you have created:

* No departments: all livechat agents will receive incoming chats using a round robin rule;
* One department: all incoming chats will be offered to agents **only** on that deparment using a round robin rule; 
* More than one department: the visitor will have to choose with what department he wants to talk to at registration.

## Triggers

You can configure one trigger to your livechat widget. Fill the condition field and the action field.

## Installation

Grab the code and put on the website you wish to provide support.

## Appearance

Edit the appearence of the livechat widget.