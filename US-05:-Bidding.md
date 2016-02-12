
###**US 05.01.01**

**_Name_**: PlaceBidOnAvailableThing  
**_Actors_**: Logged-in user (primary), Secondary User  
**_Goal_**: User places a bid on an available item  
**_Precondition_**: User is logged in. User is viewing an Item Profile. User has a
monetary amount in account.  
**_Trigger_**: User selects "Place Bid" and enters "Bid Amount" on the Item Profile
View.  
**_Postcondition_**: System rechecks Item availability. If item still available
system places bid on item. System sends notification to Secondary User.  
**_Exceptions_**:
	User does not have enough monetary amount in account for bid
	Item is no longer available by the time bid is placed.

**Basic Flow**
1. 
2.

---
###**US 05.02.01**

**_Name_**: SeeMyBiddedThings  
**_Actors_**: Logged-in user (primary), Server  
**_Goal_**: See all things user has placed a bid upon.  
**_Precondition_**: User is logged in. User is in the Items View and User has
placed bid on atleast one item.  
**_Trigger_**: User selects "See My Bids" button in the Items View  
**_Postcondition_**: Server checks if there are things with a bid on them from the
user. The list of things that have bids on them by the user are displayed.
Thing's descriptions, statuses and owners are also displayed.  
**_Exceptions_**: There are no things that the user has a bid on.  

**Basic Flow**
1.
2.

---
###**US 05.03.01**

**_Name_**: ReceiveNewBidNotification  
**_Actors_**: Logged-in user (primary), Server, Secondary User  
**_Goal_**: New notification displayed in the notification view  
**_Precondition_**: User has an Item available for taking bids  
**_Trigger_**: Secondary user places bid on user's item.  
**_Postcondition_**: Server adds notification to user notifications.  
**_Exceptions_**:  

**Basic Flow**
1.
2.

---
###**US 05.04.01**

**_Name_**: SeeAllMyThingsWithBid  
**_Actors_**: Logged-in user (primary), Server  
**_Goal_**: Show all items owned by user that have atleast one bid on them.  
**_Precondition_**: User is logged in. User has atleast one item available. User
has atleast one item with at least one bid on it.  
**_Trigger_**: User selects "See Items With Bids" from the Items view  
**_Postcondition_**: Server rechecks items to ensure bids are still present on the
items. The list of items is shown in the view.  
**_Exceptions_**: No Items with Bids  

**Basic Flow**
1.
2.

---
###**US 05.05.01**

**_Name_**: ViewAllBidsOnMyItem  
**_Actors_**: Logged-in user (primary), Server  
**_Goal_**: Show all the bids placed on an owned available item  
**_Precondition_**: User is logged in. User is viewing owned items in Items View.  
**_Trigger_**: User selects an owned item from the item view.  
**_Postcondition_**: Server checks item to see all bids placed. User is shown list
of all bids placed on the item.  
**_Exceptions_**: No bids placed on the item.  

**_Basic Flow_**
1.
2.

---
###**US 05.06.01**

**_Name_**: AcceptBidOnItem  
**_Actors_**: Logged-in user (primary), Server, Secondary User  
**_Goal_**: User accepts a bid placed on owned item and lends item to Secondary
User  
**_Precondition_**: User logged in. User viewing an items bids. Item has atleast
one bid placed on it.  
**_Trigger_**: User selects "Accept Bid" button on the items bids.  
**_Postcondition_**: Server rechecks to ensure bid has not been deleted by
secondary user. Begin transaction. Server marks other bids as declined. Server
changes status of Item to borrowed by secondary user. If transaction fails
rollback else commit.  
**_Exceptions_**: Bid removed before accepted.  

**_Basic Flow_**
1.
2.

---
###**US 05.07.01**

**_Name_**: DeclineBidOnItem  
**_Actors_**: Logged-in user (primary), Server, Secondary User  
**_Goal_**: A bid is declined on an owned item  
**_Precondition_**: User is logged in. User viewing an items bids. Item has atleast
one bid placed on it.  
**_Trigger_**: User selects "Decline Bid" button on the items bids.  
**_Postcondition_**: Server rechecks to ensure bid is still placed on the item. Bid
is marked as declined. Server sends secondary user notification about declined
bid.  
**_Exceptions_**: No bids available on item.

**_Basic Flow_**
1.
2.