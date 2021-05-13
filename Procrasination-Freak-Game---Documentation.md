View [Procrastination Freak Official Website](https://htmlpreview.github.io/?https://github.com/griffinxzh/PF-microsite/blob/main/PF.html)<br/>
This is the full documentation of the developing process of the independent game Procrastination Freak. The documentation is written chronologically.


----------
 ## Week 0
Before 2021 Spring, the idea of "making a game about procrastination" was brought up by a group of 4. Inspired by the indie game [Me & Myself](https://store.steampowered.com/app/1207010/Me_and_myself/), we found it's interesting to have a body and a soul and make them respectively interact with the outer world in different ways. This is how "procrastination" works, for example, your soul is thinking about finishing the assignment but you body just can't help browsing through social media. 
Eventually, I was the only one left and I continued this project all by myself. 

----------
 ## Week 1
### ➢ Inspiration
The initial game idea is inspired by [the video "high ping life"](https://www.youtube.com/watch?v=yY_sZf7Z20o). The video describes the situation that online game players are familiar with, which is, when the internet connection is unstable, whatever the player does in the game would be delayed.

Start from there, the creator brainstormed on the concept of "procrastinate". We are all procrastinators somehow, no matter we are ordinary people or celebrities. [TED Talk: Inside the mind of a master of procrastinator - by Tim Urban](https://www.ted.com/talks/tim_urban_inside_the_mind_of_a_master_procrastinator/transcript#t-831785) is a great reference. As an indie game designer, we thought it might be interesting to make a game based on "procrastination". 

### ➢ Design Precedents
[Me & Myself](https://store.steampowered.com/app/1207010/Me_and_myself/)<br/>
![Me&myself](https://cdn.cloudflare.steamstatic.com/steam/apps/1207010/header.jpg?t=1578273686)<br/>
Lily, a little girl who lost her parents in a car accident, lives in a big empty house. She really wants to have a friend with whom she could pass the tough time. One day, she finally gets a friend, from the mirror...

### ➢ Game Structure (1)
In the beginning, the game scene was like this.
![originalVer](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/original.png?raw=true)
In the first prototype, the game is like a 2D platformer. In this version, the game scene is like a maze and the main character in the game would be distracted. There were 2 characters in the scene, the real character and its shadow(soul), the player controls the shadow to move to the destination while avoiding the distraction items(game console), and the real character would repeat the trace of the shadow's movement. If the real character get close to the game consoles, he would be attracted and attached to it and cannot move for a while. The winning condition is letting the real character reaching the destination within a certain amount of time. 
![force](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/force_.png?raw=true)<br/>
There are other detailed ideas for the distraction items, like the image displayed above, when player comes closer to the item, the "attracting force" is relatively stronger.<br/>
![old flow](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/old%20flow.png?raw=true)<br/>
Also, as for the original game structure/storyline, it was like a fantasy or an adventure of a different world. There were 2 worlds: the daily life and the different dimension, and the game process was, if the player failed to meet the goal(walk to the destination of the maze) in the daily routine, he would be sent to a different dimension where he had to face some other challenges, he has to pass those challenges in order to go back to his daily life, thus win the whole game.
However as the iteration goes on, more problems are revealed. The game structure sounds like rewarding procrastination, which seems contrary to the ultimate goal of the game - make players stop procrastinating in their real lives. Soon later this idea was abandoned.


----------
 ## Week 2
### ➢ Peer Feedback
At this point, the old thoughts didn't work, and the project is stuck. I made a big decision to start over. After discussing with my classmates, I got some valuable feedback:
- The obstacle in the game mechanism is [distractions], what is important is to define HOW HARD to avoid the distractions.
- The project needs a stronger way to convey the message “procrastination is bad”, the current one is functional but not strong enough (For example you wasted how much time on something unnecessary).

### ➢ More Design Precedents
The brainstorming paused. I tried to seek inspiration from more design precedents.<br/>
_1. [Please knock on my door](https://www.youtube.com/watch?v=KEA9vtenl3I)<br/>_
![PKoMD](https://cdn.akamai.steamstatic.com/steam/apps/613450/capsule_616x353.jpg?t=1567704497)
![PKoMD](https://img.yxbao.com/game/201706/20/c26f20db3e.jpg)<br/>
A storytelling indie game that shows the collapse and the redemption of a person who suffers depression.
#### Analysis (What can be learned from it):
- The way how the story is told, started from the interior scene, driven by interaction
- The character can interact with the environment, and the interaction changes along with the emotion/mood
- The low-poly art style and the top-down view

_2. [Unheard](https://www.youtube.com/watch?v=QzA3apRSHww)<br/>_
![Unheard](https://cdn.cloudflare.steamstatic.com/steam/apps/942970/extras/en_2.jpg?t=1617332858)
![Unheard2](https://assets2.rockpapershotgun.com/unheard_Y4jD7KC.jpg/BROK/resize/880%3E/format/jpg/quality/80/unheard_Y4jD7KC.jpg)<br/>
Non-linear storytelling detective game, puzzle game, the clues are in the recorded conversation.
#### Analysis/ what can be learned from it：
- art style & UI, the top-down
- This one is not heavy on in-game interaction (could be a way to avoid too much
technical stuff)

### ➢ Key Design Questions
By analyzing design precedents and brainstorming, I figured out the key design questions:
* What would be the perfect metaphor for procrastination? How to playfully embody the concept of Procrastination? In what small way can the essence of procrastination be captured and put into the game?<br/>
_In other words, the problem of the [previous demo](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation#-game-structure-1) is: the game mechanism was supposed to convey the unique idea of "procrastination", but it didn't. The "be absorbed to something" mechanism could be a fit to many other themes(for example, a spaceship gets absorbed into a black hole), thus it was dull._
* What part of procrastination should be embedded in the game? What shouldn't? Should the reason for procrastination be explained in the game or not? In what way?


----------

 ## Week 3
All previous demos were abandoned and the project was restarted.
### ➢ Key Elements
* Capture "procrastination" in a SMALL way。
* Convey the emotion. Convey the idea "don't procrastinate" in an ABSURD AND HUMOROUS way.
### ➢ General Idea
* To lure the player into making wrong decisions(trap). In real-life scenes, people make small UNCONSCIOUS decisions to procrastinate.
* Make things CONTRARY TO COMMON SENSE. [Cat Mario](https://www.youtube.com/results?search_query=cat+mario) is a good reference.<br/>
![sketch1](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/sketch1.jpg?raw=true)<br/>

To answer the design questions from last week, "What part of procrastination should be embedded in the game? What shouldn't? Should the reason for procrastination be explained in the game or not? In what way?", the answer is, emphasizes the procrastinator's behavior instead of the psychology.

----------
 ## Week 4
### ➢ More Design Precedents
_3. [Florence](https://www.youtube.com/watch?v=qYU-7Y_vM9s&t=105s)<br/>_
![Florence](https://upload.wikimedia.org/wikipedia/en/e/e6/Florence_Preview_Image.jpg)![Florence2](https://gdconf.com/sites/default/files/florence.jpg)<br/>
#### Analysis/what can be learned：
Florence is more like an interactive storybook than a game. In Florence, there's no win or lose, whatever the player does won't change the ending of the story. However, it still offers a great immersive experience even it's a mobile-based app instead of VR. What is intriguing is the INTERACTION itself, the way how players are guided through the story, as well as the EMOTION the story conveys.

_4. [Try not to Fart](https://www.youtube.com/watch?v=hrdQCcFUb10&t=326s)_<br/>
![fart](https://www.honestgamers.com/images/assets/58/T/40754/1.jpg)<br/>
It's an Xbox game. The interaction is fun, players have to press and hold multiple buttons on the controller to "not fart", which is a humorous and apt metaphor. 

_5. [Incredible Crisis](https://www.youtube.com/watch?v=2CjJgJFUa-A&t=1511s)_<br/>
![IC](https://lh3.googleusercontent.com/proxy/KbrFZJEzIHu2mxCTMWByEc35uhfT_4GBjVMN7MTH7ahoOIi4K_SB1zx9LJ7tdgoDybB7F-He6vYIt5c2CFs6-MPWp8Tvt29wtQ)
![IC2](https://gamefabrique.com/storage/screenshots/ps/incredible-crisis-03.png)<br/>
A bunch of mini-games tells the story of the crazy life of an ordinary person. The game is level-based. 


### ➢ General Storyline
![flow](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/flow.png?raw=true)


----------
 ## Week 5
### ➢ Level Design
(some level design brainstorming sketches)
![brainstorming](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/brainstorming.jpg?raw=true)

### ➢ Design Questions
[The storyline](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation#-general-storyline) indicates that the player would live the normal daily life loop if he/she doesn't procrastinate (similar as [every day the same dream](https://www.youtube.com/watch?v=5L_pThrg3lw), in which the player should do something different to break the loop).
But, What will happen if the player procrastinates? Enter into another dimension? But what is next?


The game structure of [Incredible Crisis](https://www.youtube.com/watch?v=2CjJgJFUa-A&t=1511s) would be a great fit for my project, and it would be a great idea to create a bunch of mini-games based on procrastinating behavior. To simplify the storyline:
- Try not to procrastinate to unlock more levels, or the game ends. Make it hard so no one is a perfect player. Ending: you made it! 9 days with no procrastination.
- In each level, players are lured to procrastinate. There are multiple ways to lure people into making wrong decisions(procrastinate), for example, make the button flys away and unable to click on.
- Snake and Ladders: if the player lost at the last step, he would lose more than the last step, but also the previous steps he walked. (Procrastinators become lonely spectators in their own lives)

----------
 ## Week 6
### ➢ Concept Statement (confirmed)
Procrastination Freak is a simulation puzzle game that tells the story of a procrastinator. In this game, the player would be navigated through the procrastinator’s life, and the player will have to try not to procrastinate to win.

### ➢ Project Purpose (confirmed)
We are all procrastinators somehow, no matter we are ordinary people or celebrities.
The ultimate goal of the project is to let people realize that procrastination is harmful and should be avoided, in a humorous way.

### ➢ Level 1 - Get out of bed
Start from the beginning of the storyline, the first thing is to get out of bed. The original game mechanism is: (first-person perspective) the eye would open and close by itself periodically, and in order to imitate the sleepiness, the player has a blurred view, he/she has to rub the eye to make the view clear.

Later I realize that "blurred view" seemed to be redundant, so it was deleted. The confirmed game mechanism is:
* Goal: Turn off the alarm clock and get out of bed. 
* Obstacle: You are too sleepy to open your eyes.
* How to Overcome: Rub open your eyes and press the "turn off" button.
In this level, the "turn off" button is deliberately put at the border of the screen so it won't be noticed by the player immediately. Players will have to try a couple of times before they find the right way to turn off the clock.
(sketch)
![wakeUp](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/wakeUp.png?raw=true)



----------
 ## Week 7
### ➢ Progress Report
Design iteration: 
* Change sprite: Add time [9:00] on the phone screen, when the alarm clock is snoozed and invoked, change the time to [9:10], each time add 10 minutes.

Development:
* Finished developing the mechanism mentioned in the blog from last week. The design iteration idea was compromised to the technical barrier.
![lv1](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/lv1.png?raw=true)
* Uploaded the Lv1 demo to itch.io

### ➢ Player Feedback
- Change [stop] button to [turn off]
- Reduce the gravity of the eyelid
- Need instructions on how to play
- [bug] Game screen ratio is not locked, it wasn't supposed to be responsive to the browser's screen size.

----------
 ## Week 8
### Design iteration:
#### Designed the breakfast scene (discarded eventually). <br/>
In the planned storyline, the next scene after getting up should be having breakfast. I brainstormed several potential excuses for procrastination(not really game mechanisms) related to breakfast, including cooking and eating.
![breakfast](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/breakfast.png?raw=true)
(image ↑ : Forgot to turn off the stove and burn the kitchen down/ Ate too slow so the food rot)
Later I figured that those excuses were unconvincing. In the previous design, the trick is "lure the players into the trap(procrastination)", however in this breakfast situation, there's nowhere to set the trap. The breakfast scene was discarded then. <br/>
#### Designed the work scene. <br/>
The game is a series of daily life moments, and the daily life scenes don't have to be consecutive. So the next scene is the work scene.
![work1](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/work1.jpg?raw=true)
![work2](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/work2.jpg?raw=true)
* Goal: Finish your job on the big screen within a limited time
* Obstacle: [like] [dislike] [love] bubbles keep showing up and blocks the screen
* How to Overcome: click to remove them ([like] doesn’t do anything special, clicking [dislike] would result in more bubbles showing up, so avoid clicking it, clicking [love] would remove a lot of bubbles, but they are rare and fleeting)

### Development:
* Fixed the screen size problem.


----------
 ## Week 9

#### Target Audience Research:
Since that the project is a small indie game instead of a large-scale commercial game created by a game company, and there are no similar games out there for reference, the target audience of Procrastination Freak might not be clearly defined. Usually, indie games focus more on being creative on game mechanisms instead of commercial purpose, and games like that are like experimental products, they are put out there at game exhibition/showcase or published on Steam before they find their fans, which is their target audience. Based on the research of the design precedents, the target audience might be:
* People who look for the novel experience 
* People who have procrastination experience 
* Puzzle game players([demographic](https://www.aarki.com/insights/category-insights-casual-puzzle-games-user-demographics))
* Casual game players

#### GamePlay info (confirmed)
* Genre: Simulation, Puzzle, Independent Game <br/>
* Platform: PC/ Web <br/>
* Description:
Procrastination Freak is a game that tells the story of a procrastinator's daily life. The game contains various game mechanisms and multiple levels and each level is a moment of daily life scene. The player, as the procrastinator, would have to live through the challenges - to figure out what is the reason for procrastination and overcome it within a limited time.<br/>
Made with Unity.

#### Development
Developed the [bubble generator] in Unity. [(watch demo video)](https://youtu.be/pYEAPYG4_uw)

----------
 ## Week 10
#### Design:
* Lv2: In-game PC screen <br/>
Since the view-blocking [like] and [dislike] bubbles added difficulty to the level, the mini-game on the PC screen should be simple. Possible ideas are color-matching/match 3/simple math. Eventually, it is designed to be a color-matching game, and the lead character works as a colorist.
![lv2](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/lv2.png?raw=true)<br/>

#### Development:
Finished level 2 with minimum art in Unity. 

#### Player's Feedback
- The main color and the options are different, it might be part of the design, but it might make the player frustrated.
- The ratio of the scene is not locked, and it varies in different browser
----------
 ## Week 11
#### Design:
* Level 3: procrastinating before leaving home<br/>
<p>One day I was washing my hands in the bathroom, I looked in the mirror and my cosmetics there and suddenly got the idea. I am the kind of person who would either wear no makeup or full makeup. Full makeup takes me a lot of time before leaving home. Another good excuse for procrastinating was found</p>
<p>The initial idea of the game mechanism was a makeup simulator. There are lots of similar small games out there for reference, basically, players should put on makeup step by step. I was thinking about letting the player "hold" the lipstick (mouse press and hold) and draw the lip makeup on the face, but it is designed to be hard so it is almost impossible to draw the perfect lip, so the player has to erase and redo it, which takes more time(procrastinating).</p>
<p>However, most of the time, doing makeup is a female thing, so the majority of male players may not be able to relate that situation to themselves. Since that the target audience is not only female players, I don't want male players to feel left out. </p>
<p>The solution is, making the player a spectator. In this level, the player will be driven crazy by the a procrastinator friend.</p>

Level 3 is conversational-based, a choose your adventure game, the player plays the role of the friend whose goal is to send messages to the procrastinator who spent too much time dressing up before leaving home and tell her to hurry up.
* Goal: choose what message to send to the procrastinator
* Obstacle: There are a lot of messages and most of them are not helpful
* How to Overcome: THINK ON what is the right message to hurry the procrastinator up


----------
 ## Week 12
#### Design:
Wrote the conversation between the player and the procrastinator. Still, in order to "lure the player into the trap", I carefully include unrelated and misleading information between the lines. The player will have to fail a couple of times to get more clues about the scenario. The consecutive failure itself conveys the ultimate message in this level: it would be super annoying to have a procrastinator friend. 

#### Development:
* Developed the game in Twine instead of Unity. Before Twine, I tried Unity, and it turns out that Twine is a way better solution in this case. Besides, integrating Twine stuff to Unity is troublesome and not worth the effort at this point, so I separated the 3 game levels.
* Decorated the Twine file with HTML+CSS.

#### Art:
Added game art, sound effects and background music to all 3 levels.