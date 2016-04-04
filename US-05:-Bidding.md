
###**US 05.01.01**

**_Name_**: PlaceBidOnAvailableThing  
**_Actors_**: Logged-in user (primary), Secondary User  
**_Goal_**: User places a bid on an available item  
**_Precondition_**: User is logged in. User is viewing an Item Profile. User has a
monetary amount in account.  
**_Trigger_**: User selects "Place Bid" and enters "Bid Amount" on the Item Profile
View.  
**_Postcondition_**: Bid is placed on item and notification sent to owner.  
**_Exceptions_**:  
1. Bidding user does not have enough monetary amount in account for bid.  
2. Item is no longer available by the time bid is placed.  

**_Basic Flow_**  
1. Logged In User enters bid amount presses "Place Bid"  
2. System verifies user has amount in account.  
3. System registers bid on item.  
4. System sends Secondary User (owner) a notification concerning new bid.  

---
###**US 05.02.01**

**_Name_**: SeeMyBiddedThings  
**_Actors_**: Logged-in user (primary)  
**_Goal_**: See all things user has placed a bid upon.  
**_Precondition_**: User is logged in. User is in the Items View and User has
placed bid on atleast one item.  
**_Trigger_**: User selects "See My Bids" button in the Items View  
**_Postcondition_**: Server returns the list of items that user has placed a bid on.
Thing's descriptions, statuses and owners are also displayed.  
**_Exceptions_**:  

**_Basic Flow_**  
1. Logged in User selects "See My Bids"  
2. Server finds all items where user has a bid.  
3. Server displays list to the user.  

---
###**US 05.03.01**

**_Name_**: ReceiveNewBidNotification  
**_Actors_**: Logged-in user (primary), Secondary User  
**_Goal_**: New notification displayed in the notification view  
**_Precondition_**: User has an Item available for taking bids  
**_Trigger_**: Secondary user places bid on user's item.  
**_Postcondition_**: Server adds notification to user notifications.  
**_Exceptions_**:  

**_Basic Flow_**  
1. Secondary User places bid on Logged In User's item  
2. Server sends Logged In User new notification about bid  

---
###**US 05.04.01**

**_Name_**: SeeAllMyThingsWithBid  
**_Actors_**: Logged-in user (primary)  
**_Goal_**: Show all items owned by user that have atleast one bid on them.  
**_Precondition_**: User is logged in. User has atleast one item available. User
has atleast one item with at least one bid on it.  
**_Trigger_**: User selects "See Items With Bids" from the Items view  
**_Postcondition_**: Server rechecks items to ensure bids are still present on the
items. The list of items is shown in the view.  
**_Exceptions_**:  

**_Basic Flow_**  
1. Logged In User selects "See Items With Bids"
2. Server finds all of the user's items that have bids.  
3. List is displayed to the user.  

---
###**US 05.05.01**

**_Name_**: ViewAllBidsOnMyItem  
**_Actors_**: Logged-in user (primary)  
**_Goal_**: Show all the bids placed on an owned available item  
**_Precondition_**: User is logged in. User is viewing owned items in Items View.  
**_Trigger_**: User selects an owned item from the item view.  
**_Postcondition_**: Server checks item to see all bids placed. User is shown list
of all bids placed on the item.  
**_Exceptions_**:  

**_Basic Flow_**  
1. User selects an owned item.  
2. Server gets list of all bids for the item  
3. List is shown to the user.  

---
###**US 05.06.01**

**_Name_**: AcceptBidOnItem  
**_Actors_**: Logged-in user (primary), Secondary User  
**_Goal_**: User accepts a bid placed on owned item and lends item to Secondary
User  
**_Precondition_**: User logged in. User viewing an items bids. Item has atleast
one bid placed on it.  
**_Trigger_**: User selects "Accept Bid" button on the items bids.  
**_Postcondition_**:  Selected bid is accepted. The item is considered borrowed by bid placing user. Remaining bids are marked as declined.  
**_Exceptions_**:  
1. Bid removed before accepted.
2. Secondary User no longer has enough balance in account.  

**_Basic Flow_**  
1. Logged In User selects Accept Bid.  
2. Server starts transaction.  
  2.1 Server marks other bids as declined.  
  2.2 Server changes status of item to borrowed  
  2.3 Server marks Secondary User as the new Possessor of item.  
  2.4 Server reduces Secondary User's balance by bid amount.  
3. If transaction fails rollback.  

---
###**US 05.07.01**

**_Name_**: DeclineBidOnItem  
**_Actors_**: Logged-in user (primary), Secondary User  
**_Goal_**: A bid is declined on an owned item  
**_Precondition_**: User is logged in. User viewing an items bids. Item has at least
one bid placed on it.  
**_Trigger_**: User selects "Decline Bid" button on the items bids.  
**_Postcondition_**: Bid is marked as declined  
**_Exceptions_**: No bids available on item.

**_Basic Flow_**  
1.  Logged in user selects "Decline Bid"  
2.  Server marks the bid as declined.  

---
###Tests
Tests for bidding can be found here: [Bidding Tests](https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/BiddingTest.java) and [TestUseCaseBidding] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseBidding.java)