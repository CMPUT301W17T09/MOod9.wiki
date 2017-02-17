| Use Case Name        |      Follows Feed     |  
|----------------------|:----------------------------------------------|
| Participating Actors | Current User | 
| Goal |    Go from startup view to follows view and view mood events.   | 
| Trigger | User Selects Follows on the side bar. | 
| Pre-condition | User logs in and has followed users. | 
| Post-condition | User has viewed followed feed mood events in both textual and map view. | 
| Basic Flow | User opens side bar and selects follow button <br/>System filters universal view feed to only show mood events made by followed users. <br/>User opens sidebar and clicks on Near Me. <br/>Application opens the map view and displays all follow feed results marked by their emoticons within a 5km radius. <br/>User clicks on an interesting mood event. <br/>Application switches to the detail view displaying details on that mood event. <br/>Detail view displays all relevant information on mood event including username of user who posted it, follow button beside the username to allow for follow requests to be sent, emotion and emoticon related to mood event, trigger for mood event.
 | 
| Related Artifacts | User Case 1: To log in and get to the views <br/> User Case 7: Extends this view showing how this view can be filtered and searched.
 | 