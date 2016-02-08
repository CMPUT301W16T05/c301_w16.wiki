#Borrowing

###**US 06.01.01 - See Things Being Borrowed from Others**

**_Name_**:  
seeBorrowed_FromOthers  
**_Actors_**:  
Logged-in user (primary), Server, Secondary user  
**_Goal_**:  
Out of Things involved with the user (primary), view all Things borrowed from other users.  
**_Precondition_**:  
User must be logged in. User must be in Items view. User must have borrowed an item.  
**_Trigger_**:  
User selects the appropriate button in the Item View to display borrowed items.  
**_Postcondition_**:  
The items owned by another user, but borrowed by the current User, will be displayed over the default Item view.  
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

**US 06.02.01 - See Owned Things Being Borrowed by Others**

**_Name_**:  
seeBorrowed_FromMe  
**_Actors_**:  
Logged-in user (primary), Server, Secondary user  
**_Goal_**:  
Out of Things involved with the user (primary), view all my Things with status set to borrowed.  
**_Precondition_**:  
User must be logged in. User must be in the items view. User must have an item being borrowed.  
**_Trigger_**:  
User selects the appropriate button in the Item View to display borrowed items.  
**_Postcondition_**:  
The items owned by primary user, but borrowed by the current User, will be displayed over the default Item view.   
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


***

**Test**  

```
public class BorrowTest extends ActivityInstrumentationTestCase2<Thing> {
    public Thing thing1 = new Thing();
    public Thing thing2 = new Thing();
    public Thing thing3 = new Thing();
    public Thing thing4 = new Thing();
    ArrayList<Thing> listOfThings = new ArrayList<Thing>();

    /*
     * Create a list of reference items with which to test.
     */
    @before
    public void InitializeThings(){
        thing1.setTitle("Name");
        thing1.setDescription("Description");
        thing1.setStatus("Available");
        thing1.setOwner(user.getId());

        thing2.setTitle("Name");
        thing2.setDescription("Description");
        thing2.setStatus("Borrowed");
        thing2.setOwner(user.getId());

        thing3.setTitle("Name");
        thing3.setDescription("Description");
        thing3.setStatus("Available");
        thing3.setOwner("SomeoneElse");

        thing4.setTitle("Name");
        thing4.setDescription("Description");
        thing4.setStatus("Borrowed");
        thing4.setOwner("SomeoneElse");

        listOfThings.add(thing1);
        listOfThings.add(thing2);
        listOfThings.add(thing3);
        listOfThings.add(thing4);
    }

    /*
     * Will require testing an activity and verifying that upon launching the
     * sub-activity only displays items belonging to another user and have status
     * 'borrowed'
     */
    @test
    public void test_getBorrowedFromOthers(){
        ArrayList(Thing) borrowedThings = Activity.getBorrowedFromOthers(listOfThings);
        assertEqual(borrowedThings, new ArrayList<Thing>(thing4));
    }

    /*
     * Will require testing an activity and verifying that upon launching the
     * sub-activity only displays items belonging to self and have status
     * 'borowed'
     */
    @test
    public void getBorrowedFromMe(){
        ArrayList<Thing> myBorrowedThings = Activity.getBorrowedFromMe(listOfThings);
        assertEqual(myBorrowedThings, new ArrayList<Thing>(thing2));
    }
}
```