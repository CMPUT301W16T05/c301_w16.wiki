## User Stories
###Things

**US 01.01.01**

As an owner, I want to add a thing in my things, each denoted with a clear, suitable description.

**US 01.02.01**

As an owner, I want to view a list of all my things, and their descriptions and statuses.

**US 01.03.01**

As an owner, I want to view one of my things, its description and status.

**US 01.04.01**

As an owner, I want to edit a thing in my things.

**US 01.05.01**

As an owner, I want to delete a thing in my things.

###Status

**US 02.01.01**
As an owner or borrower, I want a thing to have a status of one of: available, bidded, or borrowed.

###User profile

**US 03.01.01**

As a user, I want a profile with a unique username and my contact information.
* try with unique username and all fields filled in correctly
* try with a username already in use
* try with a blank field
* try entering a non-numeric value in a numeric field (phone number, postal code)
* try entering an invalid number of digits in a numeric field
* try with contact information that matches an existing user, but a new, unique user name

**US 03.02.01**

As a user, I want to edit the contact information in my profile.
* try an edit where all fields keep valid values
* try changing to a username already in use
* try clearing a field
* try entering a non-numeric value in a numeric field (phone number, postal code)
* try changing to an invalid number of digits in a numeric field
* try changing contact information to match an existing user

**US 03.03.01**

As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.
* try an existing username
* try a username that doesn't exist
* try your own username

###Searching

**US 04.01.01**

As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all the keywords.
* try keywords that match at least one item not already borrowed
* try specifying nothing
* try specifying nonsense words/words that match nothing
* try specifying only non-alphabetic characters

**US 04.02.01**

As a borrower, I want search results to show each thing not currently borrowed with its description, owner username, and status.
* try a set of search results that contains more than one item
* try a search that matches nothing in the system
* try a search whose results are reduced because at least one matching item is borrowed

###Bidding

**US 05.01.01**

As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).

**US 05.02.01**

As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.

**US 05.03.01**

As an owner, I want to be notified of a bid.

**US 05.04.01**

As an owner, I want to view a list of my things with bids.

**US 05.05.01**

As an owner, I want to view the bids on one of my things.

**US 05.06.01**

As an owner, I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined.)

**US 05.07.01**

As an owner, I want to decline a bid on one of my things.

###Borrowing

**US 06.01.01**

As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.

**US 06.02.01**

As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.

###Returning

**US 07.01.01**

As an owner, I want to set a borrowed thing to be available when it is returned.

###Offline behaviour

**US 08.01.01**

As an owner, I want to define new things while offline, and push the additions once I get connectivity.
* try defining a thing according to requirements
* try defining a thing invalidly
* try regaining connectivity only very briefly, before losing it again

## Use Cases
### Things

**US 01.01.01**

_Name_: 
	AddAThing

_Actors_:
	Logged-in user (primary)
	Server 

_Goal_:				
	Add a new thing to the user's list of things.

_Precondition_:
	User must be logged in.
	The add button on the items page must be clicked
		to open the add thing view.
	Item's information must be filled in in the item
		profile view.

_Trigger_:
	Click the 'Save' button on the item profile view.

_Postcondition_:
	The item has been added for the user as an available item.
	The item profile view is opened with editing disabled. 

_Exceptions_:
	Information not filled in on the item profile view.
	Invalid information filled for item.


**US 01.01.02**

_Name_: 
	SeeAllMyThings

_Actors_:
	Logged-in user (primary)
	Server

_Goal_:
	See all of user's things. 
	Includes all things lent out, rented, and owned
		but not lent out.

_Precondition_:
	User must be logged in.
	User must be on home page.

_Trigger_:
	Click the 'Items' button on the home page.

_Postcondition_:
	The Items view is opened with the default view.

_Exceptions_:


**US 01.01.03**

_Name_: 
	ViewMyThing

_Actors_:
	Logged-in user (primary)
	Server

_Goal_:
	See details of a specific thing that user has.

_Precondition_:
	User must be logged in.
	User must be on items page.
	User must own item.

_Trigger_:
	Click on an item in any of the tabs on the items page.
	The item status and owner determines what page opens.

_Postcondition_:
	Item profile is opened with 'Edit' button and a
		'View Bids' button.

_Exceptions_:


**US 01.01.04**

_Name_: 
	EditMyThing

_Actors_:
	Logged-in user (primary)
	Server

_Goal_:
	Edit details of a specific thing that user has.

_Precondition_:
	User must be logged in.
	User must own item.
	Item must be in user's possession, i.e. it's status 
		must be available.
	User must click 'Edit' button on an item's profile page.

_Trigger_:
	Click on the 'Save' button in an item's profile.

_Postcondition_:
	The item is saved with its new information.

_Exceptions_:


**US 01.01.05**

_Name_: 
	DeleteMyThing

