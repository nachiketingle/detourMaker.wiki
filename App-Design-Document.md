## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective) 
    * [Audience](#audience) 
    * [Experience](#experience) 
  * [Technical](#technical)
    * [Screens](#Screens) 
    * [External services](#external-services) 
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[explain the goal of the app]
Here a user would be able to create new optimal routes which are able to go through different detours. There would no longer be the hassle of trying to create new routes every single time you want to add a detour or add a new destination.
#### Audience
[who is this app targeting?]
The main audience is for those going on trips and wanting to see attractions along the way. This is used for the general population of whom could drive and need to go to multiple places. However, others could use this to create their own routes, such as runners or cyclists creating their own paths.
#### Experience
[how will your users interact with this app?]
As a traveler, I want to be able to see my route and all my detours as I go along, alongside being able to see the different attractions. As a general user, I want to be able to create a route once, and not have to touch my phone again.  As a cyclist, I want to easily plan my exercise routes ahead of time.
[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]
Homescreen, Routeplanning screen, Map with route
#### External services
* [list which APIs or external services will your app use?]
GoogleMaps, Firebase?
#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
   * HomeView - Welcomes the user (LoginViewController - Maybe a login to get past results?)
   * LoginView - Login page
   * DestinationListView - Place to add final destination + detours
   * MapView - Shows map with the route
   * AttractionsView? - Pop-up that shows the attractions of the place
* View Controllers
  * [list all view controllers you will need]
   * HomeViewController 
   * ListsViewController
   * MapViewController
   * AttractionsViewController
* Other Classes
  * [list any other classes you will need]
   
#### Data models
* [list all Firebase data models your app will need]
  * User?
    * Username
    * E-mail
    * Password
    * Recent History
[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* [goals for the week]
  Finish a viable design document (Already passed)
#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
  * Finish Design Document (1 Day / 3 hours)
  * Create Login/Registration
   * Login Screen (1 hour)
   * Connecting with Firebase (3 hours)
   * E-Mail Auth (Maybe more [Google, Facebook, etc.]) (3 hours)
  * Create Destination List (3 days?)
   * Screen (1 day)
   * Storing lists logic w/ Firebase (3-4 hours)
   * Figuring out backend structure / implementing it (a LOT of time [ rest of week ])
#### Week 3
* [goals for the week]
  * Finish Destination List
    * 
  * Implementing Google maps API (No polish)
   * Go through API/JSON tutorial (1 day)
   * Implement Google Maps API for single destination (4 hours)
   * Implement Google Maps API for several destination (3 hours) (Should be easier once I did one, ...right?)
  * Implement Google Search API (No polish) (1.5 day)
   * 
#### Week 4
* [goals for the week, should be finishing all core features]
  * Finish all API implementations (1 day)
  * Start polishing app (2 days)
   * Refactoring code
   * Make it look professional
#### Week 5
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]
  * Finish Polishing
  * SUBMIT TO APP STORE
   * Name
   * Description
   * Screenshots
   * Additional Information
   * How do I do this?!?!?! :(
[Back to top ^](#)
