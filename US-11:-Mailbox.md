###US 11.01.01 - Send Message to Other User

**_Name_:** 
	SendMessageToUser

**_Actors_:**
	Logged-in user (primary)
	Other (receiving) user (secondary)

**_Goal_:**			
	User sends a message to another user's mailbox.

**_Precondition_:**
	User must be logged in.
	User must have created a message containing text to send from the mailbox screen.

**_Trigger_:**
	User presses 'send'.

**_Postcondition_:**
	The message is sent, and will appear in the receiving user's mailbox when they log on.

**_Exceptions_:**
	Invalid message format (e.g. empty message).
	User offline.

---
###US 11.02.01 - View Message from Other User

**_Name_:** 
	ViewMessage

**_Actors_:**
	Logged-in user (primary)
	Other (sending) user (secondary)

**_Goal_:**			
	User views a message in their mailbox.

**_Precondition_:**
	User must be logged in.
	User must be on the mailbox screen.

**_Trigger_:**
	User clicks on message.

**_Postcondition_:**
	Full message visible on the screen.

**_Exceptions_:**

---
###US 11.03.01 - Delete Message from Mailbox

**_Name_:** 
	DeleteMessage

**_Actors_:**
	Logged-in user (primary)

**_Goal_:**			
	User deletes a message from their mailbox.

**_Precondition_:**
	User must be logged in.
	User must be viewing a message.

**_Trigger_:**
	User clicks 'delete' button.

**_Postcondition_:**
	Message no longer exists in User's mailbox.

**_Exceptions_:**

---
###Tests
Tests for returning can be found here: [TestUseCaseMailbox] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/TestUseCaseMailbox.java)