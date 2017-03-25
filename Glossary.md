
**User**

A user is the agent using the I/O of the app. Each user has a unique user ID determined by their name, which is also unique. A user has access to the Universal MoodFeed, and the ability to add/edit/delete or follow mood events. 

**Mood**

A mood is an object representation of one of the following emotions
* anger
* confusion
* disgust
* fear
* happiness
* sadness
* shame
* surprise

A user HAS to choose one of the following moods upon choosing to create a mood event.  


**Mood event**

A mood event is a representation of a chosen mood,plus the current date and time, and an optinal specification of Social situation, Location of the user, associated text status, or photo. Once a mood event is finalized, it is passed on to the universal mood feed. A user can choose to follow an individual mood event. 

**Social situation**

A choice of alone, with one other person, with 2 or more people, with a crowd. It is automatically set to alone if not specified.

**Universal MoodFeed**

A listview representation of all mood events. This is the first screen the user sees when they login. This list shows mood events created by ALL users and can be filtered by  

**Personal MoodFeed**

A listview representation of all mood events posted by the user currently logged into the app. 

**Followed MoodFeed**

A listview representation of all mood events that the user chose to follow

**Near me MoodFeed**

A listview representation of all moods within a 5km radius of the user's location. The user first has to choose a location before the listview loads. 

**Competitive products**

 Being a social media app, MOod9 is similar in functionality to products like Facebook and Twitter. The key difference being an emphasis on moods(emotions) rather than text-based statuses.
https://www.facebook.com/
https://twitter.com/?lang=en

**Libraries Used**

[Jest-Droid](https://github.com/searchbox-io/Jest/tree/master/jest-droid)

[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart)
