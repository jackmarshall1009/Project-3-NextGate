# Individual Writeup — Tiffany

## What changed from the spec, and why?

One of the biggest differences between our original spec and final implementation was how we handled passenger screening. Originally, we planned to use a single callNext() method that prioritized the rescreen line, followed by the priority and standard lines. However, we realized that this defeated the purpose of having a priority line since passengers would always be selected in the same order. We eventually changed the design to give each lane its own "now screening" spot, allowing officers to choose which passenger to screen. This also made our simulation closer to how an actual airport security system might operate, with multiple officers and screening machines.

We also introduced separate menus for passengers and officers and added a rescreen process that was not part of our original plan. When a passenger fails their first screening, they are given another opportunity before being moved to the rescreen line. Implementing this required expanding our Queue functionality to support adding passengers to the front of a line. These changes came from recognizing limitations in our initial design as we started considering how the system would actually be used.

## What does "separation of concerns" mean to me now?

Previously, I thought of separation of concerns mostly as dividing data and display functionality between the Model and View. After working on this project, I see it more as deciding where the actual rules of a program should live. The Model should be responsible for determining what happens, while the View is responsible for communicating information to the user. The Controller acts as the connection between them. Keeping these responsibilities distinct means that the underlying logic does not depend on how the program is displayed or interacted with.

## Where did keeping the model and view apart pay off?

The biggest benefit was how easily we could implement the rescreen feature without changing much of the user interface. Most of the new functionality was handled entirely within the Model, with only a small adjustment to the Controller to communicate the result. This showed me that keeping the logic separate makes adding features much less disruptive. It also made testing easier because we could test the Model's functionality independently without having to run the entire interface.

## What did adding the D4 feature reveal about our design — and what would I draw differently if I started over?

Overall, our original structure was flexible enough to accommodate the new feature without requiring major changes. However, it also exposed some weaknesses that were not obvious at first. For example, our Controller depended on a specific string to determine which message should be displayed. This created an unnecessary dependency because changing that string elsewhere could break the connection. If I were redesigning the project, I would use a more structured approach to communicate these results instead of relying on matching strings. I would also account for the need to insert entries at the front of a Queue earlier in the design process rather than adding that functionality only when it became necessary.

## Where did MVC feel like overhead, and how did I handle it?

Although MVC helped organize our code, it sometimes introduced extra steps for relatively simple operations. For example, displaying the current passenger and waiting line for all three lanes required repeatedly calling the same methods from Main. Rather than continuing to repeat this code, we created a helper method to handle the process. Another issue was managing user input. Initially, we had a Scanner in the View, but the Controller also needed one. We eventually kept a single Scanner in Main and passed it into the View through its constructor. These situations showed me that separating responsibilities does not mean avoiding shared resources or creating unnecessary duplication.

## How did my approach to GenAI shift across the three projects?

My use of GenAI became much more intentional over the course of the three projects. During Blackjack, we were already familiar with the logic and had a fairly straightforward implementation, so we mainly used AI for smaller tasks, such as implementing a stretch goal involving coach combinations and resolving a repository issue.

During the second project, we initially relied mostly on our own implementation. While this gave us more direct control over the code, we ended up spending considerable time fixing bugs and restructuring inefficient solutions. Looking back, we could have benefited from involving AI earlier to review our approach before committing to it.

By the time we started Next Gate, we had learned from that experience and began incorporating AI into the planning and design stages instead of treating it mainly as a troubleshooting tool. We used it to organize our initial ideas, review test coverage, and help implement features. One particularly useful suggestion was to keep the Scanner in the Controller and pass it to the View through the constructor. This was something we had not initially considered, but it made our implementation simpler. Overall, I learned that AI is most useful when it is involved throughout development as a way to evaluate ideas and consider alternative approaches, rather than only being used when something goes wrong.