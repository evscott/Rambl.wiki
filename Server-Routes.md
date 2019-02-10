# Node.js Server Routes

The Angular front-end is able to make the below requests to the Node.js server (which has built-in queries to the database to retrieve the requested data). Note that requests require a payload including the following:

* In the request header, there must be a key for 'x-access-token' or 'authorization' which is verified to ensure that the user is logged in appropriately/
* Additionally, the requests need some way to verify that the user can only access his/her/their own user info (there should be some mapping from tokens to users so we can prevent bad requests).

## `GET` requests

* `/user/:uname`  
Get the information pertaining to a single user
* `/user/:uname/trips`  
Get all trips pertaining to a user as an array
* `/user/:uname/trips/:tname/transportation`  
Get all transportation pertaining to a user's trip as an array
* `/user/:uname/trips/:tname/accommodations`  
Get all accommodations pertaining to a user's trip as an array
* `/user/:uname/trips/:tname/plans`  
Get all plans pertaining to a user's trip as an array

### Requests for Syncing Purposes

* `/user/:uname/sync`  
Get the time of the most recent change for a user (allows one to see if out of date)
* `/user/:uname/sync/:time/trips`  
Get all trips pertaining to a user since last sync
* `/user/:uname/sync/:time/trips/:tname/transportation`  
Get all transportation pertaining to a user's trip since last sync
* `/user/:uname/sync/:time/trips/:tname/accommodations`  
Get all accommodations pertaining to a user's trip since last sync
* `/user/:uname/sync/:time/trips/:tname/plans`  
Get all plans pertaining to a user's trip since last sync

Note: there are currently no sync methods designed for deleting elements that have been removed from the database.

## `POST` requests

* `/user/:uname/trips`  
Add a new trip
* `/user/:uname/trips/:tname/transportation`  
Add a new transportation item to a user's trip
* `/user/:uname/trips/:tname/accommodations`  
Add a new accommodation item to a user's trip
* `/user/:uname/trips/:tname/plans`  
Add a new plan to a user's trip

Note: this does not consider the requests for creating a user, etc.

## `PUT` requests

* `/user/:uname/trips/:tname`  
Updates a user's trip information
* `/user/:uname/trips/:tname/transportation/:transid`  
Updates a transportation item for a user's trip
* `/user/:uname/trips/:tname/accommodations/:accid`  
Updates an accommodation item for a user's trip
* `/user/:uname/trips/:tname/plans/:planid`  
Updates a plan for a user's trip

## `DELETE` requests

* `/user/:uname/trips/:tname`  
Deletes a user's trip
* `/user/:uname/trips/:tname/transportation/:transid`  
Deletes a transportation item for a user's trip
* `/user/:uname/trips/:tname/accommodations/:accid`  
Deletes an accommodation item for a user's trip
* `/user/:uname/trips/:tname/plans/:planid`  
Deletes a plan for a user's trip

Note: this does not consider requests for deleting a user, etc.