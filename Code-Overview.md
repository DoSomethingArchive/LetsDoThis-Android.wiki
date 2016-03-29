This page provides a brief review of the app code and how it's structured. By no means comprehensive, the goal here is primarily to point the reader in the right general direction where they can then find more detailed answers to their questions.

Development of the app was done in [Android Studio](http://developer.android.com/tools/studio/index.html). [Fabric](https://www.fabric.io) handles internal app distribution. [Parse](https://parse.com) currently handles push notifications (though this will be shutdown in January 2017). [React Native](https://facebook.github.io/react-native/) was used to develop the News Feed portion of the app.

A more complete list of the 3rd party libraries used to create the app can as always be found in the `dependencies` config in **/app/build.gradle**. 

See the Development wiki page for info on developer setup.

From here, if folder paths are mentioned, assume they start from **/app/src/main/java/org/dosomething/letsdothis** unless otherwise specified.

### Screens/UI

Activities and fragments are the high-level components that draw to the screen and that the user interacts through. All activities and fragments should be found in the **/ui** folder. The following diagram should give an idea of the general user flow through use of the DoSomething app and what classes in code is responsible for those.

<a href="https://www.lucidchart.com/invitations/accept/861eb260-a4cb-48f0-982d-67b8afe6934a" target="_blank"><img src="https://www.lucidchart.com/publicSegments/view/36ab67b1-da25-46fb-9343-daac885a7905/image.jpeg" width=600></a>

###### ui/adapters

Adapters bind data to views - typically RecyclerViews. The navigation drawer, campaign detail screen and profile screen use views that have adapters here.

###### ui/views

This folder contains custom views. Particularly in **/ui/views/typeface**, there are classes that extend regular UI components like EditText mainly to use custom fonts with these views.

### Network

Code that defines what network calls the app makes and the data around how they should be used is in the **/network** folder. We use Retrofit 1.9.0.

Java interfaces for the Northstar and Phoenix APIs are appropriately named NorthstarAPI.java and PhoenixAPI.java.

The classes in **/network/models** define the structure of data for various network requests and responses.

### Tasks

To avoid blocking the UI thread, Tasks are regularly used to run processes on a separate thread. Activities and fragments are responsible for registering for and unregistering from receiving events posted from tasks. Basically anywhere you see some combination of `Queue.execute(new CustomTask())` and `void onEventMainThread(CustomTask task)`, the executing and consuming of a task is happening.

Tasks in the DoSomething app are primarily used for making network requests and receiving their responses.

All tasks are in the **/tasks** folder.

### React Native

React Native was used to create the app's news feed. The view that the React Native application lives within is **/ui/fragments/NewsFragment.java**.

For more information on how to build and develop changes to React Native code, see the Development wiki page.

###### index.android.js

This file acts an entry point to the rest of the React Native code and simply registers the main news feed component.

It'd seem like it would make most sense to keep this file with the rest of its brethren in **/app/react**, but the tooling didn't like it for some reason.

###### /app/react

The remaining React Native JavaScript code lives here.

**newsfeed-view.js:** This is the main container view.  
**newsfeed-post.js:** This is the view for each individual post in the feed  
**network-error-view.js:** This is the view shown on the news feed if a network error is detected

###### /app/src/main/java/org/dosomething/letsdothis/react

Sometimes the React Native JavaScript code needs to interface with native code. This is done through custom modules that live in this folder.