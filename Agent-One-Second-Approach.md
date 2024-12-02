# Switching using Decision Tree + UCS + Goal Recognition

 For the second phrase of the Agent One, our team decided to change the approach to being more Flexible, using complex Decision Tree with UCS and in addition of Goal Recognition technique.

# Table of Contents
* [Motivation](#motivation)
* [Application](#application)
* [Trade-offs](#trade-offs)
* [Further Improvements](#further-improvements)

## Governing Strategy Tree  

![Flexible Agent One Decision Tree](https://user-images.githubusercontent.com/68266079/196734832-3680fc6a-d599-4464-83ee-3888c2f475b2.png)


## Motivation  

 After the first approach, it can be seen that the agent is lacking flexibility and decision making during the game. Therefore, instead of being fully offensive with simple attacking tactic, now the agent will be more flexible by having the ability to switch between offensive and defensive based on the current state of the game. There will be multiple options that the agent can take during the run based on the current situation. Moreover, we implemented a simple Goal Recognition such as predicting the path the enemy might take and cut it off when defending. Regarding the timeout problem and the limitation of the depth in the Expectimax, we decided to change to use simple but faster UCS because with a well-planned decision tree, the agent can work well with only UCS and no need for implementing complicated evaluation function which is also hard to collab well with the complicated decision tree.


[Back to top](#table-of-contents)

## Application  

 To summarize the main concepts of the strategy that the team created, the strategy was heavily based on the current score of the game. As shown above, the first check after the commencement of the game is to see if the score is higher than 33% of the current number of foods still present in the map. The first few iterations of the planning used hard coded values to define the score threshold, but for better coding practices and techniques, it was changed for the final submission to be a percentage. The score is higher or lower than 33% of the current food will decide whether the agent will be offensive or defensive, each will result in different plans, goals and possible actions depending on the current position or situation that the agent is in. 

 Some of the offensive plans are checking if the agent is stuck, stopped or looping which the team implemented because there were many issues from the feedback replays of the agent not progressing the game further as mentioned in the first approach using Expectimax. We just added a simple queue of the last 10 positions and used this to check if we are looping or stucking:

```python
def addPositionHistory(self, position):
    # if the agent is attacking
    if self.isAttacking:
        # record their positions in a list
        if len(self.positionHistory.list) >= self.positionHistoryLimit:
            self.positionHistory.pop()
        self.positionHistory.push(position)

def loopCheck(self):
        # check if there are enough moves
        if len(self.actionHistory.list) == self.actionHistoryLimit:
            evenList = []
            oddList = []
            for i in range(self.actionHistoryLimit):
                if i % 2 == 0:
                    evenList.append(self.actionHistory.list[i])
                else:
                    oddList.append(self.actionHistory.list[i])
            if evenList != oddList:
                evenResult = all(e == evenList[0] for e in evenList)
                oddResult = all(e == oddList[0] for e in oddList)
                # if the moves are the same
                if evenResult and oddResult:
                    self.isLooping = True
                else:
                    self.isLooping = False
```
 Another method is that any ghosts that are detected near the agent will be treated as a wall and also have a timer to reduce the looping made by using the detection distance to detect an enemy. Then, the agent can make a decision on the current situation of the game such as if it is being chased by Ghosts and number of foods that it is carrying to decide if it should go for safe or risky food. This can be achieved by checking if the food is at a dead end (cover by 3 walls) or not:

```python
def getSafeFood(self, gameState):
    # make a list of safe food to east
    foodList = self.getFood(gameState).asList()
    return [food for food in foodList if not isDeadEnd(self, gameState, food)]
```

 For the defensive plans, if the agent doesn't detect any enemy Pacmans nearby, it will patrol at our border:

```python
if currPos == self.defendingBorder:
    self.visitedBorders.append(self.defendingBorder)
    for border in self.borders:
        if border not in self.visitedBorders:
            if retrieveMazeDistance(self, border, self.defendingBorder) <= 3:
                self.visitedBorders.append(border)
    nextBorders = list(set(copy.deepcopy(self.borders)).difference(self.visitedBorders))
    if not nextBorders:
        self.visitedBorders = []
        nextBorders = copy.deepcopy(self.borders)
    distance, self.defendingBorder = getClosestObject(self, currPos, nextBorders)
```

 When our agent is defensive but is scared, the agent will change back into offensive. During the defensive phrase, when it detects any enemy Pacmans, the agent will chase or use Goal Recognition to predict the path of the enemy and cut it off. For the Goal Recognition to occur, both agents need to be defensive, we chose this to be the case because both of our agents are Flexible (Dual-Switching). When our friendly defensive agent is closer to the enemy Pacmans, the agent will now know that that agent is currently chasing the Pacman, then the agent will decide to cut the path and trap the enemy instead of following and chasing the Pacman:

```python
if pacmanStates:
    targetDistance, targetPacman = getClosestObject(self, currPos, pacmanStates)
    distanceToPartner = retrieveMazeDistance(self, targetPacman, gameState.getAgentPosition(self.partnerIndex))
    # However, if our partner are closer, then we will see our partner as a wall so that we can
    # predict the path of the enemy pacman will go instead of just follow the pacman.
    if distanceToPartner <= targetDistance:
        self.seeFriendAsWall = True
    return ucs(self, gameState, [targetPacman])[0]             
```

[Back to top](#table-of-contents)


## Trade-offs  

### _Advantages_
* Utilizing a complex Decision Tree with the help of Goal Recognition technique means that the agent can make better moves based on the current state and situation that the agent is in. These advanced decisions of the agent helps improve the overall offensiveness.
* Using UCS is faster and works so much better with the Decision Tree than Expectimax with complex Evaluation Function, which is still limited by the low depth due to the timeout issue.
* Using a timer in addition to the looping/stuck check function also reduces the looping issue compared to the first approach.

### _Disadvantages_
* Although faster then Expectimax, the Expectimax even with only 2 depth still can predict the moves from enemy and with UCS we need to calculate every possibility and situations that can happen to our agent for him to make a decision. We cannot cover all possible decisions or choose the best one for the agent to make in every situation.

[Back to top](#table-of-contents)


## Further improvements

* Although the agent has the function to find the safe food or to predict the path of enemy Pacmans when defending, it would be even better if the agent can find the bottleneck of any areas and find a way to deal with it when both attacking and defending. This can help the agent prevent being cornered when attacking and the agent can corner or trap the enemy Pacman by itself without help from the friendly defensive agent.
* Treating the enemy ghosts as walls and with the timer can help reduce the looping issue significantly. The agent looping can waste a lot of time that is precious in a time based game, therefore, having a better solution that can completely prevent this would be a huge improvement for our agent.

[Back to top](#table-of-contents)


## Conclusions from attempt and forward strategy

To sum, the team was very happy with the results that were being received from the daily feedback, which is why it was decided to stick with this approach for the final submission, fine tuning was done to help achieve better results. The team found that the results were very consistent in the 70-80% range and did not want to alter the approach further which could have set back the results being received. With the help of [the Flexible Agent Two with Decision Tree + A* heuristic search + Goal Recognition](Agent-Two-Second-Approach), we finally get our peak result at 89% and an average of 80%:
![image](https://user-images.githubusercontent.com/68266079/196939453-a24aad7b-0bd6-471f-b8ad-45cbbcdb8e1f.png)


[Back to top](#table-of-contents)