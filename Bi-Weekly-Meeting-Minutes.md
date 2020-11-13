* [Meeting 1 - October 02](#mactivision-meeting-1)
* [Meeting 2 - October 23](#mactivision-meeting-2)
* [Meeting 3 - November 05](#mactivision-meeting-3)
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
