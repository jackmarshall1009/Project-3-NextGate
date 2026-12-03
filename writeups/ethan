# Individual Writeup — Ethan

## What changed from the spec, and why?
The biggest change was splitting the app into two menus, one for officers and one for passengers, which also meant Main needed two command handlers instead of one. 
We also moved from the officer choosing who gets rescreened to a random chance, since that felt more like a real checkpoint. On my side, SecurityView changed a lot. 
My first draft didn't line up with the methods Main was actually calling, so I had to add readLane, showConfirmation, showError, and showStats and change the signatures of showLine and showPosition. 
The Scanner also ended up being created in Main and passed into the view, which turned out to make testing way easier.


## What does "separation of concerns" mean to me now?
Around Week 10 I thought of it as "the model holds data, the view prints it." 
Now I think of it more as every rule living in the one class that's responsible for it. 
The blank name check is a good example. It started in readText in the view, but it really belongs in checkIn, 
because that's where the rule about what counts as a valid passenger lives. 
If the check is in the model, it works no matter what view is in front of it.


## Where did keeping the model and view apart pay off?
First, when we added the second attempt feature in D4, SecurityView didn't change at all. The new behavior lived in SecuritySystem and Queue, and Main just passed a new message through showConfirmation. 
Second, testing. QueueTest and SecuritySystemTest never touch a menu, and because the view takes a Scanner, I could fake typed input in SecurityViewTest and MainTest instead of typing it myself.

## What did adding the D4 feature reveal about our design — and what would I draw differently if I started over?
It showed that Main depends on the exact String "SCREENING_ATTEMPT_2" to decide which message to print. 
If someone renamed that status, nothing would error, the message would just be wrong. It also showed that every lane is 
hardcoded into three separate if/else chains (getQueue, currentPassenger, and setCurrent), so adding a lane means editing all three. 
If I started over, I'd design the Queue as a deque from the start, give SecuritySystem a method like isSecondAttempt(), and store the lanes in an array so a new lane is just one more spot.


## Where did MVC feel like overhead, and how did I handle it?
Main had to shuttle a lot of data back and forth. showAllLines calls currentPassenger and getLine once per lane just to hand it to the view. 
We kept that in one helper so it didn't clutter the command handlers. The other overhead was coordination. 
Since I wrote the view and teammates wrote the controller, our method names didn't match at first. We fixed it by sharing the current files and matching the view to what Main expected.


## How did my approach to GenAI shift across the three projects?
In Project 1, I mostly had AI give me brainstorming ideas and explaining code to me,
line by line so I could present it. In Project 2, I started pushing back, especially when the tests it 
wrote were things I did not understand. 
In Project 3, I gave it our real files and the rubric before asking for anything, worked one class or 
test file at a time, and ran everything in Eclipse myself. The biggest lesson was that AI only knows 
the files you give it. When my teammates changed SecuritySystem and Main, every test had to be rewritten 
against the new versions, so I learned to always upload the latest code first.
