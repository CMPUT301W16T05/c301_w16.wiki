
###**US 07.01.01 - Set a Borrowed Thing Available When Returned**

**_Name_**: setReturned  
**_Actors_**: Logged-in user (primary), Secondary user    
**_Goal_**: When a thing that primary user owns is returned, change status from 'borrowed' to 'available'.    
**_Precondition_**: User must be logged in. Item must exist. Status must be set to borrowed.   
**_Trigger_**: Other user releases a Thing from their posession.   
**_Postcondition_**: The Thing is placed back into the primary users possession, and the status is set to available. It become searchable again.  
**_Possible Exceptions_**:  
1.1 Secondary user never releases an item - set a time constraint  
3.1 Signal does not send or is not received   
6.1 Item does not re-appear     

Wrong items appear in the view.  

 **_Basic Flow_**  
1. Secondary user releases possession of a Thing owned by primary user.  
2. Thing is removed from the secondary user's data and views.  
3. System send information out to the owner of the Thing, indicating the item has been cleared.  
4. Primary user receives the signal and setReturned is called.    
5. setReturned clears the possession of a Thing, and sets the status to Available.    
6. Item becomes searchable again.  

---
###Tests
Tests for returning can be found here: [TestUseCaseReturning] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseReturning.java)