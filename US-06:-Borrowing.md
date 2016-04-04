
###**US 06.01.01 - See Things Being Borrowed from Others**

**_Name_**: seeBorrowed_FromOthers  
**_Actors_**: Logged-in user (primary), Secondary user  
**_Goal_**: Out of Things involved with the user (primary), view all Things borrowed from other users.  
**_Precondition_**: User must be logged in. User must be in Items view. User must have borrowed an item.  
**_Trigger_**: User selects the appropriate button in the Item View to display borrowed items.  
**_Postcondition_**: The items owned by another user, but borrowed by the current User, will be displayed over the default Item view.  
**_Exceptions_**:  
No items exist in the view.  
Wrong items appear in the view.  

 **_Basic Flow_**  
1. Primary user opens the item view.  
2. Default item view is loaded.  
3. User chooses tab corresponding to items borrowed from others.  
4. System prepares a new set of data, with only items owned by others and status set to borrowed.  
5. System displays the data to the user.  
6. User can choose to select item and view further details.  



***

###**US 06.02.01 - See Owned Things Being Borrowed by Others**

**_Name_**: seeBorrowed_FromMe  
**_Actors_**: Logged-in user (primary), Secondary user  
**_Goal_**: Out of Things involved with the user (primary), view all my Things with status set to borrowed.  
**_Precondition_**: User must be logged in. User must be in the items view. User must have an item being borrowed.  
**_Trigger_**: User selects the appropriate button in the Item View to display borrowed items.  
**_Postcondition_**: The items owned by primary user, but borrowed by the current User, will be displayed over the default Item view.   
**_Exceptions_**:  
No items exist in the view.  
Wrong items exist in the view.  

 **_Basic Flow_**  
1. Primary user opens the item view.  
2. Default item view is loaded.  
3. User chooses tab corresponding to items being borrowed by others. 
4. System prepares a new set of data, with only items owned by self and borrowed by others.  
5. System displays the data to the user.  
6. User can choose to select item and view further details.  

---
###Tests
Tests for borrowing can be found here: [Borrowing Tests](https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/BorrowTest.java) and [TestUseCaseBorrowing] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseBorrowing.java)