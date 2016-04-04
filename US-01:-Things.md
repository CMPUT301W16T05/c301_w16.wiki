###US 01.01.01 - Add Thing With Description

**_Name_:** 
	AddAThing

**_Actors_:**
	Logged-in user (primary) 

**_Goal_:**			
	Add a new thing to the user's list of things.

**_Precondition_:**
	User must be logged in.
	The add button on the items page must be clicked
		to open the add thing view.
	Item's information must be filled in in the item
		profile view.

**_Trigger_:**
	Click the 'Save' button on the item profile view.

**_Postcondition_:**
	The item has been added for the user as an available item.
	The item profile view is opened with editing disabled. 

**_Exceptions_:**
	Information not filled in on the item profile view.
	Invalid information filled for item.

---
###US 01.01.02 - View List of My Things, with Associated Info

**_Name_:** 
	SeeAllMyThings

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**
	See all of user's things. 
	Includes all things lent out, rented, and owned
		but not lent out.

**_Precondition_:**
	User must be logged in.
	User must be on home page.

**_Trigger_:**
	Click the 'Items' button on the home page.

**_Postcondition_:**
	The Items view is opened with the default view.

**_Exceptions_:**

---
###US 01.01.03 - View One of My Things, with Its Info

**_Name_:** 
	ViewMyThing

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**
	See details of a specific thing that user has.

**_Precondition_:**
	User must be logged in.
	User must be on items page.
	User must own item.

**_Trigger_:**
	Click on an item in any of the tabs on the items page.
	The item status and owner determines what page opens.

**_Postcondition_:**
	Item profile is opened with 'Edit' button and a
		'View Bids' button.

**_Exceptions_:**

---
###US 01.01.04 - Edit One of My Things

**_Name_:** 
	EditMyThing

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**
	Edit details of a specific thing that user has.

**_Precondition_:**
	User must be logged in.
	User must own item.
	Item must be in user's possession, i.e. it's status 
		must be available.
	User must click 'Edit' button on an item's profile page.

**_Trigger_:**
	Click on the 'Save' button in an item's profile.

**_Postcondition_:**
	The item is saved with its new information.

**_Exceptions_:**

---
###US 01.01.05 - Delete One of My Things

**_Name_:**
	DeleteMyThing

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**
	Delete a specific thing that user has.

**_Precondition_:**
	User must be logged in.
	User must own item.
	Item must be in user's possession, i.e. it's status 
		must be available.
	User must click 'Edit' button on an item's profile page.

**_Trigger_:**
	Click on the 'Delete' button in an item's profile.

**_Postcondition_:**
	The item is deleted from the system.

**_Exceptions_:**

---
###Tests
Tests for things can be found here: [Chicken Tests](https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/ChickenTest.java) and [TestUseCaseThings] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseThings.java)