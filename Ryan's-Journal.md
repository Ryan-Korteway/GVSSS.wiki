
worked on launch image briefly for 5 minutes, 10:20 to 10:25 pm on 1-10-17

--------------------------------------------------------------
Git bootcamp: 1-11-17 about an hour. Screenshot/copy-paste of terminal window throughout the exercises:

Git boot camp answers

Scavenger hunt exercise 
Q1 What files existed as of commit 4b40046 (Adding aliases)? Hint: use the checkout command.
first command, git checkout 4b40046
second command: ls to show the files in the folder
results:
baz.c		cat.c		dog.c		foo.c		goat.c		names.txt

Q2 Which commit introduced the line bahhhhh into goat.c? Who wrote that line? Hint: look at the mystery commits!
command: git blame goat.c
result: 4a2e1f2b (Kenny Yu 2013-09-14 15:17:35 -0400 2) bahhhhh

Q3 Make sure you're on master (git checkout master). Which commit removed the file foo.c?

mystery3?

merging exercise, incomplete due to technical nonissue?
git merge origin/merge-excercise
merge: origin/merge-excercise - not something we can merge


final output
$ git lg
* 916957a - (HEAD -> pull-request, origin/pull-request, origin/master, origin/HEAD, master) Revert "Adding aliases" (9 minutes ago) <Ryan Korteway>
* b6ac207 - added more dog noises to dog.c (22 minutes ago) <Ryan Korteway>
* 921723b - added simpsons (27 minutes ago) <Ryan Korteway>
* 64454d7 - added cheese (30 minutes ago) <Ryan Korteway>
* 032b4cb - added info.csv (3 years, 3 months ago) <Kenny Yu>
* 21c2ab9 - update README to point to hcs wiki (3 years, 3 months ago) <Kenny Yu>
* 701962d - Update README.md (3 years, 3 months ago) <Kenny Yu>
* cb20ea9 - Initial commit (3 years, 3 months ago) <Kenny Yu>
* c98ac8b - mystery4 (3 years, 4 months ago) <Kenny Yu>
* 4a2e1f2 - mystery3 (3 years, 4 months ago) <Kenny Yu>
* ea23a14 - mystery2 (3 years, 4 months ago) <Kenny Yu>
* 06aae4b - mystery1 (3 years, 4 months ago) <Kenny Yu>
| * b26d6aa - (origin/merge-exercise) added squirtle's family (3 years, 3 months ago) <Kenny Yu>
| * ead6bf6 - added bulbasaur's family (3 years, 3 months ago) <Kenny Yu>
| * 4bcd101 - added charmander's family (3 years, 3 months ago) <Kenny Yu>
| * 2957f3e - Adding pokemon to dog.c (3 years, 4 months ago) <Kenny Yu>
|/  
* 4b40046 - Adding aliases (3 years, 4 months ago) <Kenny Yu>
* ca9321f - Added names.txt (3 years, 4 months ago) <Kenny Yu>
* d068c7d - Removed bar.c (3 years, 4 months ago) <Kenny Yu>
* f6f7928 - Add kitty to cat.c (3 years, 4 months ago) <Kenny Yu>
* e1ebe64 - Added cat (3 years, 4 months ago) <Kenny Yu>
* 657231d - Added dog (3 years, 4 months ago) <Kenny Yu>
* 8ad8411 - Added goat (3 years, 4 months ago) <Kenny Yu>
* 259aae7 - Added baz (3 years, 4 months ago) <Kenny Yu>
* e17d953 - Added lines to bar and foo (3 years, 4 months ago) <Kenny Yu>
* 3461acf - Initial commit (3 years, 4 months ago) <Kenny Yu>

--------------
1-14-17 1:30 pm to 2:45 pm

Did online research and brainstorming in terms of how to implement the app and how to lay out the features/components necessary for said features throughout the app in the UI.

--------------
1-15-17 1:05 pm to 3:28 pm

