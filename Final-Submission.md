## Table of Contents
* [Highlighted feature](#highlighted-feature)
* [Collaboration between each agents](#collaboration-between-each-agents)
* [Strengths and Weaknesses](#strengths-and-weaknesses)

In the final submission, after we compared several contest test results, we finally decided to use the second approach of those two agents with a peak of 89% and an average of 75-80% score. Here are some images of some last tests:
![image](https://user-images.githubusercontent.com/68266079/196961120-f1dd5551-4889-4da3-acc5-c63e1af4f7c2.png)
![image](https://user-images.githubusercontent.com/68266079/196961190-95a5dfb6-0006-497b-a732-f698a6d7a89b.png)
![image](https://user-images.githubusercontent.com/68266079/196961228-be065f18-f91b-4c59-adeb-feb85c8a2939.png)
![image](https://user-images.githubusercontent.com/82858385/196976894-9ea9d30d-d6af-4987-a271-6ffef63b34cd.png)


## Highlighted feature

* Flexible and have the ability to switch between offensive and defensive based on the current state of the game.
  
* Treat enemy Ghosts as walls with a timer to reduce looping problem significantly and also provide agents ability to change path if it is blocked.

* Goal Recognition to predict which foods enemy will go for and predict the path the enemy will take to cut it.

* Complex Decision Tree to cover many possibilities during the game. 

  
## Collaboration between each agents  

Our two agent would have some collaborations during the game. As mentioned before in other pages, when our agents are both in defensive mode and an enemy is detected, then they will try to "set a trap" to catch the enemy agent. The further defensive agent from the enemy Pacman will try to predict the path of enemy by treating our friendly agent as a wall. Hence this further defensive agent will go through the predicted path which is different from the closer defensive agent one. Then this will cut the path of the enemy escaping and it will looks like that our agent has set a trap for the enemy.
The difference in the strategy of each agent also help them assist each other. For example, during offensive, when one agent is being chased, the other can go to the capsule to aid them. When both agents are defensive, Agent One will patrol at our border while Agent Two will patrol between our foods. This combining with the Goal Recognition can be perfect in setting up trap for enemy Pacmans. One will predict the next food that the enemy will go for and chase it from there, one will patrol at the border and predict the path to cut the escaping route of the enemy. 


## Strengths and Weaknesses
### _Strengths_
* Both agents have some collaborations that can be really goods in some situation.
* Aggressive play style at the beginning to gain as much score as possible then combine with the solid and collaborative defensive strategy can help our team secure some easy win.
* Flexible and Fast algorithms.

### _Weaknesses_
* Cannot predict far and deep future steps (because of UCS and simple heuristic for A*). 
* Have no utilize for bottlenecks yet.
* If enemy team also plays aggressive, defensive phrase might never come and our solid defensive strategy will be wasted.