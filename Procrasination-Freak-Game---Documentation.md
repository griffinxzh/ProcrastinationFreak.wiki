**INDEX** 

➢ 
* Inspiration & Ideation
* Iteration
* Finalized Idea - social impact

➢ Research & Brainstorming
* Design Precedents
* Game Structure

* GamePlay(developing)




This is the full documentation of the developing process of independent game Procrastination Freak. The documentation is written chronologically.

### Inpiration & Ideation
The initial game idea is inspired by [the video "high ping life"](https://www.youtube.com/watch?v=yY_sZf7Z20o). The video describes the situation that online game players are familiar with, which is, when the internet connection is unstable, whatever the player does in the game would be delayed.

Start from there, the creator brainstormed on the concept "procrastinate". We are all procrastinators somehow, no matter we are ordinary people or celebrities. [TED Talk: Inside the mind of a master of procrastinator - by Tim Urban](https://www.ted.com/talks/tim_urban_inside_the_mind_of_a_master_procrastinator/transcript#t-831785) is a great reference. As an indie game designer, we thought it might be interesting to make a game based on "procrastination". 

The theme, of course, determines that the game would be more like a social impact game other than pure entertainment. So it leads to another question: What is the creator's attitude towards the theme? Or, should I express my idea towards "procrasitination"? In some of my past projects, sometimes I prefer to simply tell the story without showing my attitude, and let the audience do the comprehension. Eventually, since that we all have the common sense that "prcrastination is bad", in this project, I'm going to emphasize that idea, in an humorous way.

### Design Precedents
1. [Please knock on my door](https://www.youtube.com/watch?v=KEA9vtenl3I)<br/>
![PKoMD](https://cdn.akamai.steamstatic.com/steam/apps/613450/capsule_616x353.jpg?t=1567704497)
![PKoMD](https://img.yxbao.com/game/201706/20/c26f20db3e.jpg)<br/>
A storytelling indie game that shows the collapse and the redemption of a person who suffers depression.
#### Analysis (What can be learned from it):
- The way how the story is told, started from the interior scene, driven by interaction
- The character can interact with the environment, and the interaction changes along with the emotion/mood
- The low-poly art style and the top-down view

2. [Unheard](https://www.youtube.com/watch?v=QzA3apRSHww)<br/>
![Unheard](https://cdn.cloudflare.steamstatic.com/steam/apps/942970/extras/en_2.jpg?t=1617332858)
![Unheard2](https://assets2.rockpapershotgun.com/unheard_Y4jD7KC.jpg/BROK/resize/880%3E/format/jpg/quality/80/unheard_Y4jD7KC.jpg)<br/>
Non-linear storytelling detective game, puzzle game, the clues are in the recorded conversation.
#### Analysis/ what can be learned from it：
- art style & UI, the top-down
- This one is not heavy on in-game interaction (could be a way to avoid too much
technical stuff)



3. [Florence](https://www.youtube.com/watch?v=qYU-7Y_vM9s&t=105s)<br/>
![Florence](https://upload.wikimedia.org/wikipedia/en/e/e6/Florence_Preview_Image.jpg)![Florence2](https://gdconf.com/sites/default/files/florence.jpg)<br/>
#### Analysis/what can be learned：
Florence is more like a interactive storybook than a game. In Florence, there's no win or lose, whatever the player do won't change the ending of the story. However, it still offers great immersive experience even it's a mobile based app instead of VR.What is intriguing is the INTERACTION itself, the way how players are guide through the story, as well as the EMOTION the story conveys.

4.[Try not to Fart](https://www.youtube.com/watch?v=hrdQCcFUb10&t=326s)
It's an Xbox game. The interaction is fun, players has to press and hold multiple buttons on the controller to "not fart", it's a humorous and apt metaphor.

5. [Incredible Crisis](https://www.youtube.com/watch?v=2CjJgJFUa-A&t=1511s)
A bunch of mini games tells the story of the crazy life of an ordinary person.

### Game Structure
At the beginning the game scene was like this.
![originalVer](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/original.png?raw=true)
In the first prototype, the game is like a 2D platformer. In this version, the game scene is like a maze and the main character in the game would be distracted. There were 2 characters in the scene, the real character and its shadow(soul), the player controls the shadow to move to the destination while avoiding the distraction items(game console), and the real character would repeat the trace of the shadow's movement. If the real character get close to the game consoles, he would be attracted and attached to it and cannot move for a while. The winning condition is letting the real character reaching the destination within certain amount of time. 
![force](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/force_.png?raw=true)<br/>
There are other detailed ideas for the distraction items, like the image displayed above, when player comes closer to the item, the "attracting force" is relatively stronger.
![old flow](https://github.com/griffinxzh/PF-microsite/blob/main/documentation%20IMG/old%20flow.png?raw=true)<br/>
Also, as for the original game structure/storyline, it was like a fantasy, or an adventure of a different world. There were 2 worlds: the daily life and the different dimension, and the game process was, if the player failed to meet the goal(walk to the destination of the maze) in the daily routine, he would be sent to a different dimesion where he had to face some other challenges, he has to pass those challenges in order to go back to his daily life, thus win the whole game.
However as the iteration goes on, more problems are revealed. The game structure sounds like rewarding procrastination, which seems contrary to the ultimate goal of the game - make players stop procrastinating in their real lives. Soon later this idea was abandoned.


### Game Play(developing)
As this point, the old thoughts didn't work, and the project is stucked. I made a big decision to start over. After discussing with my classmates, I got some valueble feedback:
- The obstacle in the game mechanism is [distractions], what is important is to define HOW HARD to avoid the distractions.
- The project needs a stronger way to convey the message “procrastination is bad”, the current one is functional but not strong enough (For example: you wasted how much time on something unnecessary)