_Actors_:
	Logged-in user (primary)
	Server

_Goal_:
	Delete a specific thing that user has.

_Precondition_:
	User must be logged in.
	User must own item.
	Item must be in user's possession, i.e. it's status 
		must be available.
	User must click 'Edit' button on an item's profile page.

_Trigger_:
	Click on the 'Delete' button in an item's profile.

_Postcondition_:
	The item is deleted from the system.

_Exceptions_:

### Status

**US 02.01.01**

_Name_: 
	ThingHasStatus

_Actors_:
	Server (primary)

_Goal_:
	All items must have a status.

_Precondition_:

_Trigger_:
	Adding, bidding-on, and lending out items must change
		item's status.

_Postcondition_:
	Adding a new item will initialize it with available status.
	Bidding on an item will change status to bidded.
	Accepting a big will change status to borrowed.

_Exceptions_:

###User Profile

**US 03.01.01**

_Name_: AddMyProfile

_Actors_: User (primary)

_Goal_: Store contact information and username (unique) for user
	
_Precondition_: User is logged in and does not have a profile saved

_Trigger_: User opens app from launcher

_Postcondition_: User profile created

_Basic Flow_:

1. User opens app the app from the launchpad, having not created a profile in the past
2. System displays profile creation page
3. User fills out their profile details in the fields and presses "Save"
4. System saves information and returns User to Home screen

_Exceptions_: 

* 3) If User fails to fill in all required fields or gives an invalid input
 * 3.1) System displays an error
 * 3.2) System returns to step 2

**US 03.02.01**

_Name_: EditMyProfile
	
_Actors_: User (primary)
	
_Goal_: User changes their contact information
	
_Precondition_: User is logged in, has already created profile, and desires to change their profile.  User has selected "Profile" on the Home screen.

_Trigger_: User selects "Edit" on their profile page
	
_Postcondition_: On success, new User profile details saved

_Basic Flow_:

1. User selects "Profile" on Home screen
2. System displays profile edit page with User's saved details
3. User edits their profile details and presses "Save"
4. System saves information and returns User to Profile screen
	
_Exceptions_: 

* 3) If User leaves a field blank or gives an invalid input
 * 3.1) System displays an error
 * 3.2) System returns to step 2

**US 03.03.01**

_Name_: GetUserForThing

_Actors_: User (primary)

_Goal_: User retrieves and shows contact information corresponding to a selected Thing

_Precondition_: User is logged in.  User is viewing an Item Profile.

_Trigger_: User clicks "Username", in the text "Owned by _Username_"

_Postcondition_: Contact information for that Thing displayed

_Basic Flow_:

1. User selects clickable owner's username on an item's profile page
2. System displays the public profile page of the owner of the item

_Exceptions_:

###Searching

**US 04.01.01**

_Name_: SearchByKeywords
	
_Actors_: Borrower (primary)
	
_Goal_: Retrieve a list of all things not currently borrowed with descriptions containing all keywords
	
_Precondition_: Borrower is logged in.  Borrower knows keywords they will search for.  Borrower is viewing the Search screen. 

_Trigger_: Borrower enters one or more keywords, then presses ENTER/Search
	
_Postcondition_: On success, list of any matching Things retrieved

_Basic Flow_:

1. Borrower selects "Search" on the Home screen, or chooses to return to the Search page from a previous search
2. System displays Search page to User
3. Borrower enters keyword(s) into the search bar
4. System retrieves a list of all things not currently borrowed with descriptions containing the keyword(s)
	
_Exceptions_:

* 3) If Borrower enters nothing in the search field but presses ENTER/Search
 * 3.1) System displays an error
 * 3.2) System returns to step 2

**US 04.02.01**

_Name_: ViewSearchResults
	
_Actors_: Borrower (primary)
	
_Goal_: Display items matching search that are not currently borrowed, with their description, owner username, and status

_Precondition_: Borrower has performed a valid search as per US 04.01.01

_Trigger_: Search (Elasticsearch?) returns some Thing(s) that is/are not borrowed
	
_Postcondition_: On success, list of matching Thing(s) with required information displayed

_Basic Flow_:

1. US 04.01.01 executed
2. System displays list of search results
3. Borrower views search results
	
_Exceptions_:

* 1) If there are no matching Things
 * 1.1) display a message like, "Your search has returned no results."
 * 1.2) allow Borrower to perform another search as per US 04.01.01

###Bidding

**US 05.01.01**

_Name_: PlaceBidOnAvailableThing

_Actors_: Logged-in user (primary), Server, Secondary User

_Goal_: User places a bid on an available item

_Precondition_: User is logged in. User is viewing an Item Profile. User has a
monetary amount in account.

_Trigger_: User selects "Place Bid" and enters "Bid Amount" on the Item Profile
View.