Did online research and followed along to a google coding tutorial to try and integrate a google sign in button into the sample app to allow for signing in via google to our final project code. Code/sample app worked once most of the way and then never again, currently cannot tell if this is due to bad sample code copy/paste or something being difficult with the emulator itself. While the button itself was not successful, the use of firebase to authenticate people through an email address and a password that they themselves set up should still be viable with the proper amount of research into the firebase API and documents and learning how to tie code and UI elements together properly.
 
--------------
1-15-17 4:45 pm to 6:10 pm

Additional coding, debugging, and research to attempt getting the sign in with google sign in to work in his sample app. Cannot determine if the issue is with Firebase or his/the demo code.

--------------
1-16-17 3:00 pm to 3:30 pm

Trouble shooted with Professor Engelsma about the inability of my test app to sign us in. got things fixed, when in doubt, redownload the google plist file.

--------------
1-16-17 5:10 pm to 5:40 pm 

Made comments on most of the issues for the different steps of our app and how to implement them or how the implementation of different features/principles could potentially work out.

--------------
1-17-17 7:45 pm to 7:55 pm 

Made a pair of comments on some issues and did some research as to how to do firebase email address and password based account set ups and log ins

---------------
1-21-17 2:37 pm to 2:54 pm

Started looking over an IOS firebase tutorial to teach how to sign in via email and use the real time database to 
save and share data between firebase and a users device. Will begin completing said tutorial at some point in the near future.

----------------

1-22-17 6:47 pm to 8 pm and 8:40 pm to 9:25 pm

Worked through a google code labs tutorial to learn about firebase sign in via email and firebase database saving/creating. Its going to need some picking apart though to figure out how to keep it at one database entry per user for profiles, updating entries for location information updates etc.

----------------- 

1 - 25 - 17 7 pm to 8:30 pm

Researched firebase functions and features to improve our apps functionality and back end features and tracking.

-----------------

1 -27/28 - 17 7 pm to 12:10 am 

worked on implementing the sign in and sign up methods in a new project of my own and attempted to begin database filing and updating calls. only attempted because I did not get that far due to UI issues causing my app to crash inexplicably. 

------------------

1-28-17 11 am to 1:35 pm 

meeting, documents and presentation preps and research

--------------

1:45 pm to 2:20 pm 1-28-17, 

additional research into notifications and messages before deciding on making something ourselves from scratch and writing up the tutorials "how it works" section of the app.

--------------

1- 28-17 2:40 pm to 3:15 pm, 

worked on the database schema and discussing its contents with my partners.

--------------

1-29-17 12:45 pm to 3:10 pm, 3:30 pm to 6:30 pm

Worked on integrating firebase into the existing UI and testing the creation of both rider and driver accounts and their various fields within the database.

--------------

2 - 1 - 17 1:00 pm to 1:55 pm.

Group meeting in the peer collaboration space.

-----

2 - 2 - 17 2:45 pm to 3:00 pm.

quick online researching of various swift and firebase functions to implement the messaging between users functionality we need in our app.

--------

2 - 5 - 17 2:32 pm to 6:32 pm

Working on the pop up messaging that will be used to allow user to communicate with each other. Also tied into this work was the necessary set up of calls to and from the firebase back end to implement the responses of acceptances and refusals of trip offers. Also fixed a small bug that resulted in different operators ! and ? resulting in different paths and assignments.

-------------------

2 - 8 - 17, 6:00 pm to 7:00 pm and 8:30 pm to 8:45 pm

Group meeting discussing what to do during the remainder of the sprint and discussing our various techniques and options for implementing the features we wish to use in our project. The second time of 15 minutes was me doing a brief bit of research as to what I had decided to work on over the weekend while the UI gets finalized more completely.

---------------------

2 - 12 - 17, 3:20 pm to 6:00 pm, 6:15 to 6:30 pm, 7:10 pm to 8:30 pm, 9:00 to 9:20 pm, 10:10 to 10:25 pm

