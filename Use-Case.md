### Use Case 1

| Use Case Name        |      User Log In View    |  
|----------------------|:----------------------------------------------|
| Participating Actors | User | 
| Goal |    Log the User into the app   | 
| Trigger | User enter Username | 
| Pre-condition | User has the app | 
| Post-condition | User gets logged in a gets served the Universal page | 
| Basic Flow | User starts up application. <br/>Application displays login splash screen. User enters username to log in. | 
| Related Artifacts |  | 

### Use Case 2

| Use Case Name        |      User View Universal MOod List     |  
|----------------------|:----------------------------------------------|
| Participating Actors | Current and other users of the app | 
| Goal |    View Universal MOod feed, either through sorting or filtering   | 
| Trigger | User logs in, or chooses Universal Feeds view | 
| Pre-condition | User logs in, or chooses Universal Feeds View | 
| Post-condition | User views a list of Universal Feeds | 
| Basic Flow | User starts up application. <br/>Application displays login splash screen. <br/>User enters username to log in.<br/> Application moves from login splash screen to main universal feed view. | 
| Related Artifacts | Use Case 7: Filtering and Sorting <br/> Use Case 1: Log In | 

### Use Case 3

| Use Case Name        |      User View Personal MOod History List     |  
|----------------------|:----------------------------------------------|
| Participating Actors | User | 
| Goal |    View Personal MOod History List, either through sorting or filtering   | 
| Trigger | User select Personal Mood Event feed | 
| Pre-condition | User has account | 
| Post-condition | User views a list of personal MOod event, Personal view is served | 
| Basic Flow | User starts up application. <br/>Application displays login splash screen. <br/>User enters username to log in.<br/> Application moves from login splash screen to main universal feed view. <br/>User opens sidebar and selects ‘Personal’.<br/> Application filters Mood Event feed to display only Mood events made by user in the past.<br/> User clicks textView at top of feed and types in filtering keywords to only view tweets of certain attributes.<br/> User has a checkbox option to sort the Mood event list based on Date | 
| Related Artifacts | Use Case 7: Filtering and Sorting <br/> Use Case 1: Log In | 

### Use Case 4

| Use Case Name        |      User Add / Edit / Delete to MOod List    |  
|----------------------|:----------------------------------------------|
| Participating Actors | User | 
| Goal |    Add/ Edit / Delete to MOod List   | 
| Trigger | User select Add / Edit / Delete Option | 
| Pre-condition | User has account, either OFFLINE or ONLINE | 
| Post-condition | Add/Edit/Delete View is served, reuse View to serve the same functionality | 
| Basic Flow | User starts up application. <br/> Application displays login splash screen.<br/> User enters username to log in.<br/> Application moves from login splash screen to main universal feed view.<br/> User goes to Personal View. <br/>User has option to Add / Edit / Delete Mood event from a list.<br/> User enters the appropriate information and the view reflects the change immediately. | 
| Related Artifacts | Use Case 3 View Personal MOod history list | 

### Use Case 5

| Use Case Name        |      User Follows And User Accepts Request     |  
|----------------------|:----------------------------------------------|
| Participating Actors | User 1: Follower, User 2: Followed | 
| Goal |    Send Follow request and accept follow request   | 
| Trigger | User select Follow on a mood event detail page | 
| Pre-condition | User has found and clicked on a user’s mood event and is on the mood event detail page | 
| Post-condition | User 1 is now following user 2’s feed | 
| Basic Flow | User 1 is on the detail page of another user’s mood event detail page. <br/>User 1 clicks on the follow button beside the name of the user who made the mood event. <br/>Application processes this and update’s user 1’s setting page with the follow request sent pending status. <br/>Application notifies user 2 that they have received a follow request and updates their settings page with the accept follow request prompt. <br/>User 2 receives arrives on the settings page and clicks accept to accept the follow request. <br/>User 1 is now added to user 2’s followers list and user 2 is now added to user 1’s followed list. | 
| Related Artifacts | User Case 2: Follow this case to get to mood event detail pages |  

### Use Case 6

| Use Case Name        |      Follows Feed     |  
|----------------------|:----------------------------------------------|
| Participating Actors | Current User | 
| Goal |    Go from startup view to follows view and view mood events.   | 
| Trigger | User Selects Follows on the side bar. | 
| Pre-condition | User logs in and has followed users. | 
| Post-condition | User has viewed followed feed mood events in both textual and map view. | 
| Basic Flow | User opens side bar and selects follow button <br/>System filters universal view feed to only show mood events made by followed users. <br/>User opens sidebar and clicks on Near Me. <br/>Application opens the map view and displays all follow feed results marked by their emoticons within a 5km radius. <br/>User clicks on an interesting mood event. <br/>Application switches to the detail view displaying details on that mood event. <br/>Detail view displays all relevant information on mood event including username of user who posted it, follow button beside the username to allow for follow requests to be sent, emotion and emoticon related to mood event, trigger for mood event.
 | 
| Related Artifacts | User Case 1: To log in and get to the views <br/> User Case 7: Extends this view showing how this view can be filtered and searched. | 

### Use Case 7

| Use Case Name        |      Filtering of Views     |  
|----------------------|:----------------------------------------------|
| Participating Actors | Current User | 
| Goal |    Filter and search current view feed   | 
| Trigger | User clicks on search button at top of feed | 
| Pre-condition | User is on a view feed | 
| Post-condition | User views a list of filtered feeds from whichever view they are on | 
| Basic Flow | User Clicks on search icon at top right of feed view. <br/>Application displays search or filter screen. <br/>User types 'John' and hits search.<br/> Application filters the feed to only show MOod events that are related to 'John' by either the trigger, location, username. <br/>User clicks on search icon again. <br/>Application displays search or filter screen. <br/>User clicks on filter and selects the location filter and selects filter by 5km and also selects the 'Angry' MOod. <br/>Application further filters the feed to only include MOod events within 5km of the user and that are posted under the 'Angry' MOod. | 
| Related Artifacts | Use Case 2, 3, 6: Filters and searches these feeds. | 







