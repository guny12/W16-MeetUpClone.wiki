# Groups

Create

* As a logged in user, when I intend to create a new Group:
* I will access a form to create a group with a name, description, if it is public/private.
	
Read

* As a logged in User and when I click on a Group:
* I would like to see that Group's name, description, number of members, associated upcoming and previous Event titles. 
* If the group is private- I will only be able to see usernames, event details, and comments if I am a part of that group.

Update

* As a logged in User, that is part of a group, I can add a comment on that group's page.
* As a logged in group Admin User, when I want to update a Group: 
* I would like the ability to change Group description, remove members, comments, events.


Delete
* As a logged in group Admin User, when I want to delete a Group:
* I would like to click a button in order to delete the Group (and all its associated Events and comments). 
* I would then like to see my splash page.

# Events

Create

* As a logged in user, when I am in a Group I am a part of and want to create a Event:
* I would like to have a form where I can create an Event with a name, description, location (optional), event date, event type, number of available spots, other hosts (optional). I will be the host by default.  


Read

* As a logged in user while inside a Group:
* I would like to be able to see all Events inside the Group
* Looking at all the tasks, I would like to see the name, description, location (optional), event date, event type, number of available spots, other hosts (optional).

Update
* As a logged in user, inside a group I am a part of, when I want to update a Event:
* I can join the Event, and RSVP to it. This will decrement the number of available spots for that Event, and add me to the attendees.
* As a logged in User that is part of the group, I can add a comment the event's page. 

Delete

* As a Event's Host User or Group Admin, when I want to delete a Event:
* I would like to delete the Event and all associated comments after a confirmation

# Comments

Create

* As a logged in user, when I want to create comment inside a Event or Group I am a part of:
* I should see a text box and submit button
* I should see my comment with the proper text, along with a “created” date when I click the submit button

Read

* As a logged in user, when I want to read notes inside a Event or Group:
* I would like to see any associated comments of the Event/Group, the dates when the notes were created and who created them

Update

* When I want to edit my comment inside a Event or Group I am a part of: 
* I just want to be able to edit the Comment and click an update button

Delete

* Admins can delete any comments in a group they are a part of. 
* As a logged in User when I want to delete a comment I created inside a Event or Group I am a part of:
* I would like the option to delete a comment after a confirmation

# Search
* As a logged in user, when I want to search:
* I should see a text input where I can type in terms I would like to search for in Groups or Events
* I should also see an optional advanced search where I can search via a drop down menu for more specificity (group name, event name, location, description)
* I would like to be able to interact with search results that navigate to the relevant result location
