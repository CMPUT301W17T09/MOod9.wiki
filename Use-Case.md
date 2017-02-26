## Use Case 1

| Use Case Name        |      OFFLINE / ONLINE usage                                               |  
|----------------------|:--------------------------------------------------------------------------|
| Participating Actors | User                                                                      | 
| Goal                 | User can perform any operations both online or offline                    | 
| Trigger              | User use the app with or without Internet connection                      | 
| Pre-condition        | User has app                                                              | 
| Post-condition       | If OFFLINE, the information are saved to local JSON files, <br/>
                            then synchronized to database (ElasticSearch) when online. <br/>
                         If ONLINE, perform the operations as normal <br/>                         | 
| Basic Flow           | User logs in, either OFFLINE or ONLINE. <br/>
                         User can perform any operations on the app. <br/>
                         EXCEPT user cannot register OFFLINE                                       |   
| Related Artifacts    |                                                                           | 


## Use Case 2

| Use Case Name        |      User Register Profile                                                |  
|----------------------|:--------------------------------------------------------------------------|
| Participating Actors | User                                                                      | 
| Goal                 | Register the user's profile  ONLINE                                       | 
| Trigger              | User enter Username                                                       | 
| Pre-condition        | User has the app, unique username                                         | 
| Post-condition       | User's username gets registered into the app                              | 
| Basic Flow           | User starts up application. <br/>
                         Application displays splash screen. <br/>
                         User selects Register. </br>
                         User types unique username. </br>
                         User's username is registered and user can log in                         | 
| Related Artifacts    | Use Case 1: OFFLINE/ONLINE to store username locally in JSON format       | 


## Use Case 3

| Use Case Name        |      User Log In View                                                     |  
|----------------------|:--------------------------------------------------------------------------|
| Participating Actors | User                                                                      | 
| Goal                 | Log the User into the app                                                 | 
| Trigger              | User enter Username                                                       | 
| Pre-condition        | User has the app                                                          | 
| Post-condition       | User gets logged in a gets served the Universal page                      | 
| Basic Flow           | User starts up application. <br/>
                         Application displays login splash screen. User enters username to log in. | 
| Related Artifacts    | Use Case 2: Must already registered unique username to log in             | 


## Use Case 4

| Use Case Name        |      MOod event attributes                                                 |  
|----------------------|:---------------------------------------------------------------------------|
| Participating Actors | User and Admin                                                             | 
| Goal                 |    User to enter appropriate information into a MOod event attributes      | 
| Trigger              | User logs in to Personal view, chooses Add / Edit Option                   | 
| Pre-condition        | User sees Add/Edit view                                                    | 
| Post-condition       | User views a list of Universal Feeds                                       | 
| Basic Flow           | In Add/Edit view, the attributes to enter are: <br/>
                            + Date and time (Required) <br/>
                            + Emotional states (Required): Enum(anger, confusion, disgust, fear, <br/>
                                happiness, sadness, shame, and surprise). Each emotional <br/>
                                states has their own emoticons and colors <br/>
                            + Trigger (Optional, String, 20 characters) <br/>
                            + Social Situation (Optional): Enum(alone, with one other person, <br/>
                                                                with two or more, with a crowd) <br/>
                            + Image (Optional): can upload an image. <br/>
                                For Admin, image size is restricted to 65536 bytes <br/>
                            + Location (Optional)                                                   |        
| Related Artifacts    |                                                                            | 

## Use Case 5

| Use Case Name        |      Detail View of a MOod Event                                           |  
|----------------------|:---------------------------------------------------------------------------|
| Participating Actors | Current and other users of the app                                         | 
| Goal                 | View every attribute of a chosen MOod event                                | 
| Trigger              | User chooses a particular MOod event                                       | 
| Pre-condition        | User views a list of MOod event                                            | 
| Post-condition       | User sees the Detail View of the chosen MOod event                         | 
| Basic Flow           | User sees list of MOod events, and pick an arbitrary one to view detail.   | 
| Related Artifacts    | Use Case 1: OFFLINE/ONLINE usage    <br/>
                         Use Case 4: Show the attributes of a MOod event                            | 
 

