# Part 4 Release (Detailed From User Class Page)
###**0. Create the Mood Event Class**

###**1. Add mood event (Offline / Online)**
  * Implement the Main Activity with Add New Mood Event Button listener.
  * Create Emotion Class
      + Would enclose data received from Emotion Resource file

###**2. Edit mood event (Offline / Online)**
  * Implement detail view expandable from Mood Event list
      + Details: Emotional State, Trigger (optional), 
         Social Situation (optional), Location (optional), Reason (optional)
      + Emoticon and Color Representation of emotion displayed.

###**3. Delete mood event (Offline / Online)**

###**4. View mood history list, sort or filtered (Offline / Online)**
  * Offline data implementation storing one page of universal mood history.
  * Newly added mood events would be stored at the top of a stack so that when 
      it is concatenated to the online database it doesn't override any data.

###**5. View map of mood list (Online)**
  * View Implemented with search view and filterable implementation