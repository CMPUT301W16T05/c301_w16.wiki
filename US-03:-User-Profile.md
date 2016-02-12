_User profile will contain the following fields:_
* _username_
* _first name_
* _last name_
* _email address_
* _phone number_
* _previous experience with chickens_

---
###US 03.01.01 - Create Profile with Username and Contact Info

**_Name_**: CreateMyProfile

**_Actors_**: User (primary)

**_Goal_**: Store contact information and username (unique) for user
	
**_Precondition_**: User is logged in and does not have a profile saved

**_Trigger_**: User opens app from launcher

**_Postcondition_**: User profile created

**_Basic Flow_**:

1. User opens app the app from the launchpad, having not created a profile in the past
2. System displays profile creation page
3. User fills out their profile details in the fields and presses "Save"
4. System saves information and returns User to Home screen

**_Exceptions_**: 

* 3) If User fails to fill in all required fields or gives an invalid input
 * 3.1) System displays an error
 * 3.2) System returns to step 2
* 4) If username is found to be already in use
 * 4.1) System displays an error
 * 4.2) System returns to step 2

---
###US 03.02.01 - Edit Profile Details

**_Name_**: EditMyProfile
	
**_Actors_**: User (primary)
	
**_Goal_**: User changes their contact information
	
**_Precondition_**: User is logged in, has already created profile, and desires to change their profile.  User has selected "Profile" on the Home screen.

**_Trigger_**: User selects "Edit" on their profile page
	
**_Postcondition_**: On success, new User profile details saved

**_Basic Flow_**:

1. User selects "Profile" on Home screen
2. System displays profile edit page with User's saved details
3. User edits their profile details and presses "Save"
4. System saves information and returns User to Profile screen
	
**_Exceptions_**: 

* 3) If User leaves a field blank or gives an invalid input
 * 3.1) System displays an error
 * 3.2) System returns to step 2
* 4) If username is found to be already in use
 * 4.1) System displays an error
 * 4.2) System returns to step 2

---
###US 03.03.01 - Get Contact Info for User of Chicken

**_Name_**: GetUserForThing

**_Actors_**: User (primary)

**_Goal_**: User retrieves and shows contact information corresponding to a selected Thing

**_Precondition_**: User is logged in.  User is viewing an Item Profile.

**_Trigger_**: User clicks "Username", in the text "Owned by _Username_"

**_Postcondition_**: Contact information for that Thing displayed

**_Basic Flow_**:

1. User selects clickable owner's username on an item's profile page
2. System displays the public profile page of the owner of the item

**_Exceptions_**:

---
###Tests
Tests for User profile can be found here: [User Profile Tests](https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/UserProfileTest.java), [User Profile Activity Test] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/EditProfileActivityTest.java)