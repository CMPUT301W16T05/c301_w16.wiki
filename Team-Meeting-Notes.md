## Meeting #7 - Mar 29, 2016
All here

General notes:
* A bit confusing to add and edit user in the same activity - maybe revise?
* Delete photo needs to be implemented.
* Spamming the save button - disable button after first click will solve it.
* Document methods and generate Javadocs, but what was there was good.  Method names were descriptive, but some documentation will still be helpful.
* Test cases!  Tests are worth A LOT.  If running low on time, test the use cases.
* Look some more at intent & UI testing (see last meeting's notes).  There is also a good example from last semester.
* Don't forget to update the UML (all new requirements).

TODOs - see Slack discussion.

## Meeting #6 - Mar 22, 2016
All here
Todo:
- UpdateChickenProfile - Robin will complete today
- Bidding - Satyen
- Mapview - Shahzeb
- Copout offline mode - Alex
    - Assume new user if trying to log in 
    - Already verified correct user is prioritized (focus on this)
    - Save stuff locally for offline mode? 
    - Save User locally? 
- Search refinement - Hailey
- Textbox view issues - Hailey
- Add/EditProfile blank fields - Hailey
- Update release planning - Hailey
- Spam add chicken button to get more chickens - Alex
- Tests - Shahzeb
- Simple mailbox - Alex
     - WOW - Advanced Settings - Shahzeb
    - User picture too similar to existing stuff

- Testing library Robotium & Espresso 

## Meeting #5 - Mar 15, 2016
All here

Notes:
- Top back arrow? Currently calling finish()
- Team index for elasticsearch
- List of bugs not personal

- Use just URI for images
- Offline behaviour till next week

Todo:
- Photo and location to elasticsearch - Alex
- Fix and complete Chickens 
	- UpdateProfile - Robin
	- Fix ItemViews - Shahzeb 
- Start bidding - Satyen
 	- MapView
- Start search  - Hailey
- Change primary color - Satyen
- Notifications - ?

- Add password
- Clucking chicken 

## Meeting #4 - Mar. 8, 2016

Attendance - Everyone

Look into how to do notifications built into android

Maybe don't launch nested intents

Might want to look at SDK or android support libraries for merge issue

Make the search bar more visible

Think about adding singletons but probably not for activities

## Meeting #3 - Feb. 2, 2016

elasticsearch - Alex

controllers - Shahzeb

models - Robin

UI - Satyen, Hailey, et al

Javadocs - Hailey

Notes:
- All attending
- AppCompat?? - default from Android Studio
- Models View update specific - Specific view list for each model
- Models update views - controller updates model - Look at observable pattern for slightly different implementation
- Javadocs - opening comments for each file, choose right methods for javadocs. Need to be understable by someone at the same skill level
- Follow release plan if possible
- Two search classes - fixed to controller and activity class
- Apparently offline to online stuff is what breaks stuff
- Try to get a test that completely covers use cases 
- Nexus 5 device for testing at completion
- Youtube slow in linux
- Android has unique ID methods which we can use

***

## Meeting #2 - Feb. 9, 2016  
Attendance: Robin, Satyen, Alex, Hailey  
###Notes:  
TA Approves Chicken Theme.  
Keep test within code. Provide link to the test file on the wiki.  
All tests must be unit tests, as done in lab 4.  
Comment which test cases are being tested in the test code.  
Reduce comments on StoryBoard and provide a realistic use scenario.  
Can add things such as UML and JavaDoc work into WorkFlow.  

###Things to do:  
* @Alex, reduction of storyboard comments + Realistic use storyboard. Persistent info.  
* @Others, Unit tests for all test, convention of formatting for use cases on the wiki. This entails:  
> 1. Making individual wiki pages for each group of use cases  
> 2. Formatting them - agreed formatting method is the same as Robin's 'Borrowing' use case  
> 3. For exceptions, follow Hailey's approach to formatting exceptions - show where they occur in basic flow.  
> 4. Keep testing code in the project itself, and provide a link to the Github page to view that code



***


## Meeting #1 - Feb. 2, 2016
Attendance: Robin, Satyen, Alex, Hailey, Shahzeb
###Things to do:
 - Set up wiki
 - Make tests

most of the marks are from docs, reqs, wiki
    these are usually 20% of the work
    80% is the app working

wiki requirements page for use cases

use case is example of someone using the app fulfilling the requirement

ex. app allows uploading photos:
    go through the steps a user takes to upload the photo

write test cases based on idea of what needs to be done

interface mockup:
    pictures of the views
    use drawing program
    every important screen that user will encounter w/ description

storyboard:
    transitions between views
    single image

glossary
    license
    doc all the sources
    use libraries :)

hardest part is intent testing
find good practices for android