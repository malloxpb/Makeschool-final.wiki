

### App Design

#### Objective
The objective of the app is helping people to plant a tree in their house. Since the living place is much more relaxing with the trees, planting trees can help people to relax.

This app is targeting anybody that is interested in planting trees in their house

#### Experience
[how will your users interact with this app?]

Users will first be introduced to buy a tree base, seed to plant the tree. Then they can take pictures of the plants that they can share on social media. The app will then guide them how to take care of their trees and observe the tree growth. It also reminds people to water their trees regularly.

[Back to top ^](#)

---

### Technical

#### Screens
There will be 5 screens:
  * Home page
  * Camera to take pictures of the trees
  * Current tree information
  * Watering reminder
  * Rewarding system (where people can compete with one another on social media)

#### External services
* [list which APIs or external services will your app use?]
  * Firebase (to store user data for the view controllers and the reward system in the future)
  * Facebook SDK to enable the sharing functionality from the app

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
    + Home
    + Tree
    + Water
    + Reward

* View Controllers
  * [list all view controllers you will need]
    * HomeViewController
    * TreeViewController
    * WaterViewController
    * RewardViewController

* Other Classes
  * [list any other classes you will need]
    * User



#### Data models
* [list all Firebase data models your app will need]
  * Storage and database tree for the pictures
  * Store the user achievement data to share on social network such as Facebook
  
[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
  * [goals for the week]: Init and finish the Home view controller
  * Monday - Wednesday:
    * Build the app design document
    * Init the project
    * Build the home view controller using navigation controller, set it as init view controller
    * Style the home view controller
  * Thursday and Friday:
    * Check the app design document and apply changes to it (if needed)
    * Read more about planting tree document and update the document with the stages for the app
    * Sketch the possibilities of things that can happen when users plant their trees:
       * For example: when the trees do not look good, what should we do with it? May be subtracting points from the user rewarding system?

#### Week 2
_finishing a usable build_
  * Monday - Wednesday:
    * Implement the camera for the app [Monday]
    * Add firebase cocoapods package to the project and install it [Monday]
    * Implement signing in with Facebook using [Facebook SDK](https://developers.facebook.com/docs/ios/getting-started) [Tuesday]
    * Build the database tree for Firebase, save user information on the database[Wednesday]
    * Save the images to Firebase database and storage [wednesday]
  * Thursday and Friday
    * Save the image link to use on TreeViewController [Thursday]
    * Init the Tree View Controller, make it with 2-3 labels to store the data from the Firebase, which is about planting tree tutorials [Thursday]
    * Show the most recent photo that the user has posted to the social media, show it side-by-side the tree animation, which implies the condition of the tree. If the user has not updated it for a long time, the animated tree will turn yellow, if the user update it regularly, then the tree will turn green and have flowers (for example) [Friday]
    * Make sure that the animation and UI look nice and smooth [ Friday]

#### Week 3
  * [goals for the week]: Implement the information on the view controllers
  * Monday - Wednesday:
    * Make a tree of data (JSON) and upload it to Firebase Database branch called PlantingTree
    * Show the tree data to the view controller based on the condition of the tree and the last time that the user updated his/her tree
    * Implement the Facebook SDK based on [this](https://developers.facebook.com/docs/sharing/ios)
    * Create the Share Button on the Tree View Controller and let user share the image to Facebook
    * Implement the camera button so that the user can update the picture
  * Thursday and Friday:
    * Make sure that everything on the Tree View Controller look polished and nice
    * Find out how to make the Notification for the Water Reminder system 
    * Prepare for the Water Reminder system and init the view controller
    * Add the background to the view controller to make it look nice

#### Week 4
  * [goals for the week, should be finishing all core features]
  * Monday - Tuesday:
    * Make the check box in the Water reminder view controller so that the user can confirm that he/she has watered the tree
    * Push the notification if the User has not checked the checkbox after a few hours of the expected schedule
    * Prepare for the streak system, which will give user points if the user has taken care of the tree properly in a week
  * Wednesday to the end of the week
    * Init the Reward View Controller
    * Create a round box show user's Facebook profile picture and name
    * Create a tree in the view controller that shows the streak, lock all of them until the user unlock it by gaining rewards throughout the tree planting process [2 days for this task, thursday and friday]


#### Week 5
_starting the polish_
  * [goals for the week]
  * Monday - Wednesday
    * Implement the Facebook sharing functionality for the rewards that user has achieved
    * Ask user for the permission to share the post on their Facebook
  * Thursday and Friday
    * If we have time, we can work on implementing the leaderboard view controller
    * Init the leaderboard view controller
    * Implement it with the table cell view controller
    * Show the users with the highest score on the top
 	
#### Week 6
_submitting to the App Store_
  * [goals for the week, should be finishing the polish -- demo day on Saturday!]
    * Spend the whole week testing the app, focus on the core functionality, such as the tree view controller and the facebook sharing part
    * Fix the bugs if there is any. 
    * Polish the app the last time and submit the app

[Back to top ^](#)