_Postcondition_: System rechecks Item availability. If item still available
system places bid on item. System sends notification to Secondary User. 

_Exceptions_:
	User does not have enough monetary amount in account for bid
	Item is no longer available by the time bid is placed.

**US 05.02.01**

_Name_: SeeMyBiddedThings 

_Actors_: Logged-in user (primary), Server

_Goal_: See all things user has placed a bid upon.

_Precondition_: User is logged in. User is in the Items View and User has
placed bid on atleast one item.

_Trigger_: User selects "See My Bids" button in the Items View

_Postcondition_: Server checks if there are things with a bid on them from the
user. The list of things that have bids on them by the user are displayed.
Thing's descriptions, statuses and owners are also displayed.

_Exceptions_: There are no things that the user has a bid on.

**US 05.03.01**

_Name_: ReceiveNewBidNotification

_Actors_: Logged-in user (primary), Server, Secondary User

_Goal_: New notification displayed in the notification view

_Precondition_: User has an Item available for taking bids

_Trigger_: Secondary user places bid on user's item.

_Postcondition_: Server adds notification to user notifications.

_Exceptions_:  

**US 05.04.01**

_Name_: SeeAllMyThingsWithBid

_Actors_: Logged-in user (primary), Server

_Goal_: Show all items owned by user that have atleast one bid on them.

_Precondition_: User is logged in. User has atleast one item available. User
has atleast one item with at least one bid on it.

_Trigger_: User selects "See Items With Bids" from the Items view

_Postcondition_: Server rechecks items to ensure bids are still present on the
items. The list of items is shown in the view.

_Exceptions_: No Items with Bids

**US 05.05.01**

_Name_: ViewAllBidsOnMyItem

_Actors_: Logged-in user (primary), Server

_Goal_: Show all the bids placed on an owned available item

_Precondition_: User is logged in. User is viewing owned items in Items View.

_Trigger_: User selects an owned item from the item view.

_Postcondition_: Server checks item to see all bids placed. User is shown list
of all bids placed on the item.

_Exceptions_: No bids placed on the item.

**US 05.06.01**

_Name_: AcceptBidOnItem

_Actors_: Logged-in user (primary), Server, Secondary User

_Goal_: User accepts a bid placed on owned item and lends item to Secondary
User

_Precondition_: User logged in. User viewing an items bids. Item has atleast
one bid placed on it.

_Trigger_: User selects "Accept Bid" button on the items bids.

_Postcondition_: Server rechecks to ensure bid has not been deleted by
secondary user. Begin transaction. Server marks other bids as declined. Server
changes status of Item to borrowed by secondary user. If transaction fails
rollback else commit.

_Exceptions_: Bid removed before accepted.

**US 05.07.01**

_Name_: DeclineBidOnItem

_Actors_: Logged-in user (primary), Server, Secondary User

_Goal_: A bid is declined on an owned item

_Precondition_: User is logged in. User viewing an items bids. Item has atleast
one bid placed on it.

_Trigger_: User selects "Decline Bid" button on the items bids.

_Postcondition_: Server rechecks to ensure bid is still placed on the item. Bid
is marked as declined. Server sends secondary user notification about declined
bid.

_Exceptions_: No bids available on item.


###Returning

**US 07.01.01**

_Name_: ItemReturned

_Actors_: Logged-in user (primary), Server, Secondary user

_Goal_: To set an Thing owned by the primary User to available from borrowed upon Thing return.

_Precondition_: User must be logged in. An owned Thing must be borrowed.

_Trigger_: Secondary user releases a borrowed item.

_Postcondition_: Primary user has owned Thing status change from borrowed to available. Secondary user loses access to the item.

_Exceptions_: Communication error between users, status updating issues, removing a Thing from the borrower’s list of Things.

###Offline behaviour

**US 08.01.01**

_Name_: AddAThingOffline
	
_Actors_: Owner (primary)
	
_Goal_: Owner defines a new Thing while offline, which is pushed once connectivity is regained
	
_Precondition_: Owner knows the Thing they would like to add and its details.  Owner has selected "Items" on the Home screen, then "+", then filled in the Thing's information.  There is no internet connection.

_Trigger_: Owner presses "Save"
	
_Postcondition_: On success, new Thing is saved locally on the device, and is pushed to the server once an internet connection is found.

_Basic Flow_:

1. Owner selects "Items" on the Home screen, then "+", fills in the Thing's information, and presses "Save"
2. System caches Owner's addition
3. System monitors for internet connection to return, in the meantime allowing the Owner to use the app with offline functionality
4. System pushes changes to the server when the network connection returns
5. Others can now view and bid on the Owner's Thing
	
_Exceptions_:

* 2) If enough offline additions have been made that the cache is full
 * 2.1) do not save and display an error message
 * 2.2) return to Home