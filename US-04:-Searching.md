###US 04.01.01 - Keyword Search

**_Name_**: SearchByKeywords
	
**_Actors_**: Borrower (primary)
	
**_Goal_**: Retrieve a list of all things not currently borrowed with descriptions containing all keywords
	
**_Precondition_**: Borrower is logged in.  Borrower knows keywords they will search for.  Borrower is viewing the Search screen. 

**_Trigger_**: Borrower enters one or more keywords, then presses ENTER/Search
	
**_Postcondition_**: On success, list of any matching Things retrieved

**_Basic Flow_**:

1. Borrower selects "Search" on the Home screen, or chooses to return to the Search page from a previous search
2. System displays Search page to User
3. Borrower enters keyword(s) into the search bar
4. System retrieves a list of all things not currently borrowed with descriptions containing the keyword(s)
	
**_Exceptions_**:

* 3) If Borrower enters nothing in the search field but presses ENTER/Search
 * 3.1) System displays an error
 * 3.2) System returns to step 2

---
###US 04.02.01 - View Search Results

**_Name_**: ViewSearchResults
	
**_Actors_**: Borrower (primary)
	
**_Goal_**: Display items matching search that are not currently borrowed, with their description, owner username, and status

**_Precondition_**: Borrower has performed a valid search as per US 04.01.01

**_Trigger_**: Search (Elasticsearch?) returns some Thing(s) that is/are not borrowed
	
**_Postcondition_**: On success, list of matching Thing(s) with required information displayed

**_Basic Flow_**:

1. US 04.01.01 executed
2. System displays list of search results
3. Borrower views search results
	
**_Exceptions_**:

* 1) If there are no matching Things
 * 1.1) display a message like, "Your search has returned no results."
 * 1.2) allow Borrower to perform another search as per US 04.01.01

---
###Tests
Tests for searching can be found here: [Searching Tests](https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/SearchTest.java), [Searching UI Test] (https://github.com/CMPUT301W16T05/c301_w16/blob/master/app/src/androidTest/java/com/example/c301_w16_g5/c301_w16_g5/SearchActivityUITest.java)