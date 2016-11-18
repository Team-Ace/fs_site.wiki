# Test Cases:
## * Addition of an Item/Marker 
### boundaries:  
###  - Adding item to same location
###  - Adding item to location at 20 mile range.  
###  - Adding item to location barely beyond 20 mile range.  
###  - Adding item to location barely within 20 mile range.  
###  trivial cases:  
###  - Adding item to any location within 20 mile range (not near boundaries).  

## * Addition of Feedback
### boundaries:  
###  - Improper/malformed request
### trivial cases:  
###  - Send proper feedback on an item

## * Index Function
### boundaries:  
###  - Index function called with no POST data  
###  - Index function called with empty fields  
###  - Index function called with improper fields  
### trivial cases:  
###  - Index function called with appropriate item/marker data in POST request  
  
## * Create an Account  
### boundaries:  
###  - No name provided  
###  - No password chosen  
###  - Improper password length  
###  - Improper password characters
###  - Improper username length
###  - Improper username characters  
### trivial cases:
###  - Appropriate name and password provided.  

# Test Results

## Manual Testing  
### Add Markers  
For adding markers, everything seems to be functioning properly on the system level.
Clicking the map produces a marker as expected. Clicking away removes that marker and places a new one at the clicked location.

### Index Function
The index function appears to appropriately respond to GET and POST requests on clicking links/buttons.

### Feedback Submission
The feedback submission appears to be functional.

### Create Account
The account creation seems to work just fine.

## Unit Testing  
Unit test cases are listed above. One big challenge encountered during testing setup was figuring out how to add the Events table in the test database.  

### Add Markers  
Sends properly formatted and malformed requests. Also sends requests with and without data. The database Events table issue created a huge problem with this that was only partially resolved through docker, however it is inconsistent as a test at the moment.

### Index Function
Only tests GET requests right now. This test consistently worked as it's hard to fail just a simple GET request test.

### Feedback Submission
Tests the feedback endpoint. This failed initially, but only due to an improper test case.

### Create Account
Hard to test-- we have a way to use fake user data to add but not remove users for testing purposes. This leads to inconsistent state across test launches, so we need to add a drop tables command in the teardown function.
