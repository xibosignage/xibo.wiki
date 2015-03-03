# Introduction
Design and Implement a change to the Xibo CMS so that Users and User Groups can have a library quota which they are not able to exceed.

## Status
The current status and the username of the:

 - Reporter = @laercionit
 - Drafter = @dasgarner
 - Implementer = @dasganrer

# User Story
Installations which provide access to multiple customers (many customers in one CMS) may want to grant user group / user quotas in order to control the amount of content uploaded by those customers.

# Implementation
A broad description of the changes required.

## Effected Software
 - Xibo CMS
 - Xibo API

## DB Schema Changes
 - Settings on User Group record (user specific groups and multi-user groups)