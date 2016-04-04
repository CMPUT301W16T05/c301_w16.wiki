###US 10.01.01 - Owner Can Specify a Location To Give Thing To Borrower

**_Name_:** 
        SpecifyLocationForBorrower

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**			
	Add a location to a thing owned by user when a bid is accepted.

**_Precondition_:**
	User must be logged in.
	The accept bid button on the bids view must be clicked.

**_Trigger_:**
	Click on the map that opens when accept bid is clicked to 
        choose a location.

**_Postcondition_:**
	A location has been set for the bid to give it to the borrower.

**_Exceptions_:**

---
###US 10.02.01 - Borrower Can View Location of Where To Receive A Thing

**_Name_:** 
        ViewLocationForBorrower

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**			
	View location associated with an accepted bid on a thing.

**_Precondition_:**
	User must be logged in.
        The item profile for a winning item must be open.

**_Trigger_:**
	Click the 'View Location' button on the item profile to
        get the location.

**_Postcondition_:**
	The user has seen the location for a given item that the
        owner has selected.

**_Exceptions_:**

---
###Tests
Tests for things can be found here: [TestUseCaseLocation] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseLocation.java)