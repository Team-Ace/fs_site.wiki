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