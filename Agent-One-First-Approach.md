# Fully Offensive using Expectimax and Evaluation Function
For our initial approach we chose the Expectimax and Evaluation Function for our Agent One and the strategy is to be fully offensive until there are only 2 foods remaining

# Table of Contents
* [Motivation](#motivation)
* [Application](#application)
* [Trade-offs](#trade-offs)
* [Further Improvements](#further-improvements)


## Motivation  

We chose the Expectimax algorithm for many reasons. First, it is significantly faster than normal Minimax and also keeping in mind that the game will timeout if the agent takes too long to make a decision, so going with a faster approach in this scenario is better. Secondly, with the Expectimax and Evaluation function, we can evaluate many factors that can affect our agent like the distance to enemy ghosts, distance to capsules, number of foods we are carrying and this can help the agent to find the best actions for many steps ahead. Lastly, we chose Expectimax rather than Alpha-Beta because the staff teams are nerfed or handicapped by purpose and then the actions they choose might not be the most optimal. Therefore, Expectimax can work better in this situation.

[Back to top](#table-of-contents)

## Application  
Since it was the initial and first attempt, we chose the simplest tactic which is to go offensive until there are only 2 foods left or until the game ends. The agent will use the Expectimax algorithm all time and only when it detects any ghosts, then the ghost list gets updated and the Min in the algorithm will occurs. The evaluation function will based on the current position of the agent and the score will be affected by factors like distance to closest food, distance to closest ghost if there are any inside the detection range, the distance to the capsule, is the agent closer to the capsule than the ghost and so on. Here is the snippet from [the Evaluation Function](https://github.com/RMIT-COSC1127-1125-AI22/contest-haq2/blob/c8a77439f43566e5a660116b122da5c2e59699e8/myTeam.py):

```python
def getFindingFoodEval():
    evalScore = 0
    if len(currDefendingFood) > foodLimit:
        if not self.isRetreating:
            evalScore -= closestCapsuleDistance
            evalScore -= 500 * len(currCapsules)
            evalScore -= min(
                [self.retrieveMazeDistance(currPos, food) for food in currDefendingFood]) if currDefendingFood else 0
            evalScore -= 1000 * len(currDefendingFood)
    else:
        evalScore -= 100 * closestBorderDistance
    return evalScore


def getRetreatingEval():
    if self.isRetreating:
        evalScore = 0
        evalScore -= 100 * self.retrieveMazeDistance(currPos, self.retreatingPoint)
        return evalScore
    else:
        return None


foodLimit = 2
ghostNearby = False
closestGhostDistance = 0

if closestFoodDistance > closestBorderDistance and ourPrevAgent.numCarrying >= 5:
    self.setRetreatingPoint(ourAgent.getPosition(), True)
retreatingScore = getRetreatingEval()
if retreatingScore:
    return retreatingScore
if len(currGhostStates) > 0:
    closestGhostDistance, closestGhost = min(
        [(self.retrieveMazeDistance(currPos, ghostState), ghostState) for ghostState in currGhostStates])
    if currScaredTimes[currGhostStates.index(closestGhost)] <= 10:
        ghostNearby = True
if ghostNearby and ourAgent.isPacman:
    score -= sys.maxsize / closestGhostDistance
    if closestCapsuleDistance < closestBorderDistance:
        score -= closestCapsuleDistance
    else:
        score -= closestBorderDistance
    if self.checkDeadEnd(currentGameState, ourAgent.getPosition()):
        score -= sys.maxsize
else:
    score += getFindingFoodEval()
```

[Back to top](#table-of-contents)


## Trade-offs  

### _Advantages_
* With the Expectimax and the Evaluation function, it can calculate many steps ahead and therefore, it can find the best action for its next move including avoiding the ghost, avoiding dead ends or aim for the capsule if needed.

### _Disadvantages_
* Although it is faster than normal Minmax, the depth is still can only be 2 max. Therefore, although it can evaluation steps ahead, it is still very limited and the result is not always good, like choosing a path to a dead end or being trapped by enemy ghosts in a closed area.
* Despite the fact that Expectimax is significantly faster than normal Minimax, when there are 2 ghosts nearby (3 indices including our agent), the timeout can still occur. One solution for this is to reduce the depth to 1 when there are 2 ghosts nearby, which is acceptable but considering the fact that the depth is already low and now there are 2 ghosts, the agent will definitely play worse than normal.
* One major problem that happened is the looping situation. Because our agent uses a detection range, issues like going between 2 positions will happen. For example, the agent is aiming for one food, when going to that food, it detects the ghost and choose to go back, but then after it went back, the ghost is not in the detect range anymore and then the agent will go for the food that it was aiming for before. We added looping detection using history of actions made but it was very limited and only can detect 2-position looping.

[Back to top](#table-of-contents)

## Further improvements  

* For the looping, we can add a retreating system that make the agent aim for another food or go back further in our territory to prevent the ghost chasing us which results in the looping. However, this can be a temporary solution because looping still can happen after we change the target food and instead of looping, we are just wasting time moving between the foods.
* Improvng the evaluation is a good way to solve both looping and limited evaluation due to the low depth. The evaluation should consider the which foods are safe and which food are risky (cover by 3 walls) to prevent going to a dead end.
* Fully offensive and going for the foods until the game ends is not a really good strategy. Sometimes it can easily cut of the path and kill enemy Pacman who is carrying a lot of foods but because it doesn't have any decision tree or plans, it just keeps going for the food. Moreover, sometimes the agent is carrying tons of food but does not retreat to deposit what it is carrying, instead continues to target more food. Therefore, we should definitely change some of the tactics here and add more plans for the agent so that it can now what it should do for each situation.

[Back to top](#table-of-contents)

##  Conclusions from attempt and forward strategy

This is a quite good attempt with the agent can know what it should do in each situation. Here is the result of the Expectimax fully offensive with [the Expectimax fully defensive agent](Agent-Two-First-Approach):

![image](https://user-images.githubusercontent.com/68266079/196394169-955c7982-866c-46d1-8473-96892110f61d.png)

However, it is still very limited and inflexible, the result is not really high. Based on the disadvantages and further improvements we mentioned above, we now need to improve the agent's decision making during an attack. We also need to improve its flexibility instead of just fixing issues such as looping or choosing not optimal paths resulting in dead ends or get trapped/cornered.

[Back to top](#table-of-contents)