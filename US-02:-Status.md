## Status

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
