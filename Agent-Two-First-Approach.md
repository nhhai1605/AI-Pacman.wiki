# Fully Defensive using Expectimax and Evaluation Function

Similar to agent one's first approach, the initial approach for agent two was Expectimax and Evaluation Function and the strategy was to patrol between defending foods and if the agent detected an enemy it would begin to chase the enemy. 

# Table of Contents
* [Motivation](#motivation)
* [Application](#application)
* [Trade-offs](#trade-offs)
* [Further Improvements](#further-improvements)


## Motivation  

The reasoning for choosing Expectimax over some other search algorithms goes as follows. Firstly, considering that timeouts can occur if the agents take too long to make a decision, using Expectimax over Minmax means that it is considerably faster and will help to avoid running into timeout failures. Secondly, using Expectimax and the Evaluation function together enables the team to assess different factors that impact the agent such as the distance to enemy Pacmans, distance to next patrolling food, our agent's scared timer, etc. Lastly, choosing Expectimax over Alpha-Beta was a result of the staff teams not always choosing the most optimal action, therefore Expectimax works better in this situation.

[Back to top](#table-of-contents)

## Application  

For the first attempt of implementing the defensive agent, it was decided that simplicity would be best. The simple strategy for the agent would be to patrol the food that needed to be defended and chase any enemies that are detected. The agent made use of the Expectimax algorithm at all times but when a Pacman is detected the list gets updated and the Min of the alogorithm occurs. The evaluation function is based on the current position of the agent and the score will be affected by factors like distance to enemy Pacman, distance to closest food for patrolling function, our agent's scared timer to avoid enemy Pacman and so on. Here is the snippet from the Evaluation Function

```python
if len(currEnemyPacmanStates) > 0:
    # the first defender should always chase the pacman
    # the second will patrol the foods until there is the second pacman
    if not self.isFirstDefender:
        targetPacmanDistance = max(
            [self.retrieveMazeDistance(otherAgentPos, pacmanState.getPosition()) for pacmanState in
             currEnemyPacmanStates])
    else:
        targetPacmanDistance = min(
            [self.retrieveMazeDistance(currPos, pacmanState.getPosition()) for pacmanState in currEnemyPacmanStates])

    # if we are not scared
    if ourAgent.scaredTimer == 0:
        # go eat the pacman
        score -= 100 * targetPacmanDistance
    # if we are scared
    else:
        # run away from pacman but keep some distance
        if targetPacmanDistance <= 1:
            score += sys.maxsize
        else:
            score -= sys.maxsize
    if targetPacmanDistance != 0:
        score -= 1000 * len(currEnemyPacmanStates)
    # if there are no enemies nearby, go defensive
else:
    # if the previous food is not the same as current
    if prevDefendingFood != currDefendingFood:
        # pacman will go to the food that has been eaten
        lostFoods = list(set(prevDefendingFood).difference(currDefendingFood))
        if lostFoods:
            if self.isFirstDefender:
                closestLostFood = min([(self.retrieveMazeDistance(currPos, food), food) for food in lostFoods])[1]
            else:
                closestLostFood = max([(self.retrieveMazeDistance(currPos, food), food) for food in lostFoods])[1]
            closestNextFoodDistance, self.targetingFood = min(
                [(self.retrieveMazeDistance(food, closestLostFood), food) for food in currDefendingFood])
            score -= closestNextFoodDistance
        else:  # pacman keeps patrolling
            score -= getTargetingFoodDist()
    else:
        score -= getTargetingFoodDist()
```

[Back to top](#table-of-contents)


## Trade-offs  

### _Advantages_
* Using Epextimax and the Evaluation function together means that future steps can be calculated and so the best action can be determined based on future outcomes, such as chasing a Pacman or avoiding it when the agent is scared.

### _Disadvantages_
* Even though Expectimax is faster than Minmax, the maximum depth can only be 2 which even though it can foresee future actions, it is very limited and the result might not always be the most optimal.
* Despite the fact that Expectimax is significantly faster than normal Minimax, when there are 2 Pacmans nearby (3 indices including our agent), the timeout can still sometimes happen. One solution for this is to reduce the depth to 1 when there are 2 Pacmans nearby, which is acceptable but considering the fact that the depth is already low and now there are 2 Pacmans, the agent will play worse than normal.
* Another problem is looping, which is similar to the one of the offensive agent. However, because this agent is defensive, looping will mostly likely make the enemy loop as well. The enemy looping is actually good because we are wasting our enemy's time but in situation when enemy has two attacking agent, the other offensive enemy will be completely free. So, this can be both good and bad.


[Back to top](#table-of-contents)

## Further improvements  

* Although defending by patrolling and chasing enemy Pacmans nearby is good, the agent still does not have a way to detect if our food gets eaten by the enemy. Sometimes when the enemy Pacman eats some foods on the other side of the map and is not in the detection range of our agent, our agent will continue to patrol. Therefore, we should add a function that when a food gets eaten, our agent will go to next closest food from the food that was just eaten which might predict the next food enemy will go for.
* When we are scared, we should change to offensive instead of just avoiding the enemy Pacmans and standing there wasting time. However, this will make our agent a flexible one, not a fully defensive agent anymore. We can use the code of the offensive agent for this agent when it is attacking.

[Back to top](#table-of-contents)

## Conclusions from attempt and forward strategy

The agent is good enough to prevent simple offensive enemy. Here is the result of the Expectimax fully defensive with [the Expectimax fully offensive agent](https://github.com/nhhai1605/AI-Pacman/wiki/Agent-One-First-Approach):

![image](https://user-images.githubusercontent.com/68266079/196394169-955c7982-866c-46d1-8473-96892110f61d.png)

However, there are still a lot of improvements can be made to increase of defending ability. Also similar to the offensive agent, this agent needs more flexibility like changing to offensive when scared or when we are losing.

[Back to top](#table-of-contents)