working on auto populating and removing of drivers into the active drivers section of the database to be used for ride queries and rider-driver pairings, worked on the actual coding of rider/driver automatic pairings, not finished but I believe I have a good start made, just need to understand why the length of the array is not being updated despite items seemingly being added to the array properly.

--------------------------------------------------------------
BACK TRACK SESSION AS I FILL IN MEETINGS THAT I DIDN'T TAKE INTO ACCOUNT AT THE TIME!!!
--------------------------------------------------------------
1 - 12 - 17 12 pm to 1:30 pm

First group meeting for an hour and a half, discussing prospectus requirements and some of the initial ideas and problems we will face during the creation of the app

--------------------------------------------------------------

1 - 16 - 17 11 am to 12 pm

1 hour spent with michael at the mary idema pew library reviewing what i had studied in xcode/swift over the weekend on my own.

--------------------------------------------------------------

1 - 20 - 17 3:00 pm to 4:00 pm 

online group meeting to discuss various aspects of the project and to report as to how we all were doing on our respective tasks.

--------------------------------------------------------------

1 - 23 - 17 4 pm to 5 pm

meeting with the group in the Math Peer Collaboration space, discussing the connections and layout between the UI and firebase.

--------------------------------------------------------------

1 - 26 - 17 1 pm to 2 pm 

group meeting to discuss user log ins/registrations and how to handle the rider/driver data sets in firebase 

--------------------------------------------------------------

1 - 30 - 17 3 pm to 4 pm

working as a group on the feasibility report/presentation in the Mathematics peer collaboration space.

--------------------------------------------------------------

END OF BACKTRACK MODE, I SWEAR I ATTENDED ALL OF THESE MEETINGS, I JUST DIDN'T CONSIDER THEM AS "TIME SPENT ON THE PROJECT" AT THE TIME.

--------------------------------------------------------------

2 - 13 - 17 3:00 pm to 5:00 pm

Meeting with teammates and professor engelsma to discuss the app and how to go about implementing certain features of the app and a discussion of new features we could add to the app.

--------------------------------------------------------------

2 - 13 - 17 9 pm to 10 pm

researched notifications and how to generate/handle them so as to use them for inter-user communications.

--------------------------------------------------------------

2 - 14 - 17 7:50 to 9:50 pm

made a pro con list comparing different notification and messaging methods between drivers and the riders requesting rides from them. As a result, I also researched the difference between local and push notifications.

--------------------------------------------------------------
 
2 - 17/18 - 17

2:20 pm to 3 pm, 5:55 pm to 6:05 pm, 8:10 pm to 8:50 pm, 9:00 pm to 9:10 pm, 9:48 pm to 11:25 pm, 11:35 pm to 12:12 am

Work consisted of starting/working on the sprint 1 presentation, sprint 1 report document, and playing around with the database schema and playing around with notifications and messaging between the potential users about ride requests.

--------------------------------------------------------------
 
2 - 18 - 17

10:30 am to 10:40 am and 11:45 am to 2:25 pm

work consisted of brainstorming about how to implement the automatic pairing of drivers and riders and implementing the proper firebase logic and calls into the new UI which involve KGFloatingDrawers.

--------------------------------------------------------------

2 - 19 - 17

12:35 pm to 12:55 pm 

researching and touching up the code. 

1:10 pm to 2:55 pm, 3:05 pm to 4:25 pm, 

further researching, code touching, up as well as cleaning up the report and presentation as well.

--------------------------------------------------------------

2-22-17 9 am to 9:45 am

met with Dr. Engelsma to discuss how to better enable for the pairing of riders and drivers.

10:15 to 10:30 am

slight research and brainstorming on how to implement what was discussed in the meeting.

--------------------------------------------------------------

2-23-17 1:00 pm to 3:15 pm

Meeting with small business lawyer and discussing as a group how to go about asking for rides and also discussing different parts of the ui and how to manage things in firebase.

