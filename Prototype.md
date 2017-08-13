# Choose Your Overlord - Prototype

## User to User Interactions: 
There are two types of users for this simple app: the MouseMaster (admin) and requester (regular user). Users can interact with the app through creating/editing requests on the request page. You can register as a regular user and navigate to the request page to make your request, and you can see other users' requests on the page. These orders go from the oldest requests up at the top to the most recent requests down at the bottom of the page. Once your order is fulfilled the Mouse Master will remove your request from the page. 
Users do not need to be logged in to view the requests, however they do need to be logged in to access the request page. Users cannot edit their request(s) once placed, however they can leave comments for the admin to view and the admin can change the order accordingly. The comments can be left in the profile page of the user. 

##  User to Domain Interactions: 
The MouseMaster can perform CRUD operations on almost _everything_ in the app, from the contents of the list pages to the user objects that exist in the database along with their requests. The only thing the admin cannot touch is the user comments, however the admin can view them. The CRUD operations on user accounts and viewing their comments are all done through the Admin Command Center on the homepage. 

Users, however, can only create requests or comments. Every signed in user can opt to use Google Calendar to make an event in their calendar to serve as a reminder for when their order(s) will be fulfilled. 