## Table of Contents
* [Challenges](#challenges)
* [Conclusions](#conclusions)
* [Future Work](#future-work)
* [Team Reflections](#team-reflections)

## Challenges  

### Temporal issues

At the beginning of the project (before the preliminary), the results were quite good and it was easier for us to get at least 30-50% with very simple agents or simple techniques. However, later in the project, we all had other individual commitments to attend to for other subjects, Therefore, we decided to stick with the techniques that we had and improve them. If we had more time, we would have definitely added more advanced techniques and tune more parameters to improve the result.


### Computational limits

For this project, there is a limit time for each action to be made by the agents and we do not want to timeout. We tried to use Expectimax with Evaluation Function because we thought it would be so much better if our agents can see many steps ahead. However, due to the timeout, the depth of the Expectimax can only be 2 max, and only 1 if there are 2 enemies nearby. This makes the agent cannot predict far enough and not as good as other techniques. Therefore, if the calculation can be done faster, we will definitely try Expectimax or Alpha-Beta pruning with larger depth for better result.


### Implementation

Most of us are quite similar and confident with our Python skills. Therefore, we did not have any problems with using Python. Regarding implementing AI techniques or algorithms, we already did Expectimax, Alpha-Beta and UCS or A* before in p1 and p2, so we only did some small changes to fit the algorithms in our project. We did try to implement bottleneck detection, but it took some times and caused timeout issues and bugs.


### The Importance of Strategy

Throughout the project, we acknowledged that the strategy or the Decision Tree of the agents play a really important role in getting good results. No matter what techniques you use, you still need to have a strategy tree to govern how agents react with their surrounding as well as how to react based on the situation they are in. Even with simple techniques like UCS and A*, we still can get at least more than 70% thanks to complex and complete strategies we made for our agents.


## Conclusions
In conclusion, we have selected approach 2 for both agents in the final submission and we were extremely satisfied with our latest contest results. The few previous contest results showed that our agent consistently placed in the top 5 and this demonstrates that our strategy is broad enough to be effective against the majority of other teams and on most maps.

During the development, our team also implemented or tried to implement some additional techniques such as Expectimax and Q-Learning. However the project has a deadline and since our agent performed well on the contest results, we did not want to spend extra time to implement the new techniques from scratch but rather improve on what we had.

The length of this project gave us a lot of time to learn as well as the opportunities to achieve our own ideas. We were very happy that our approaches could work so well on the contest. Our implementation of the AI techniques has been improved step by step and this ascribes to the material this course has given. We have been learned so many AI techniques during this project and this would be helpful for our future study in computer science area.


## Results
The following table shows our results in the testing contests for each of our attempts. Note that many smaller adjustments were made and this table just represents results after significant changes.

| Attempt | Lowest Percentage | Highest Percentage |
|---|---|---|
| *Agent One* Approach One (Full Offensive) | 32% | 40% |
| *Agent One* Approach Two (Flexible) | 46% | 89% |
| *Agent Two* Approach One (Full Defensive) | 32% | 40% |
| *Agent Two* Approach Two (Flexible) | 46% | 89% |



## Future work

As we already mentioned is each approach's Wiki Page, there are still some minor and major improvements that we can make in order to increase our score.

- Minor adjustments: Tuning parameters like detect distance, carrying food limit. Changing our strategy trees in order to try more cases or behaviors of each agent. 

- Major adjustments: Using more advanced AI techniques like Q-Learning or improving Evaluation Function. Adding advanced function like bottleneck detecting or completely solve the looping problem.


## Team Reflections

Angela Alviano: This project was definitely very challenging and required a lot of collaboration. Fortunately, working with Huanan and Hai made it very easy to share ideas and thoughts as well as putting those ideas to the test to see how it might benefit the teams progression. It was quite rewarding and reassuring to see the teams progression daily and to constantly get feedback on our implementation. The daily feedback was a huge factor in why the team was able to continuously progress because we were able to watch replays and check the scores to see what might have been going wrong for our agents or what was going right. Overall, the project was very engaging and enjoyable.  

Huanan Lin: With the chanllenge that this project bring, I learn quite a lot of thing as well. This project provide a good platform for us to learn and show our study ability. The reason why the pacman contest is interesting and exciting is everytime when we refresh the result dashboard, we could see the changes. Overall great team and great study material make this. Really appreciate it, Thanks all.  

Hai Nguyen: The project is really fun and very challenging. We needed to teamwork and communicate a lot in order to make connections between agents. Moreover, we also needed to self-learn a lot in order to improve our techniques as well as the strategies for the agents. Thanks to my extremely good and well-communicated teammates, we finally get some good results in the end and I am really happy about what we did and what we learned in the course.