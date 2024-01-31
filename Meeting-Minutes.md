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