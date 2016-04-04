###US 09.01.01 - Optionally Add Photo To Thing

**_Name_:** 
        AddPhotoToThingOptional

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**			
	Add a photo to a thing owned by user.

**_Precondition_:**
	User must be logged in.
	The add or edit button on the items page must be clicked
		to open the add or edit thing view.
	Item's information must be filled in in the item
		profile view.

**_Trigger_:**
	Click the 'Photo' button on the item profile view and add
	a photo from the phone's storage.

**_Postcondition_:**
	The item has been added or edited with a photograph.

**_Exceptions_:**
	Photo can be left empty as well.

---
###US 09.02.01 - Delete Photo From Thing

**_Name_:** 
        DeletePhotoFromThing

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**			
	Remove a photo from a thing owned by user.

**_Precondition_:**
	User must be logged in.
	The add or edit button on the items page must be clicked
		to open the add or edit thing view.
	A photo must already be added for the thing.

**_Trigger_:**
	Click the 'Photo' button on the item profile view and click
        the 'Delete' button.

**_Postcondition_:**
	The photo has been remove for the item.

**_Exceptions_:**
	
---
###US 09.03.01 - View Photo For Thing

**_Name_:** 
        ViewPhotoForThing

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**			
	View photo for a thing.

**_Precondition_:**
	User must be logged in.
	The items page or the search results must be open.

**_Trigger_:**
        Click on the item to go to the item profile and view the photo.

**_Postcondition_:**
	The photo is visible.

**_Exceptions_:**
        If a photo was not set for the item, it will not be visible.

---
###US 09.04.01 - Keep Photo Size Under 65536 bytes

**_Name_:** 
        ControlPhotoSize

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**			
	Ensure uploaded photos are under 65536 bytes.

**_Precondition_:**
	User must be logged in.
	The add or edit button on the items page must be clicked
		to open the add or edit thing view.

**_Trigger_:**
	Click the 'Photo' button on the item profile view and save a
        photo for the item.

**_Postcondition_:**
	If the photo is bigger than 65536 bytes, an error message will
        be displayed.
        Otherwise, the photo will be accepted.

**_Exceptions_:**
	Size restriction does not apply if no photo is uploaded.

---
###Tests
Tests for photographs can be found here: [TestUseCasePhotographs] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCasePhotographs.java)