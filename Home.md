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
### error(v1, v2); qError(v1, v2)  
Error is used in ValueIteration and qError is used in Q-Learning. They take 2 vector matrices as arguments.
Gives the sum of squared error between the Matrices in the precise format.

## Dummy:
### generateDummy(v1)  
The input to this function is a vector matrix. The function named generateDummy is defined in this program.  

## pinSetup:  
### pinSetup()    
Here every Hardware pin setup configuration is taken into account.  
Rpi.GPIO and KY040 are needed here.  

## update_reward:  
### update_reward(reward, raw, col, action, diff)     
The arguments required in this function are reward, row, column, action and difference. This function updates the previous reward.  

## GoToHome:  
### GoToHome(p, p1):  
The Servo gpio pins are the argument for this funtion. It takes the crawler arm to the Home position.  

## action_21:
### playAction(action, raw, col, n, p, p1)  
This program consists of the function named playAction. It takes the action, row, column, size of matrix, Servo gpio's as the arguments. In the output it does the desired action given in terms of row and column numbers.

## generate_rewardmatrix:
### generate_rewardmatrix(n)  
This function takes the argument as 'n' which is the size of matrix. It returns the initial reward matrix with values of None and zeros.

## gotopos:
### gotopos(raw, col, p, p1, n)  
The arguments of this functions are row, column, size of matrix, Servo gpio's. By using this function, Crawler orient itself to the desired position.

## ValueIteration:
### valueiteration(v, reward, a)  
The arguments here are the initial value vector, reward and action. This program contains the algorithm of valueiteration which is further used in Valuiteratingpolicy program. 

## rewardsegregation_20:  
### rewardsegregation(n, p, p1, encoder, ENClast)  
The rewardsegregation function uses the Encoder data got from the movement of the Crawler and the generate rewardmatrix function mentioned above to get segregate the reward in its corresponding state. The arguments used are size of matrix, Servo gpio pins, Encoder value and the previous value present in Encoder before performing a certain action.  





 
   