## Use Case 6

| Use Case Name        |      User Add / Edit to Personal MOod List                                           |  
|----------------------|:-------------------------------------------------------------------------------------|
| Participating Actors | User                                                                                 | 
| Goal                 | Add/ Edit to MOod List                                                               | 
| Trigger              | User select Add / Edit Option                                                        | 
| Pre-condition        | User logs in and select Personal Feeds View                                          |                           | 
| Post-condition       | MOod event is added, or deleted, reuse View since they serve the same functionality  | 
| Basic Flow           | User goes to Personal View. <br/>
                         User has option to Add / Edit  Mood event from a list.<br/> 
                         User enters the appropriate information and the view reflects the change immediately.| 
| Related Artifacts    | Use Case 1 OFFLINE / ONLINE usage  <br/>
                         Use Case 4 Have to enter defined MOod event attributes <br/>
                         Use Case 8 View Personal MOod history list <br/>                                     | 


## Use Case 7

| Use Case Name        |      User Delete to Personal MOod List                                               |  
|----------------------|:-------------------------------------------------------------------------------------|
| Participating Actors | User                                                                                 | 
| Goal                 | Delete to Personal MOod List                                                         | 
| Trigger              | User select Delete Option in Personal Feeds View                                     | 
| Pre-condition        | User logs in, and selects Personal Fee s View                                        | 
| Post-condition       | MOod event is removed from Personal Feeds view                                       | 
| Basic Flow           | User goes to Personal View. <br/>
                         User has option to Delete Mood event from a list.<br/> 
                         Chosen MOod event is removed from list                                               | 
| Related Artifacts    | Use Case 1 OFFLINE / ONLINE usage <br/>
                         Use Case 8 View Personal MOod history list                                           | 
                         

## Use Case 8

| Use Case Name        |      User View Personal MOod History List                                  |    
|----------------------|:---------------------------------------------------------------------------|
| Participating Actors | User                                                                       | 
| Goal                 | View Personal MOod History List, either through sorting or filtering       | 
| Trigger              | User select Personal Mood Event feed                                       | 
| Pre-condition        | User has account and logs in                                               | 
| Post-condition       | User views a list of personal MOod event, Personal view is served          | 
| Basic Flow           | User opens sidebar and selects ‘Personal’.<br/> 
                         Application filters Mood Event feed to display only Mood <br/>
                            events made by user in the past.<br/> 
                         User has option to tap on a MOod event to view its details. <br/>
                         User has option to filter the events.<br/> 
                         User has the option to open a Map View of the location of past MOod events | 
| Related Artifacts    | 
                         Use Case 3: Log In <br/>
                         Use Case 5: Detail View of a MOod event <br/>
                         Use Case 6: Add/Edit View <br/> 
                         Use Case 7: Delete View <br/>
                         Use Case 12: Sorting and Filtering <br/>
                         Use Case 13: Map View of a list of MOod events                             | 


## Use Case 9

| Use Case Name        |      User View Universal MOod List                                         |  
|----------------------|:---------------------------------------------------------------------------|
| Participating Actors | Current and other users of the app                                         | 
| Goal                 | View Universal MOod feed, either through sorting or filtering              | 
| Trigger              | User logs in                                                               | 
| Pre-condition        | User has account                                                           | 
| Post-condition       | User views a list of Universal Feeds                                       | 
| Basic Flow           | User enters username to log in.<br/> 
                         Application moves from login screen to main universal feed view. <br/>
                         User has option to tap on a MOod event to view its details. <br/>
                         User has option to filter the events. <br/>
                         User has option to open Map View to view locations of universal MOod  <br/>
                            events automatically filtered to the nearest 5km.                       | 
| Related Artifacts    | Use Case 3: Log In <br/>
                         Use Case 4: Detail View of a MOod event <br/>
                         Use Case 12: Filtering and Sorting <br/> 
                         Use Case 13: Map View of a list of MOod events                             | 


## Use Case 10

