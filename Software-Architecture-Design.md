### High-Level Overview

The Fiserv onboarding application is composed of several key components, each responsible for specific functions. These components work together to provide a pleasant onboarding experience for the new employees in Fiserv. 

***

### Component Breakdown

Teaser Page
* First launch of the application, users are greeted with a teaser page that provides an overview of the company.

Help Page
* After the teaser page, users are directed to the help page that provides information on how to navigate through the application.

Home

_The home page serves as the central hub of the application._
* Experience (EXP) bar to track users’ progression.
* User icon display
* Horizontally scrollable panel showing achievements.

Application Bar
 
_The application bar is displayed throughout the app on most screens that provides quick access to various sections of the application._
* Navigation Bar (Teaser, Help Page, FAQ, Settings)
* User ranking display
* User Icon

Navigation Bar
 
_The navigation bar offers easy access to different sections of the application._
* Home
* Achievements
* General Checklist
* Colleagues
* Modules

Settings Page
* Change password
* App customization
* Logout

Profile Page
* User icon customization
* EXP and name display
* Send introduction to colleagues

Modules

_In the modules section, new employees are able to select a module that contains the following tasks._
* Reading Tasks
* Watching Tasks
* Quiz Tasks

***

### Key Design Decisions

Firebase Backend Integration

> We decided to integrate firebase as the backend for our application. Firebase provides a scalable and real-time database solution which provides data synchronization across devices. This allows the team to focus on delivering a responsive and interactive onboarding experience.

Component-Based Architecture

> We are using Android’s native components and Firebase’s Realtime database and firestore. This ensures ease of maintenance, enabling us to update individual components independently and efficiently.


