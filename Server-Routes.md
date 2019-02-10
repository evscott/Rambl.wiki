# Node.js Server Routes

The Angular front-end is able to make the below requests to the Node.js server (which has built-in queries to the database to retrieve the requested data). Note that requests require a payload including the following:

* In the request header, there must be a key for 'x-access-token' or 'authorization' which is verified to ensure that the user is logged in appropriately/
* In the body, there must be entries for `username` and `password`.

## `GET` requests

* `/user`  
Get the information pertaining to a single user
* `/trips`  
Get all trips pertaining to a user as an array
* `/trips/:tname/transportation`  
Get all transportation pertaining to a user's trip as an array
* `/trips/:tname/accommodations`  
Get all accommodations pertaining to a user's trip as an array
* `/trips/:tname/plans`  
Get all plans pertaining to a user's trip as an array

## `POST` requests

* `/trips`  
Add a new trip
* `/trips/:tname/transportation`  
Add a new transportation item to a user's trip
* `/trips/:tname/accommodations`  
Add a new accommodation item to a user's trip
* `/trips/:tname/plans`  
Add a new plan to a user's trip

Note: this does not consider the requests for creating a user, etc.

## `PUT` requests

* `/trips/:tname`  
Updates a user's trip information
* `/trips/:tname/transportation/:transid`  
Updates a transportation item for a user's trip
* `/trips/:tname/accommodations/:accid`  
Updates an accommodation item for a user's trip
* `/trips/:tname/plans/:planid`  
Updates a plan for a user's trip

## `DELETE` requests

* `/trips/:tname`  
Deletes a user's trip
* `/trips/:tname/transportation/:transid`  
Deletes a transportation item for a user's trip
* `/trips/:tname/accommodations/:accid`  
Deletes an accommodation item for a user's trip
* `/trips/:tname/plans/:planid`  
Deletes a plan for a user's trip

Note: this does not consider requests for deleting a user, etc.