| Use Case Name        |      User Follows And User Accepts Request                                                       |  
|----------------------|:-------------------------------------------------------------------------------------------------|
| Participating Actors | User 1: Follower, User 2: Followed                                                               | 
| Goal                 |    Send Follow request and accept follow request                                                 | 
| Trigger              | User select Follow on a mood event detail page                                                   | 
| Pre-condition        | User has found and clicked on a user’s mood event and is on the mood event detail page           | 
| Post-condition       | User 1 is now following user 2’s feed                                                            | 
| Basic Flow           | User 1 is on the detail page of another user’s mood event detail page. <br/>
                         User 1 clicks on the follow button beside the name of the user who made the mood event. <br/>
                         Application processes this and update’s user 1’s setting page with the follow request 
                            sent pending status. <br/>
                         Application notifies user 2 that they have received a follow request and updates <br/>
                            their settings page with the accept follow request prompt. <br/>
                         User 2 receives arrives on the settings page and clicks accept <br/>
                            to accept the follow request. <br/>
                         User 1 is now added to user 2’s followers list and user 2 is now added to user 1’s followed list.| 
| Related Artifacts    | User Case 9: Universal View to view other user MOod events and choose which one to follow <br/>  |                                                      |  

## Use Case 11

| Use Case Name        |      Follows Feed View                                                                    |  
|----------------------|:------------------------------------------------------------------------------------------|
| Participating Actors | Current User                                                                              |   
| Goal                 | Go from startup view to follows view and view mood events.                                | 
| Trigger              | User Selects Follows on the side bar.                                                     | 
| Pre-condition        | User logs in and has followed users.                                                      | 
| Post-condition       | User has viewed followed feed mood events in both textual and map view.                   | 
| Basic Flow           | User opens side bar and selects follow button <br/>
                         System filters universal view feed to only show mood events made by followed users. <br/>
                         Application opens the map view and displays all follow feed results locations on a map <br/>
                         User clicks on an interesting mood event. <br/>
                         Application switches to the detail view displaying details on that mood event. <br/>      |
| Related Artifacts    | Use Case 3: Log In <br/>
                         Use Case 4: Detail View of a MOod event <br/>
                         Use Case 10: Follow feeds of followed users <br/>
                         Use Case 12: Filtering and Sorting <br/> 
                         Use Case 13: Map View of a list of MOod events                                            | 


## Use Case 12

| Use Case Name        |     Sorting and Filtering of Views                                                        |  
|----------------------|:------------------------------------------------------------------------------------------|
| Participating Actors | Current User                                                                              | 
| Goal                 | Filter and sort current view feed based on these criterias: <br/>
                            + Sorted by DateTime reverse chronological order (most recent first) <br/> 
                            + Filtered by most recent week <br/>
                            + Filtered by emotional state <br/>
                            + Filtered by keywords in trigger attribute of an event                                | 
| Trigger              | User clicks on search button at top of feed                                               | 
| Pre-condition        | User is on a view feed                                                                    | 
| Post-condition       | User views a list of filtered/sorted feeds from whichever view they are on                | 
| Basic Flow           | User Clicks on search icon at top right of feed view. <br/>
                         Application displays sort / filter screen. <br/>
                         User types 'keyword' and hits filter.<br/> 
                         Application filters the feed to only show MOod events that are  <br/>
                            related to 'keyword' by either the trigger, emotional state, or recent week. <br/>
                         User clicks on search icon again. <br/>
                         Application displays sorted or filter screen. <br/>                                       |
| Related Artifacts    | Use Case 4: Sort basd on DateTime attribute, filter by trigger, emotional state <br/>
                            and most recent week DateTime attribute                                                | 

## Use Case 13

| Use Case Name        |     Map View of a List of MOod events                                                     |  
|----------------------|:------------------------------------------------------------------------------------------|
| Participating Actors | Current User                                                                              | 
| Goal                 | Show a map view of a list of MOod events                                                  | 
| Trigger              | User clicks on map view of a particular MOod event list                                   | 
| Pre-condition        | User is on a view feed                                                                    | 
| Post-condition       | User views a Map View of the selected list                                                | 
| Basic Flow           | User Clicks on Map View of the current MOod event list  <br/>
                         User sees a Map View, maybe sorted depends on the View
| Related Artifacts    | Use Case 4: Event Location attribute                                                      | 