8:20 pm to 11:25 pm

investigated how to integrate firebase into a table view controller and how to add and delete items from said list in app and in firebase as well.

--------------------------------------------------------------

2-24-17 12:45 to 12:55 

research and experimentation with an online tutorial to learn about how table views can be filled with firebase information.

10:26 to 10:31 pm

GVBandwagon protocol and structure definitions.

--------------------------------------------------------------

2-25-17 11:15 am to 1:25 pm

1:45 pm to 2:20 pm

playing with the notification center and its customizable actions as well as starting to integrate the observers and their setup/teardown and various necessary bits of supporting logic in my app delegate.

--------------------------------------------------------------

2-26-17 4:20 pm to 5:20 pm 

further working on the delegates, observers, and local notifications with customized actions. As well as informing my partners as to what I had done and learned over the weekend.

--------------------------------------------------------------

2-27-17 

3 pm to 4:45 talking with nick and Dr Engelsma about the research I have done and on the side projects I have used to learn. 

9:10 pm to 9:25 pm, 9:35 pm to 10:35 pm Started to implement in my project what Engelsma, Nick, and I had discussed earlier on in the day. Including making a child of KGFloatingDrawers and using it to trigger a function in the center view controller if it was also a view controller with the function I wanted to call in it.  

Part of the time was also spent entering this journal update.

--------------------------------------------------------------

3-1-17

3 pm to 5:30 pm talked with Nick, Mike, and Dr. Engelsma about the app, where we stand now, and how to get our respective code bases back into sync so that we can work together to each work on a portion of the app over the break and the rest of the sprint.

--------------------------------------------------------------

3 - 6 - 17 

12:55 pm to 2:40 pm, 4:35 pm to 4:55 pm, 5 pm to 5:30 pm

Fixing my copy of the code, playing around with the local notifications and how to store and retrieve data within the notification to be used later within the custom actions being run, preparing the observers in App Delegate
for the change to everything being in a KGDrawer. 

--------------------------------------------------------------

3 - 7 - 17 6 pm to 8:40 pm

working on the observers and protocols and how they will interact with the other view controllers within the app.

--------------------------------------------------------------

3 - 8 - 17 11:30 am to 11:45 am, 12:10 pm to 1:35 pm, 1:45 pm to 1:55 pm, 2:25 pm to 2:55 pm. (2 hr and 20 mins by my math)

integrating local notifications and the observers into the latest version of the UI that nick posted the night before. Testing still needs to be done and my observers/switch statements may be a bit notification happy at the moment so they may need a touch more refinement at the moment. Also did brainstorming/refining on how to trigger the "end of the ride" and/or "ride cancelled" logic into the app so that riders/drivers can end the ride at any time and either be free of the commitment or be at the end of the ride and then able to rate the other person involved and pay them/ask for payment.

--------------------------------------------------------------

3 - 10 - 17 12:45 pm to 1:30 pm

Cleaning house after improperly using NSDictionaries and testing out using custom colors and researching how to use custom pin icons on our map view.

--------------------------------------------------------------

3 - 13 - 17 9:30 pm to 10:05 pm
researched map markers and custom pins.

--------------------------------------------------------------

3-14-17 10:30 am - 11:20 am
polishing up app delegate to prepare for the observers and the pins and everything else.

--------------------------------------------------------------

3 - 14 - 17 10:30 pm to 11:45 pm
fixing observer issues and learning about timers for the next portion of the project.

--------------------------------------------------------------

3-15-17 2:20pm to 7:20pm
fixing various bugs in the process and attempting to prepare the app for the second sprint deadline release.

--------------------------------------------------------------

3-17-17 3:30 pm to 7:25 pm (3 hrs 55 mins)
worked on the observers and the redirections to register for the app etc. and the custom location tracking.

--------------------------------------------------------------

