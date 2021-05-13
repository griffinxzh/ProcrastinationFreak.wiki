(original version)

**INDEX** 

* [Inspiration & Ideation](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#inpiration--ideation)
* [Design Precedents](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#design-precedents)
* [Game Structure (1)](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#game-structure-1)
* [Game Structure (2)](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#game-structure-2)
* [Concept Statement](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#concept-statement)
* [Project Purpose](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#project-purpose)
* [Target Audience](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#target-audience)
* [Game Information](https://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#game-information)
* [Level Design](http://github.com/griffinxzh/ProcrastinationFreak/wiki/Procrasination-Freak-Game---Documentation/_edit#level-design)



This is the full documentation of the developing process of the independent game Procrastination Freak. The documentation is written chronologically.

### ➢ Inpiration & Ideation
The initial game idea is inspired by [the video "high ping life"](https://www.youtube.com/watch?v=yY_sZf7Z20o). The video describes the situation that online game players are familiar with, which is, when the internet connection is unstable, whatever the player does in the game would be delayed.

Start from there, the creator brainstormed on the concept of "procrastinate". We are all procrastinators somehow, no matter we are ordinary people or celebrities. [TED Talk: Inside the mind of a master of procrastinator - by Tim Urban](https://www.ted.com/talks/tim_urban_inside_the_mind_of_a_master_procrastinator/transcript#t-831785) is a great reference. As an indie game designer, we thought it might be interesting to make a game based on "procrastination". 

The theme, of course, determines that the game would be more like a social impact game other than pure entertainment. So it leads to another question: What is the creator's attitude towards the theme? Or, should I express my attitude towards "procrastination"? In some of my past projects, sometimes I prefer to simply tell the story without showing my attitude, and let the audience do the comprehension. Eventually, since that we all have the common sense that "procrastination is bad", in this project, I'm going to emphasize that idea, in a humorous way.

### ➢ Design Precedents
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



_3. [Florence](https://www.youtube.com/watch?v=qYU-7Y_vM9s&t=105s)<br/>_
![Florence](https://upload.wikimedia.org/wikipedia/en/e/e6/Florence_Preview_Image.jpg)![Florence2](https://gdconf.com/sites/default/files/florence.jpg)<br/>
#### Analysis/what can be learned：
Florence is more like a interactive storybook than a game. In Florence, there's no win or lose, whatever the player do won't change the ending of the story. However, it still offers great immersive experience even it's a mobile based app instead of VR.What is intriguing is the INTERACTION itself, the way how players are guide through the story, as well as the EMOTION the story conveys.

_4. [Try not to Fart](https://www.youtube.com/watch?v=hrdQCcFUb10&t=326s)_<br/>
![fart](https://www.honestgamers.com/images/assets/58/T/40754/1.jpg)<br/>
It's an Xbox game. The interaction is fun, players has to press and hold multiple buttons on the controller to "not fart", which is a humorous and apt metaphor. 

_5. [Incredible Crisis](https://www.youtube.com/watch?v=2CjJgJFUa-A&t=1511s)_<br/>
![IC](https://lh3.googleusercontent.com/proxy/KbrFZJEzIHu2mxCTMWByEc35uhfT_4GBjVMN7MTH7ahoOIi4K_SB1zx9LJ7tdgoDybB7F-He6vYIt5c2CFs6-MPWp8Tvt29wtQ)
![IC2](https://gamefabrique.com/storage/screenshots/ps/incredible-crisis-03.png)<br/>
A bunch of mini games tells the story of the crazy life of an ordinary person. The game is level based. 

_6. [Everyday the same dream](https://www.youtube.com/watch?v=5L_pThrg3lw)_<br/>
![dream](http://www.molleindustria.org/everydaythesamedream/every.png)<br/>
A short, 2D art game that puts the player in the role of a man whose life is about to change.

_7. [Don't Shit your Pants](https://www.youtube.com/watch?v=grx-myuUZMU)_<br/>
![shit](https://gamesolutions.efzeven.nl/images/dontshityourpants-walkthrough.png)<br/>
It's like a hilarious prank. Players type words to tell the character what to do. The lose scene is funny and impressive.


### ➢ Game Structure (1)
At the beginning, the game scene was like this.
![originalVer](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/original.png?raw=true)
In the first prototype, the game is like a 2D platformer. In this version, the game scene is like a maze and the main character in the game would be distracted. There were 2 characters in the scene, the real character and its shadow(soul), the player controls the shadow to move to the destination while avoiding the distraction items(game console), and the real character would repeat the trace of the shadow's movement. If the real character get close to the game consoles, he would be attracted and attached to it and cannot move for a while. The winning condition is letting the real character reaching the destination within certain amount of time. 
![force](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/force_.png?raw=true)<br/>
There are other detailed ideas for the distraction items, like the image displayed above, when player comes closer to the item, the "attracting force" is relatively stronger.<br/>
![old flow](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/old%20flow.png?raw=true)<br/>
Also, as for the original game structure/storyline, it was like a fantasy, or an adventure of a different world. There were 2 worlds: the daily life and the different dimension, and the game process was, if the player failed to meet the goal(walk to the destination of the maze) in the daily routine, he would be sent to a different dimesion where he had to face some other challenges, he has to pass those challenges in order to go back to his daily life, thus win the whole game.
However as the iteration goes on, more problems are revealed. The game structure sounds like rewarding procrastination, which seems contrary to the ultimate goal of the game - make players stop procrastinating in their real lives. Soon later this idea was abandoned.


### ➢ Game Structure (2)
As this point, the old thoughts didn't work, and the project is stucked. I made a big decision to start over. After discussing with my classmates, I got some valuable feedback:
- The obstacle in the game mechanism is [distractions], what is important is to define HOW HARD to avoid the distractions.
- The project needs a stronger way to convey the message “procrastination is bad”, the current one is functional but not strong enough (For example: you wasted how much time on something unnecessary).

<br/>So the design questions are:
- What would be a great metaphor of "procrastination"? How to playfully embody the concept Procrastination? In what small way can the essence of procrastination be captured and put into the game?
- What is the creator’s attitude towards the theme procrastination?
- What message are players expected to take from the the game when they finished playing?

As the brainstorming goes on, I found more reference/design precedents like [Florence](https://www.youtube.com/watch?v=qYU-7Y_vM9s&t=105s), [Incredible Crisis](https://www.youtube.com/watch?v=2CjJgJFUa-A&t=1511s) and [Everyday the same dream](https://www.youtube.com/watch?v=5L_pThrg3lw). The game structure of Incredible Crisis would be a great fit for my project, and it would be a great idea to create a bunch of mini games based on the procrastinating behavior. So I created the second version of my game structure.

![flow](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/flow.png?raw=true)
- Try not to procrastinate to unlock more levels, or the game ends. Make it hard so no one is a perfect player. Ending: you made it! 9 days with no procrastination.
- In each level, players are lured to procrastinate. There are multiple ways to lure people into making wrong decisions(procrastinate), for example, make the button flys away and unable to click on.
- 2 storylines. Normal/Procrastinate. The Procrastinate line contains multiple mini games. Draw the inevitable outcomes(final scene).
- Snake and Ladders: if the player lost at the last step, he would lose more than the last step, but also the previous steps he walked. (Procrastinators become lonely spectators at their own lives)

(some brainstorming sketches)
![brainstorming](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/brainstorming.jpg?raw=true)

### ➢ Concept Statement
Procrastination Freak is a simulation puzzle game that tells the story of a procrastinator. In this game, the player would be navigated through the procrastinator’s life, and the player will have to try not to procrastinate to win.

### ➢ Project Purpose
We are all procrastinators somehow, no matter we are ordinary people or celebrities.
The ultimate goal of the project is to let people realize that procrastination is harmful and should be avoided, in a humorous way.

### ➢ Target Audience
Since that the the project is a small indie game instead of a large-scaled commercial game created by a game company, the target audience of Procrasitnation Freak might not be clearly defined. Usually indie games focuses more on being creative on game mechanisms instead of commercial purpose, and games like that are like experimental products, they are put out there at game exhibition/showcase or published on Steam before they find their fans, which is their target audience. Based on the research of the design precedents, the target audience might be:
* People who look for novel experience 
* People who have procrastination experience 
* Puzzle game players([demographic](https://www.aarki.com/insights/category-insights-casual-puzzle-games-user-demographics))
* Casual game players


### ➢ Game Information
Genre: Simulation, Puzzle, Independent Game <br/>
Platform: PC/ Web <br/>
Description:
Procrastination Freak is a game that tells the story of a procrastinator's daily life. The game contains various game mechanisms and multiple levels and each level is a moment of daily life scene. The player, as the procrastinator, would have to live through the challenges - to figure out what is the reason of procrastination and overcome it within a limited time.<br/>
Made with Unity.

### ➢ Level Design
_**Level 1: Get up**_ ([play](https://zihanxu.itch.io/pf-level1)) <br/>
What is the biggest challenge at early morning?
* Goal: Turn off the alarm clock and get out of bed. 
* Obstacle: You are too sleepy to open your eyes.
* How to Overcome: Rub open your eyes and press the "turn off" button.
In this level, the "turn off" button is deliberately put at the border of the screen so it won't be noticed by the player at the beginning. Players will have to try several times before they find the right way to turn off the clock.

<br/>Player Feedback:
- Change [stop] button to [turn off]
- Reduce the gravity of the eyelid
- Need instructions on how to play (in development)


_**Level 2: Work**_ ([play](https://zihanxu.itch.io/pf-level2)) <br/>
What is your biggest distraction while you are working?
* Goal: Finish your work on time. 
* Obstacle: Social media info keeps popping up and it will block your screen.
* How to Overcome: Clear your screen and uninstall the social media app.
I'm faking this puzzle game into a simulation game.<br/>

Player Feedback:
- The main color and the options are different, it might be part of the design, but it might make the player frustrated.
- The ratio of the scene is not locked, and it varies in different browser

_**Level 3: The Hangout**_ ([play](https://zihanxu.itch.io/pf-level3)) <br/>
* Goal: Take your friend out of your house for the movie night
* Obstacle: Your friends procrastinates leaving your house
* How to Overcome: Talk to your friend in the right way to hurry her up
