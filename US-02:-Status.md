###US 02.01.01 - Thing Has Status: Available, Bidded, or Borrowed

**_Name_:** 
	ThingHasStatus

**_Actors_:**
	Server (primary)

**_Goal_:**
	All items must have a status.

**_Precondition_:**

**_Trigger_:**
	Adding, bidding-on, and lending out items must change
		item's status.

**_Postcondition_:**
	Adding a new item will initialize it with available status.
	Bidding on an item will change status to bidded.
	Accepting a big will change status to borrowed.

**_Exceptions_:**

---
###Tests
Tests for status can be found here: [Status Tests](https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/ChickenTest.java) and [TestUseCaseStatus] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseStatus.java)