3-18 -17 12:30 pm to 4:35 pm, 5:20 pm to 8:20 pm, 8:55 pm to 10:35 pm, 11:05 pm to 12:15 (4 hrs 5 mins + 3 hours + 1 hr 40 mins + 1 hr 10 mins. = 9 hr 55 mins)

working on the observer paths for the realtime pins and various functions to allow for riders and drivers to request/offer each other rides. And fixing the mother of all view controller conflicts, 3+ different functions wanting to be interwoven line by line with each other.

--------------------------------------------------------------

3-19-17 11:20 am to 4:55 pm, 5:05 pm to 7:15 pm (5 hr 35 mins + 2 hr 10 mins = 7 hr 45 mins)

large amounts of realtime pin work for observing lat/long changes and allowing for requests and accepts in the app. Also worked on the reports and slideshows needed for the end of the sprint.

--------------------------------------------------------------

3-23-17 30 mins.
12 pm to 12:30 pm meeting as a group to discuss what to do next/have done before the end of sprint 3/release.
(times are an estimate, didn't keep well enough track of my times this day)

--------------------------------------------------------------

3 - 24/25 -17 2 hr 45 mins 
3:00 pm to 5:15 pm talking about what still needs to be worked on and did a few practice tests with Nick.

11:05 pm to 12:35 am working on a proof of concept to see if we could properly use table view controllers to have riders select the paths they want to go down to pull up the data they want.

--------------------------------------------------------------
3-25-17 2hrs
6:05 pm - 8:05 pm working on history page, active ride details page, being able to pull down the rider or drivers ratings when they open the menu panel.

--------------------------------------------------------------

3-26-17 3pm to 6:45 pm work. 10:45 pm to 11:50 pm 4 hr and 50 mins
working on firebase issues and implementing various functions

--------------------------------------------------------------

3-27-17 2:45 pm to 6:15 pm 3 hrs and 30 mins 
working as a group to return functionality to our realtime pins and making the informational windows dynamic

--------------------------------------------------------------

3-29-17 2:15 to 3:30 pm 1 hr 15 mins 
working on fixing an issue we see and refer to as Pin Jumping and making sure that data recycling does not introduce incorrect information to our system.

--------------------------------------------------------------

3-30-17 10:45 am to 11:20 am 35 mins here
implementing the active ratings and ride numbers. 12:45 pm starting to research google maps reset.

--------------------------------------------------------------

4-1-17	11:41 am -> 3:41 pm, 4:13 pm to 6:18 pm 6 hrs 5 minutes here
working on the history pages, history saving, and custom information window/pin actions.

--------------------------------------------------------------

Another mass update, my time math as follows, 4 hr 50 + 3 hr 30 + 1 hr 15 + 35 + 6 hrs 5 mins = 14 hrs + 2 hrs 5 mins = 16 hrs 5 mins being added to 114 hrs and 15 mins

--------------------------------------------------------------

4-5-17 3-4:50 pm 1 hr, 50 mins

talking with the guys and with engelsma about the app.

--------------------------------------------------------------

4-6-17 12:05 pm to 12:45 pm 40 mins.

fixing the ride requests and driver map loading. and changing Duration to date within our custom structure to help with the creation of scheduled rides.

--------------------------------------------------------------

4-7-17 2:50 pm to 5:25 pm 2 hr 35 minutes. <<<

testing and fixing various bugs.

--------------------------------------------------------------

4-9-17 11:00 am to 12:30 pm, 1:15 pm to 4:25 pm 4 hrs and 40 minutes

collaborative work to begin implementing scheduled/future rides and the setting up of firebase for said set ups.

--------------------------------------------------------------

4-13-17 10:25 am to 10:55 am 30 minutes

fixing/finished implementing local notifications.

--------------------------------------------------------------

4-24-17 5 pm to 5:30pm 30 minutes.

getting my code ready to run for the video app video recording that later was unneeded.

--------------------------------------------------------------

current running total of time (rough estimate): 141 hours and 05 minutes