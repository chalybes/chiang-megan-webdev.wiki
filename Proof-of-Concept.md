# A simple service for all affiliated labs in my network

Navigate to homepage : http://chiang-megan-webdev.herokuapp.com/project/index.html#!/

From there, users can do a list of things. 

# Colony Status

http://chiang-megan-webdev.herokuapp.com/project/index.html#!/listOfLines

The progress of each line is open for everyone to see, there is no need to login in order to view this list. However, any CRUD operations on this page is only visible to the admin. Since only the Mouse Master (me) handle the colonies, I am the only user that can edit details about the line. 

# User Request Queue

http://chiang-megan-webdev.herokuapp.com/project/index.html#!/listOfRequests

Regular users (authenticated and non-authenticated) can navigate to this page via the footer and view who is in line for certain mouse lines. The plus icon on the header of this page allows users to navigate to the actual request form. This icon is only visible to users that have logged in. 

# Request Form

http://chiang-megan-webdev.herokuapp.com/project/index.html#!/request

Now this form is only accessible to authenticated users, since only users I allow can submit requests to me. They can specify the mouse line, the gender, the number of mice they need, where they want the animals to be housed, and what time frame they need the animals by. The blue "Place Your Request" button submits this info to the database, and the request will show up on the Request Queue. However, users can also opt to send this as an event to their own Google Calendar. 

# Google Calendar

http://chiang-megan-webdev.herokuapp.com/project/index.html#!/request

The API my project is supposed to interface with is the Google Calendar API, where upon hitting the button will allow the user to make a call to Google that pulls up their account credentials to make an event into their Google Calendar. The event is essentially the details they have specified through the Request Form. If the user is already authenticated through Google's OAuth2 then the event automatically inserts into their calendar. This event can serve as a reminder that they will have their mice/request by a certain date. 

