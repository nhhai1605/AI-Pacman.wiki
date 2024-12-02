# Switching using Decision Tree + A* heuristic search + Goal Recognition

For the second phase of Agent Two, the team also decided to change the approach of the agent to being Flexible, similar to Agent One. The Flexible Agent Two utilizes A* heuristic search with complex Decision Tree and Goal Recognition techniques.

# Table of Contents
* [Motivation](#motivation)
* [Application](#application)
* [Trade-offs](#trade-offs)
* [Further Improvements](#further-improvements)

## Governing Strategy Tree  

![Flexible Agent Two Decision Tree](https://user-images.githubusercontent.com/68266079/196740614-2883a116-bb95-4a8c-b54a-e2381b27f6d4.png)


## Motivation  

 The first approach of the agent showed that there is a lack of flexibility and decision making from the Agent Two, similar to the Agent One. Despite the fact that Agent Two can switching between patrolling between defending food and chasing the enemy, there is still room for us to improve by adding more complex and advanced behaviors for the agent. We also decided to make the agent Flexible, meaning it can switch between offensive and defensive. In addition, we also utilize Goal recognition technique like we used for [Agent One Second Approach](Agent-One-Second-Approach). However, for this Agent, the Decision Tree will be entirely different from the [Agent One Second Approach](Agent-One-Second-Approach). We also used A* heuristic search here instead of simple UCS like in [Agent One Second Approach](Agent-One-Second-Approach). Using A* can reduce the timeout issue that happened with Expectimax and also with the combination of Decision Tree and Heuristic Function, the agent now can play better in both offensive and defensive.

[Back to top](#table-of-contents)

## Application  

Similar to the first Flexible Agent, the start of the strategy consists of the current score being checked and if the agent should be offensive or defensive. At the start of each game since there is no score, both the Flexible Agents will be offensive. Once the score is higher than 15% of the current food left on the map, the agent will switch to defensive and patrol the food that needs to be protected from the enemy. However, there is a twist here and our agent will instantly change to defensive and chase enemy Pacman if the agent detects any Pacmans during offensive phrase. In addition to this, to avoid both agents going for the closest food, the second flexible agent will instead predict where the enemies closest food is and go for that instead to try and cut off or slow down the enemy from progressing their score. The enemies prediction is based off our teams closest food, we take the x and y coordinates of the food and flip them to predict the enemies closest food:

```python
    closestFoodDistance, closestFood = getClosestObject(self, self.initPos, currFood)
    if closestFood and self.predictingFood is None:
        # predict where their closest food is based on our closest food and inverse it
        fx = abs(closestFood[0] - self.enemyBorderX)
        fy = abs(self.height - closestFood[1]) - 1
        if self.red:
            # different positions depending on side
            self.predictingFood = (self.borderX - fx, fy)
        else:
            self.predictingFood = (self.borderX + fx, fy)
```

Moreover, the agent now will use A* with the 2 separate heuristics for defensive and offensive. During the offensive phrase, the heuristic will help the agent to avoid the enemy Ghosts. During the defensive phrase, the heuristic will help the agent to avoid the enemy Pacmans when we are scared. 

```python
def heuristic(self, gameState, successorPos):
    cost = 0
    enemyIndices, enemyStates = getEnemies(self, gameState)
    agent = gameState.getAgentState(self.index)
    if agent.scaredTimer > 0 and not agent.isPacman:
        pacmanList = []
        if enemyIndices:
            for idx in enemyIndices:
                enemy = gameState.getAgentState(idx)
                if enemy.isPacman:
                    pacmanList.append(enemy.getPosition())
        if pacmanList:
            closestPacmanDistance, closestPacman = getClosestObject(self, successorPos, pacmanList)
            if closestPacmanDistance == 0:
                return sys.maxsize
            else:
                cost += closestPacmanDistance * 100
    else:
        ghostList = []
        if enemyIndices:
            for idx in enemyIndices:
                enemy = gameState.getAgentState(idx)
                if enemy.scaredTimer <= self.scaredTimerLimit and not enemy.isPacman and retrieveMazeDistance(self, successorPos, enemy.getPosition()) <= self.detectDistance:
                    ghostList.append(enemy.getPosition())
        if ghostList:
            closestGhostDistance, closestGhost = getClosestObject(self, successorPos, ghostList)
            if closestGhostDistance == 0:
                return sys.maxsize
            else:
                cost += closestGhostDistance * 100
    return cost
```
Besides the heuristic, the agent also has some complex tactics for both attacking and defending to even improve the result. For the offensive strategy, the agent doesn't have any looping/stuck check functions like the Flexible Agent One, but the agent still has the ability to treat enemy Ghosts as walls with a timer to reduce looping made by detection distance as we mentioned before. The agent also tracks the number food being carryed to decide when to return to the border or risk going for more food. The agent also knows when it is being chased by the ghosts decide whether it should retreat or go to the capsule if it is in reachable distance.

```python 
if ghostList:
    closestGhostDistance, closestGhost = getClosestObject(self, currPos, ghostList)
    # if we are carrying some food, return to the border
    if currAgent.numCarrying >= self.maxFoodCarryLimitNearBorder:
        action = astar(self, gameState, self.borders)[0]
    # else (we are not carrying any food or carrying not enough food, then we continue our journey)
    else:
        # if you are closer to the capsule then to the ghost
        capsuleReachable = False
        closestCapsule = self.initPos
        if currCapsules:
            closestCapsuleDistance, closestCapsule = getClosestObject(self, currPos, currCapsules)
            distanceFromGhostToCapsule = retrieveMazeDistance(self, closestCapsule, closestGhost)
            if closestCapsuleDistance < distanceFromGhostToCapsule:
                capsuleReachable = True
        if capsuleReachable:
            # if capsule is closer go for it
            action = astar(self, gameState, [closestCapsule])[0]
        else:
            # if ghost is closer go to the border
            action = astar(self, gameState, self.borders)[0]
# if there are no ghosts nearby
else:
    # if agent is carrying enough food
    if currAgent.numCarrying >= self.maxFoodCarryLimitNearBorder:
        nextFoodDistance = getClosestObject(self, currPos, currFood)[0]
        # if the food is close enough go for it
        if nextFoodDistance <= 2:
            action = astar(self, gameState, currFood)[0]
        # if its not close agent will go to the border
        else:
            action = astar(self, gameState, self.borders)[0]
    else:
        # if there are more than 2 food left, go for food, else return
        if len(currFood) > self.foodLimit:
            action = astar(self, gameState, currFood)[0]
        else:
            action = astar(self, gameState, self.borders)[0]
```

Regarding the defensive strategy, when the agent doesn't detect any enemy Pacmans, it will patrol between our defending foods. When the agent detects any enemy Pacmans it will chase the enemy if it is closer to the enemy than our friendly defensive agent. The agent will use Goal Recognition to predict the path of the enemy if our friendly agent is closer, similar to defensive strategy in [the Flexible Agent One](Agent-One-Approach-Two):

```python
if pacmanList:
    targetDistance, targetPacman = getClosestObject(self, currPos, pacmanList)
    distanceToPartner = retrieveMazeDistance(self, targetPacman, gameState.getAgentPosition(self.partnerIndex))
    # if the partner is closer see them as a wall to predict the enemy's path
    if distanceToPartner <= targetDistance:
        self.seeFriendAsWall = True
    # target the enemy pacman
    return astar(self, gameState, [targetPacman])[0]
else:
    if currPos == self.defendingFood:
        # add current food to a list of foods visited
        self.visitedFood.append(self.defendingFood)
        for food in currDefendingFood:
            if food not in self.visitedFood:
                # if a food has not been visited, go to it
                if retrieveMazeDistance(self, food, self.defendingFood) <= 3:
                    self.visitedFood.append(food)
        nextFoods = list(set(copy.deepcopy(currDefendingFood)).difference(self.visitedFood))
        # if all foods have been visited
        if not nextFoods:
            self.visitedFood = []
            # make a new list of the current food to defend
            nextFoods = copy.deepcopy(currDefendingFood)
        distance, self.defendingFood = getClosestObject(self, currPos, nextFoods)
```

Moreover, we also fixed the issue of the agent kept patrolling the food even when foods got eaten by enemies. This can be done by using food list from previous state. When one of our foods is eaten, the agent will predict the next food the enemy Pacman will aim for (closest food to the eaten food) and go to that food.

[Back to top](#table-of-contents)


## Trade-offs  

### _Advantages_
* By using a complicated Decision Tree and the Goal Recognition approach, the agent is able to make better decisions based on the circumstances in which they are found. Many aspects of our defending are improved by the agent's more intelligent and improved thinking.
* As compared to Expectimax with a complicated Evaluation Function, which is still constrained by the short depth due to the timeout problem, using the A* heuristic search is much faster and works much better with the Decision Tree.
* Using a timer and also addition looping or stuck checking function also reduce the looping problem significantly.

### _Disadvantages_

* Better than UCS, the agent can now use the heuristic to predict and expect what moves it should make. However, due to the complexity of the Decision Tree, the heuristic needs to be quite simple and this makes the prediction not really good. 

[Back to top](#table-of-contents)



## Further improvements  
* Similar to Flexible Agent One, it would be better if the agent could identify any bottlenecks in any locations and figure out a means to cope with them when both attacking and defending, even though the agent already has the ability to find safe food and forecast the direction of enemy Pacmans when defending. When attacking, this can help the agent avoid being surrounded and enable the agent to corner or trap the enemy Pacman on their own, without the assistance of a friendly defensive agent.
* If we can combine both complex Decision Tree and complicated heuristic to predict the consequences of each move, the agent can play significantly better, especially with bottleneck recognition mentioned aboved.

[Back to top](#table-of-contents)


## Conclusions from attempt and forward strategy

To sum, the results that were being received towards the end of the deadline were far superior and exceeded the teams expectations. With that in mind it was decided that this approach would the best for the final submission as the team did not want to possibly jeopardize the results by changing the approach. After many testing attempts and bug fixing sessions, with the help of [the Flexible Agent One with Decision Tree + UCS + Goal Recognition](https://github.com/RMIT-COSC1127-1125-AI22/contest-haq2/wiki/Agent-One-Approach-Two), we finally get our peak result at 89% and an average of 80%: 

![image](https://user-images.githubusercontent.com/68266079/196958910-a6f1fa9b-da28-48c4-b32a-9686d50a2494.png)


[Back to top](#table-of-contents)