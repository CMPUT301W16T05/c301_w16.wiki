## User Stories
**Things**

_US 01.01.01_ -
As an owner, I want to add a thing in my things, each denoted with a clear, suitable description.

_US 01.02.01_ -
As an owner, I want to view a list of all my things, and their descriptions and statuses.

_US 01.03.01_ -
As an owner, I want to view one of my things, its description and status.

_US 01.04.01_ -
As an owner, I want to edit a thing in my things.

_US 01.05.01_ -
As an owner, I want to delete a thing in my things.

**Status**

_US 02.01.01_ -
As an owner or borrower, I want a thing to have a status of one of: available, bidded, or borrowed.

**User profile**

_US 03.01.01_ -
As a user, I want a profile with a unique username and my contact information.
* try with unique username and all fields filled in correctly
* try with a username already in use
* try with a blank field
* try entering a non-numeric value in a numeric field (phone number, postal code)
* try entering an invalid number of digits in a numeric field
* try with contact information that matches an existing user, but a new, unique user name

_US 03.02.01_ -
As a user, I want to edit the contact information in my profile.
* try an edit where all fields keep valid values
* try changing to a username already in use
* try clearing a field
* try entering a non-numeric value in a numeric field (phone number, postal code)
* try changing to an invalid number of digits in a numeric field
* try changing contact information to match an existing user

_US 03.03.01_ -
As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.
* try an existing username
* try a username that doesn't exist
* try your own username

**Searching**

_US 04.01.01_ -
As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all the keywords.
* try keywords that match at least one item not already borrowed
* try specifying nothing
* try specifying nonsense words
* try specifying highly non-descriptive words, such as "a", "the", "of"

_US 04.02.01_ -
As a borrower, I want search results to show each thing not currently borrowed with its description, owner username, and status.
* try a set of search results that contains more than one item
* try a search that matches nothing in the system
* try a search that would only retrieve items that are already borrowed

**Bidding**

_US 05.01.01_ -
As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).

_US 05.02.01_ -
As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.

_US 05.03.01_ -
As an owner, I want to be notified of a bid.

_US 05.04.01_ -
As an owner, I want to view a list of my things with bids.

_US 05.05.01_ -
As an owner, I want to view the bids on one of my things.

_US 05.06.01_ -
As an owner, I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined.)

_US 05.07.01_ -
As an owner, I want to decline a bid on one of my things.

**Borrowing**

_US 06.01.01_ -
As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.

_US 06.02.01_ -
As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.

**Returning**

_US 07.01.01_ -
As an owner, I want to set a borrowed thing to be available when it is returned.

**Offline behavior**

_US 08.01.01_ -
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
	SeeAllThings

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

###Borrowing

**US 06.01.01**

Name: seeBorrowed_FromOthers

Actors: Logged-in user (primary), Server, Secondary user 

Goal: Out of Things involved with the user (primary), view all Things borrowed from other users.

Precondition: User must be logged in. User must be in Items view. User must have borrowed an item.

Trigger: User selects the appropriate button in the Item View to display borrowed items.

Postcondition: The items owned by another user, but borrowed by the current User, will be displayed over the default Item view.

Exceptions: No items exist in the view.

**US 06.02.01**

Name: seeBorrowed_FromMe

Actors: Logged-in user (primary), Server, Secondary user

Goal: Out of Things involved with the user (primary), view all my Things with status set to borrowed.

Precondition: User must be logged in. User must be in the items view. User must have an item being borrowed.

Trigger: User selects the appropriate button in the Item View to display borrowed items.

Postcondition: The items owned by primary user, but borrowed by the current User, will be displayed over the default Item view. 

Exceptions: No items exist in the view.

###Returning

**US 07.01.01**

Name: ItemReturned

Actors: Logged-in user (primary), Server, Secondary user

Goal: To set an Thing owned by the primary User to available from borrowed upon Thing return.

Precondition: User must be logged in. An owned Thing must be borrowed.

Trigger: Secondary user releases a borrowed item.

Postcondition: Primary user has owned Thing status change from borrowed to available. Secondary user loses access to the item.

Exceptions: Communication error between users, status updating issues, removing a Thing from the borrower’s list of Things.

