###US 08.01.01 - Add a Chicken Offline

**_Name_**: AddAThingOffline
	
**_Actors_**: Owner (primary)
	
**_Goal_**: Owner defines a new Thing while offline, which is pushed once connectivity is regained
	
**_Precondition_**: Owner knows the Thing they would like to add and its details.  Owner has selected "Items" on the Home screen, then "+", then filled in the Thing's information.  There is no internet connection.

**_Trigger_**: Owner presses "Save"
	
**_Postcondition_**: On success, new Thing is saved locally on the device, and is pushed to the server once an internet connection is found.

**_Basic Flow_**:

1. Owner selects "Items" on the Home screen, then "+", fills in the Thing's information, and presses "Save"
2. System caches Owner's addition
3. System monitors for internet connection to return, in the meantime allowing the Owner to use the app with offline functionality
4. System pushes changes to the server when the network connection returns
5. Others can now view and bid on the Owner's Thing
	
**_Exceptions_**:

* 2) If enough offline additions have been made that the cache is full
 * 2.1) do not save and display an error message
 * 2.2) return to Home

---
###Tests
Tests for offline behaviour can be found here: [TestUseCaseOfflineBehaviour] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseOfflineBehaviour.java)