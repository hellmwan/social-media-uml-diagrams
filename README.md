# Social Media UML Diagrams

UML diagrams illustrating the workflow and component interactions of a social media application, including user authentication, post creation, image uploading, post storage, notifications, and friends' feed updates. Created using Visual Paradigm.

## Project Overview

This repository contains two UML diagrams that model how a user logs in to a social media application and shares a post:

| Diagram | Focus | Image | Source |
| --- | --- | --- | --- |
| Activity | The order of steps and decisions | [PNG](diagrams/activity-diagram.png) | [VPP](diagrams/activity-diagram.vpp) |
| Communication | The messages exchanged between components | [PNG](diagrams/communication-diagram.png) | [VPP](diagrams/communication-diagram.vpp) |

To view or edit the `.vpp` source files, open them in [Visual Paradigm](https://www.visual-paradigm.com/).

## Diagrams

### 1. Activity Diagram

![Activity diagram of the login and post sharing workflow](diagrams/activity-diagram.png)

The workflow is divided into six swimlanes: User, Mobile App, Media Storage, Post Service, Notification Service, and Friend's Feed.

1. **Authentication:** The user logs in to the mobile app, which checks the credentials.
2. **Login result:** If the credentials are valid, the app responds with a "Login Success" message. If not, the login is not accepted and the flow ends.
3. **Post creation:** The user starts creating a post, which can contain text, an image, or both.
4. **Image check:** If the post includes an image, the image is uploaded to media storage and its URL is retrieved. Otherwise, the upload is skipped.
5. **Submission:** The text and/or image URL is sent to the Post Service.
6. **Storage:** The Post Service saves the post.
7. **Notification and feed update:** The Notification Service is triggered and the friends' feeds are updated.
8. **Completion:** The user receives a "Success Message" and the flow ends.

### 2. Communication Diagram

![Communication diagram of the messages between components](diagrams/communication-diagram.png)

This diagram shows a successful login followed by sharing a post with an image. The numbers give the order of the messages.

| # | From | To | Message |
| --- | --- | --- | --- |
| 1 | User | Mobile App | Sends login information |
| 2 | Mobile App | User | Shows login success message |
| 3 | User | Mobile App | Starts post creation |
| 4 | Mobile App | Media Storage | Uploads the image |
| 5 | Media Storage | Mobile App | Returns the image URL |
| 6 | Media Storage | Post Service | Sends the post (text and image URL) |
| 7 | Post Service | Post Service | Saves the post to the database |
| 8 | Post Service | Notification Service | Sends notification to friends |
| 9 | Notification Service | Friend's Feed | Updates the friends' feed |
| 10 | Post Service | Mobile App | Sends post success response |
| 11 | Mobile App | User | Shows post shared successfully message |

## Tools Used

- Visual Paradigm
- UML (Unified Modeling Language)
- Git and GitHub

## Purpose

These diagrams demonstrate core software engineering concepts:

- **Workflow modeling:** describing actions, decisions, and outcomes from start to finish.
- **Component interaction:** showing which part of the system is responsible for each step.
- **System communication:** showing the order of the messages exchanged between components.
