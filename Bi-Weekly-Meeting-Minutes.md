* [Meeting 1 - October 02](#mactivision-meeting-1)
* [Meeting 2 - October 23](#mactivision-meeting-2)
* [Meeting 3 - November 05](#mactivision-meeting-3)
* [Meeting 4 - November 20](#mactivision-meeting-4)
* [Meeting 5 - December 04](#mactivision-meeting-5)
* [Meeting 6 - January 21](#mactivision-meeting-6)
* [Meeting 7 - February 04](#mactivision-meeting-7)
* [Meeting 8 - February 25](#mactivision-meeting-8)
* [Meeting 9 - March 11](#mactivision-meeting-9)
* [Meeting 10 - March 25](#mactivision-meeting-10)
***
### Mactivision Meeting 1

#### Meeting started on discord Friday October 2 at 2:30pm est.

Understand cognitive and motor abilities.
Reading textbooks.
Kinesiology and other studies
How do you  map what is happening in the game to an ability.
How to measure the abilities.

Learn about a domain (Kinesiology, etc.) you don’t know about to fulfill the request.

Analyse the data. Mini game designed to collect data.

Overview of different abilities types

Fine motor abilities, require perceive motor control. Moving finger slightly. Big arm movements are less precise. We will be working with fine motor abilities because of covid and controllers we will be using. There will be a series of cognitive components for a given task.
There are research already on how to capture cognitive abilities. Compare how we capture cognitive abilities with other methods used before. 

Measurements:
- Pressing any button when no stimulus appears
- Pressing no button when the stimulus appears
- Pressing the wrong button for a stimulus
- The absolute speed of pressing. (Difference between appearance time and response time).

Choice reaction time task. Procedural memory.

There is no play element to traditional ability tests.

Specifically looking for reaction in games.

Choice reaction game in Super Mario Party is “looking for love”.
Finger pressing (motor)
Selective/focused attention (cognitive)
Not getting distracted, inhibition (cognitive)

What is happening:
- Goal of the game
- Mechanic
- Score (Score is typed to how well they reacted to the stimuli)
- Duration

Look for the in between actions. What actions take place in between actions and what actions are not being taken.

Beginning workflow mental model:
1. Understanding the details and nuances of the abilities
2. Figure out how to isolate and measure this ability
3. Figure out which abilities are coupled with the one you’re trying to study
4. Figure out how to mitigate the effects of those abilities
5. Design a mini-game for the isolated ability

Putting a playful interface on top of the test / challenges.

Constraints on game design and development. Single player experience, has to be done in unity and has to be designed in modular way (same game even if controller changes). We can use the unity asset store, scripts and plugins.

Next steps. Identify the set of abilities we want to work with. Understand what they are and how they interact and how they will be tested. 

Go to industry and pre evaluate games. All testing are post facto. We want to make testing pre facto. Understand where the difficulty of a game comes from. Currently it’s all based on prior experience. Try to pin down these kind of experiences. Where do theses challenges come from. Is it one thing or multiple things. If the designer wants to implement a design they will know how the design will interact with the abilities.

We are creating a pre test.

Sasha is creating a new challenge type. They. has a hypothesis what the difficulty should be for those challenges. To do this you need to pre test the players before the real experiment to get an idea of where the player’s current ability level.

End got is to have the measurement framework the same between the two teams.

We will tend to find 5 abilities that will tied together initially. From those 5 abilities we’ll be able to create a wide range of games. Each mini game would try to focus on 1 of those abilities. 

Setup a time for the next meetings.

***

### Mactivision Meeting 2

#### Meeting started on discord Friday October 23 at 2:30pm est.

We will need to redo the requirements document as we work on the prototype and choose with abilities to work on.

Homework: Look at outside ability research to use as a model for our abilities to model.

Features (and non-features):
* Games should be short 30 secs
* On failure, game ends
* On success, game ends
* We want to see fatigue values
* No pause features
* No scores
* Very simple end game screen just to let the player know they completed the game

Players change behaviour when playing against players vs a computer AI.

If we had a games like stop and go traffic light
and you hit A on green light and B on red.
A user can always hit A and get 50%, but really they dont understand the game.

We need to know why the player is getting it wrong.

Have a que for mini games to have the player run through a games.

Testing pulling a pushing to git repo

Create System Context Filter

***

# Mactivision Meeting 3

* Meeting started on discord Thursday November 5 at 1:00pm est.
* Everyone attended.

## Before the meeting:

* Ask how many mini games should be described in the design document.
* Come up with a design for game 2.
* Make sure we are on the right track for game 1 and game 2 as to what abilities they are capturing.
* Ask for clarification on some of the terminology found in textbooks and online with regards to abilities. 

## General Discussion

* Explained to Sasha what we had done so far since last meeting. 
* She had not seen our prototype so we demo'd it for her. She liked what we had so far. Polish was at a good level.
* Sasha wanted to know what we were working on next so we could ask questions related to the next deliverable.
* We said that we will be finishing the design document and we like to ask questions related to that.
* We asked Sasha how many mini games we should design for the design document. She said that three would be a good number.
* We had already designed one for the prototype, informally, and brainstormed about game 2 before the meeting.
* Terminology: Token Change Detection (not direction) Type Change Detection, Token = green apple vs red apple Type = apple vs orange
* Terminology: Visual Perception = a grouping of different visual abilities

## Design Discussions for the Project

* Allow administrators of the battery to make slight changes to the objective of the game by passing variables to the mini games.
This would allow the mini games to very slightly when they have to be repeated in order to get a better measurement. 
* Could these same variables be used to increase or decrease the difficulty of the challenges over time?
* Most important decisions will be made about the back end rather than the mini games.
* Connect requirements document to implementation.
* Never tests should a remain a game, so keep graphics and audio things that are normal for a game.
* If we have a progress meter it has to be very subtle.
* Keep consistency between mini games. Use the same avatar.
* Define how we will we presenting data (scatter plots for button presses etc.)

### Game 1 Discussions:

* We want make the length of the dig variable.

### Game 2 Discussions:

* Steering
* Semantic Memory - Mapping of steering (what if up is down instead of up is down)

## For Next Meeting

* More clarification on steering ability with regards to game design 2 and abilities in general.
* Explain game design 3 and get feedback.
* Any other questions that come during the creation of the design document.

***

# Mactivision Meeting 4

Meeting took place on 2020-11-20 between 2:30 and 2:50 pm.

## Meeting Agenda
* Short meeting just to touch base and update Sasha on our progress.
* Explain the design of the new game designs (Feeder and Rockstar) included in the design document. Get the green light on new designs.
* Discuss next deliverable.
* Discuss changing meeting times.

## New Game Designs
* Talked about the Feeder game, which is intended to measure updating work memory. Supervisor thought it was a good idea but wanted to make sure we captured all the other abilities that may exist besides updating working memory.
* Talked about the Rockstar game, which is intended to measure divided attention. Supervisor approved, but also reminded us that multitasking was also an ability that is very much associated with divided attention.
 
## Prototype Discussion
* Talked about Prototype 2 due date.
* Talked about what we will deliver for Prototype 2. Explained that we would deliver three game prototypes similar to Prototype 1 and also implement that Battery which switches between games, the configuration file for the battery and the Data Manager which presents the data after the battery is complete.

## Discuss Meeting Times
* We discussed moving the meeting day up a week or back a week.
* It was decided that we would keep the meeting on the current schedule but make changes on a case by case basis depending on the timing of the deliverables.
* Discussed that the second meeting in December would probably need to be moved because of exams.

## For Next Meeting
* Set new meeting time depending on availability of team members during exams.
* If design document is marked go over what went well and what didn't. What changes need to be made, if any?

***
# Mactivision Meeting 5

Meeting took place on 2020-12-04 between 2:30 and 2:40.

## Meeting Agenda
* Prototype 2.
* Number of games should we create.
* Meeting Schedules for January.

## Prototype 2
* Discussed what would amount to 2/3 work done.
* We decided on 2/3 games a front end, back end and data presentation.

## Number of games
* Sasha is good with three, but double check with Instructor.

## Schedules
* Future meetings will be at 2:30pm on Thursdays every two weeks
* We can have ad-hoc meetings in between or reschedule as needed.
* No more meetings until next term.

# Next Meeting
* Show work done from prototype 2 and get feedback.

***

# Mactivision Meeting 6

Meeting took place on 2021-01-21 between 2:30 and 3:20.

## Meeting Agenda
* Recap last meeting.
* Discuss meeting times. 
* Demo our second game, Feeder.
* Get feedback from our demo to make changes to the game.
* Discuss the next deliverable (testing).
* Discuss the start screen, configuration and output data.

## Feeder Game Discussion
* By player testing with family members, we discovered that game instructions were not clear.
* The length of the game should be restricted by time because the player may only have a certain amount of time to play.
* Explore the possibility of changing between time limit vs number of food items to complete game.
* Object recognition as a sub category. A doughnut and a bagel. They are two objects that are different categories, but look similar.
* Measure the errors in the Feeder game where the user couldn't tell the difference between two similar items.
* 0 to 1 on a similarity on a matrix between different food types. Make up an arbitrary number between the characteristics between foods.
* Feature decomposition. The silhouette of the object. Who is that pokemon? Similar shape, similar colors, identifying features.
* If the delta of the choice time and event time is small the first reaction between the food types might be on shapes.
* Leverage that some of the foods that are already similar to test object recognition.
* Not required to put the similarity data inside the output because we can just refer to the similarity matrix.
* Put the similarity matrix in the design document.

## Start Screen
* Good that we can have multiple battery configurations to choose from.
* Configurations are good and easy to understand.
* Put more variables int he configurations.
* Good that we had a blank configuration generator.
* User details were unnecessary. Remove player name inputs.

## Testing
* Discuss player demo testing.
* Use Unity test runner.
* Swap with the other mini game project to do player testing?
* Edit mode tests, and play mode tests.
* Test did the asset load properly, did the player go out of bounds, etc.
* Hit run all tests in the editor to automate testing.

## Future Development
* Store battery configuration files on repo.
* Bonus: Create a method for pulling the configuration from a server rather than locally.
* Write better instructions.
* Fix switching between games. 

## For Next Meeting
* Should we scale back output presentation layer.
* More detail on game design number 3.
* Update on number of total games being developed.
* Get feedback on player instructions.
* Show proper switching between games.

***

# Mactivision Meeting 7

Meeting took place on 2021-02-04 between 2:30 and 2:50.

# Meeting Schedule
* Discuss course schedule
* Discuss stress testing
* Discuss user testing
* Discuss battery presentation 

# Schedule
* Discussed stress testing.
* Discussed next deliverable.

## Stress Testing
* Stress test game logic. Are there strategies that the player can do that break the recording.
* For feeder game, will a player get a better result with just hitting right all the time.
* Stress test players who are trying to break the intent of the game.
* Document what you want the player to do and how to prevent them from breaking intent.

## User Testing
* External testing questionnaire for games.
* Where the controls responsive and did they respond correctly.
* In previous years, game projects were playing the game like a program. They have a hard to explaining the play part of the game.
* Looking for feedback on the game elements. Did they get bored? Was it too long.

## Battery Presentation Discussion
* Game are preferable to presentation layer. 
* Scrap the presentation layer favor of more features elsewhere.
* Tag the ability we think we are measuring in the JSON file data.
* Easily change path to were the output path is.
* Multiple output files rather than one large file that would need to be broken up.

## Next Meeting
* Make sure build compiles to WebGL.
* See if we can run the build on the Scalability server.

***

# Mactivision Meeting 8

Meeting took place on 2021-02-25 between 2:30 and 3:10.

## Meeting Agenda
* Demonstrated new game, Rockstar
* Discussed Rockstar game design in terms of metrics
* Got access and access information to McMaster VM server for testing
* Discussed testable artifact, GitHub issue tracking, and gameplay testing
* Discussed strategies that could be exploited in the games

## Rockstar Design and Metrics
* The amount of feedback the player should get when an event needs attention
* Discussed visual & auditory signals; single notification vs constant signal
* Concluded that a single visual signal would be best; sound would be too much information
* Discussed more configurable settings

## McMaster VM server
* Will be used to test web implementation of the Battery
* Will report findings and any necessary extra functionality required

## External testing
* Testers' primary goal is to find bugs
* Because of the nature of the project, some issues found are not technical, but gameplay related
* May not be able to get valuable gameplay testing feedback

## Gameplay Strategy Exploits
* Discussed how the games can be exploited/if there is a dominant strategy
* Digger could be played using an auto-clicker
* For Feeder, what is the result when the player always feeds/always discards food?
* Assume that players play in good faith (not cheating, and trying their best)

## For Next Meeting
* Continue working on Rockstar
* Updates/fixes based off GitHub issue tracker
* Report testing on Mac VM server
* Should document rationale for game design decisions and configurable values

# Mactivision Meeting 9
Meeting took place on 2021-03-11 between 2:30 and 2:50pm.

## Meeting Agenda
* Discuss the bug reports from external testing phase and identify which bugs are priorities.
* Discuss getting the client and server scripts working for the g-scale server.
* Discuss priorities for next deliverable.

## Bug Reports
* Overall, the quality of the bug reports for the project were quite low.
* The students reporting bugs made suggestions as if the games in the project were actually games and not just disguised user tests, which is a good sign were are on the right track.
* Plan to address the issues from the bug report and manage them on Friday March 12.
* The most important bug is to fix the UI scaling when the game window is resized.
* Change the color of the hype bar to better let the user know which area they should stay in.
* Good documentation provided for the external testing phase for end users. Keep up to date as we add features.

## Server Issues
* Work on getting the client and server running on the gscale server.
* Get sudo access to the server 
* Open ports required to send data between server script and unity.
* Work on server script to support multiple users at the same time. 
* Create the session id for the user to uniquely identify them.
* Each player should have their own unique url to the game to help separate the data between multiple players.

## Next Meeting 
* Fix the start screen UI resize bug.
* Make more progress on Game 3
* Make server code more robust now that we have access to gscale server.
* Fix misc bugs found by students during external testing. 
* Update configuration guide / manual as we make updates.
* More stress testing will be done between both parties to be discussed at next meeting.

# Mactivision Meeting 10
Meeting took place on 2021-03-25 between 2:30 and 3:00.

## Meeting Agenda
* Discuss progress with final code push
* Discuss server implementation of player to config mapping
* Discuss any changes that need to be made for final push
* Discuss presentation and booth

## Progress
* Show the more up to date Rockstar game.
* Show crowd animation effects and configuration to disable and enable music and crowd.
* Show improved the feedback for vertical bars.
* Add instrument to player (mic or guitar)
* Improve fireworks effects.

## Server Implementation
* Each server will search one battery configuration
* Players will be given a url to the battery.
* The server can handle multiple users at once using tokens.
* Need to work on server documentation for final code push.

## Misc Changes for Final Push
* Make back and forth button for instructions.
* Better instructions for each game.
* Get tests working with newer builds.
* Add new tests for server and Rockstar game.
* Update SRS and Design Doc.
* Update documentation for server, configuration and a general how to.
* General code clean up.

## Explain how Testers will use Battery
* Participates are given a url and can participate or not.
* We don't have to connect the user to the battery results.
* Server will run with one battery configuration.
* A new configuration will require a server restart.
* The same url can be used for the new battery.

## Player Error Handling
* Keep debug info for final build, players can send this information to the testers to provide feedback if something is broken on the player's end or the tester's (server, configuration, game etc.)
* If the game crashes or fails just get the player to restart the game. The data might end up half complete but the testers will purge that data when collecting all results for analyses.

## Next
* Code Complete March 30
* Video April 1
* Final Video April 5th

