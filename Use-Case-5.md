| Use Case Name        |      User Follows And User Accepts Request     |  
|----------------------|:----------------------------------------------|
| Participating Actors | User 1: Follower, User 2: Followed | 
| Goal |    Send Follow request and accept follow request   | 
| Trigger | User select Follow on a mood event detail page | 
| Pre-condition | User has found and clicked on a user’s mood event and is on the mood event detail page | 
| Post-condition | User 1 is now following user 2’s feed | 
| Basic Flow | User 1 is on the detail page of another user’s mood event detail page. <br/>User 1 clicks on the follow button beside the name of the user who made the mood event. <br/>Application processes this and update’s user 1’s setting page with the follow request sent pending status. <br/>Application notifies user 2 that they have received a follow request and updates their settings page with the accept follow request prompt. <br/>User 2 receives arrives on the settings page and clicks accept to accept the follow request. <br/>User 1 is now added to user 2’s followers list and user 2 is now added to user 1’s followed list. | 
| Related Artifacts | User Case 2: Follow this case to get to mood event detail pages |  
