Welcome to the Crawler-robot wiki!  
# Structure of Programs

| Functions | Q_learning_V3.0 | ValueIteratingPolicy |  
| ------- | ------------- | ------------------ |   
| qError | [x] | [ ] |
| Dummy | [x] | [x] |
| pinSetup | [x] | [x] |
| update_reward | [x] | [ ] |
| GoToHome | [x] | [ ] |
| action_21 | [x] | [x] |
| generate_rewardmatrix | [x] | [ ] |
| gotopos | [x] | [ ] |
| ValueIteration | [ ] | [x] |
| rewardsegregation_20 | [ ] | [x] |  

This table shows the functions that are used in Q Learning or Value Iteration program.

## Error: 
This program consists of 2 functions.
Error used in ValueIteration  and  qError used in Q-Learning
Gives the error between the Matrices in the precise format.

## Dummy:
The function named generateDummy is defined in this program.  

## pinSetup:
Here every Hardware pin setup configuration is taken into account.  
Rpi.GPIO and KY040 are needed here.  

## update_reward:
This function updates the previous reward.  

## GoToHome:  
This function takes the crawler arm to the Home position.  

## action_21:
This program consists of the function named playAction. It takes the action, row, column, size of matrix, Servo gpio's as the arguments. In the output it does the desired action given in terms of row and column numbers.

## generate_rewardmatrix:
This function takes the argument as 'n' which is the size of matrix. It returns the initial reward matrix with values of None and zeros.

## gotopos:
The arguments of this functions are row, column, size of matrix, Servo gpio's. By using this function, Crawler orient itself to the desired position.

## ValueIteration:
This program contains the algorithm of valueiteration which is further used in Valuiteratingpolicy program. 

## rewardsegregation_20:
The rewardsegregation function uses the Encoder data got from the movement of the Crawler and the generate rewardmatrix function mentioned above to get segregate the reward in its corresponding state. 





 
   
