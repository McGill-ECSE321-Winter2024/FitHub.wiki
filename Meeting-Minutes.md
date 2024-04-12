# Deliverable 1

## Meeting minutes 1

Date: Wednesday Jan 24th

Time: 5:30pm - 7:30pm

Key design decisions: 
* Model the three different types of account as subclasses of the user class.
* Selection of 15 requirements.
* Selection of 6 key use cases.

## Meeting minutes 2

Date : Wednesday Jan 31st

Key design decisions:
* Assigned roles to each member 
* Added Billing Account class composed with the Customer class after the professor said that each user can have a reusable billing information
* Added an image to the User abstract class in order to allow each user of the website to have an image associated to their account
* Added a Schedule class which will hold the modifiable-by-owner opening hours 
* Removed the 'location' string from Session class because we realized 'location' can be modelled with a floor and room number
* Added a Location class associated to the Session class which holds the sessions floor and room number.
* Added a Sport Center class which holds the attributes that the owner is allowed to modify
* Added an association class between Customer and Session called Registration in order to control the amount of registrations per class per customer

## Meeting minutes 3

Date : Wednesday Feb 7th

Key design decisions:
* Created an association class between the customer and the session class. 
* Added ID attribute to every class for the usage of database. 
* Changed some of the bidirectional relationships to be unidirectional or created association classes, also for database purposes. 
* Added an enum to indicate the difficulty of the classes.
* Added an enum to indicate the status of approval of the new propose courses.
* Billing account is composed with Customer since the Billing Account existence is tied to the Customer's existence as an attribute. 

# Deliverable 2

## Meeting minutes 1

Date : Friday March 1st

Key design decisions:
* Decide business logic to implement.
* Specify the use cases that need to be implemented within each service class. 
* Determine how actions concerning two objects (user registering to session) should be handle by which classes. 

## Meeting minutes 2

Date : Friday March 15th

Key design decisions:
* Decide on a convention to follow when implementing REST controller.
* Decide on a test coverage goal to reach when testing services classes and REST controllers.
* Determine which methods should be focused on in testing. 

## Meeting minutes 3

Date : Friday March 22nd

Key design decisions:
* Finalize the HTTP status we want to send based on the failure of the request. 
* Decide how the test plan documentation should be constructed. 
* Decide how documentation for the API endpoints should be formatted. 

# Deliverable 3

## Meeting minutes 1

Date: Wednesday, March 27th

Key design decisions:
* Brainstorm design ideas for the webpage.
* Decide on website design and theme.
* Decide on frontend roles for the deliverable.
* Decide how to manage offered courses and display them on the webpage.
* Change the UML to use String instead of BigInt for card number in BillingAccount.
* Add verification check that a BillingAccount is associated with a User Account.
* Add picture field in Course.
* Add Rating class.
* Add Recursion class for repeating sessions.

## Meeting minutes 2 

Date: Wednesday, April 3rd

Key design decisions:
* Change UI design from blue theme to black with solid colors
* Design popup convention for every one to use
* Implement UML changes to add pronouns, categories, URLs, etc. 

## Meeting minutes 3

Date: Wednesday, April 10th

Key design decisions:
* Presentation documentation created
* Demo design decisions about what features to display



