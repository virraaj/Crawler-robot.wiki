To see how learning parameters affect Crawler behavior is the fun part.
In this page you can find all the learning parameters that are involved, their values / functions and how you can change them.
1) Range of Servo motors
2) Nos. of states (size of the matrix of working space) 
3) discount factor (γ)
4) Learning rate (α)
5) Random action selection policy 
6) Lambda values in Q(λ) algorithm


So let's get started..
### 1) Range of Servo motors:
It is possible to adjust the working range of Servos. This means you can change starting and ending position of both the arms.To do so you need to change it in two separate files namely **action_22.py** and **gotopos.py**.
* **action_22** Line number 44: for i in frange(3.0, 6.3, n) --> 3.0 and 6.5 is starting and closing frequencies(positions) for first servo (i.e first arm).
      and Line number 50: for j in frange(8.5, 3.5, n) --> 8.5 and 3.5 is starting and closing frequencies(positions) for second servo (i.e second arm).
* **gotopos** Line number 30 and 34 defines same for first and second servo respectively.
### 2) Nos of states:
If we are talking about Reinforcement learning we are always talking in terms of states and actions. And in case of Crawler one of cool things is, it is possible to change nos of states associated with it. To be more clear, once you fix the range of arms (i.e working range of motors) now you can divide the space in as many **nos of equidistant stages as you want.** And it is relatively easy.
When you call the algorithm of your choice you pass the Nos of states as an argument. We are using default size of 3 steps which you can change by:
* open **main.py**
* go to **line number 40** to change size for **Value iteration**: you'll see
    `valueiteratingpolicy.valueiteratingpolicy(3, p, p1, encoder, ENClast)` --> here 3 is Nos of states.
* in the same file at **line number 45 and 55** you can find calling function for **Q-Learning** and **Q(λ)-Learning** and there 3 is again Nos of states which can be changed.
### 3) discount factor (γ):
The discount factor accounts for the ratio by which new values on V or Q matrix depend on old values. 0 < γ ≤ 1.
High discount factor means a slower convergence of algorithm. Also too low discount factor will lead to learn wrong policy. We after experimenting settled down to the value of gamma to be between 0.7 and 0.9.
if you want to change value of γ you can find it at: \
**ValueIteration.py** --> **line number 21**. \
**Q_Learning_V3_1.py** --> **line number 40**. \
**qLamda_V1_2.py** --> **line number 43**. 

### 4) Learning rate (α):
Learning rate defines how big the effect of current (new) reward is.
We are using a continuous function learning rate for better results. It depends on the number of times the State Action pair is visited during the operation.

   <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_{k}(s,a))&space;=&space;\frac{1}{k^{\beta&space;}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_{k}(s,a))&space;=&space;\frac{1}{k^{\beta&space;}}" title="\alpha_{k}(s,a)) = \frac{1}{k^{\beta }}" /></a> 

   where 0.5 < β ≤ 1 and k = number of times the State Action pair is visited and performed

   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/alpha_curve.png" width="500" height="300">

   If you wish to change this function you can find it at:\
      **Q_Learning_V3_1.py** --> **line number 41 and 255**.\
      **qLamda_V1_2.py** --> **line number 41 and 249**.

### 5) Random action selection policy:
To learn optimum policy during dynamic run of Q-Learning and Q(λ)-Learning it is very important to have a **good trade off between Exploration and Exploitation**. Therefore we are using two **different approaches in case of Q-Learning and Q(λ)-Learning**. 
* For **Q-Learning** we are using a continuous function which is quantized afterwards. Following equation is used to define nos of deterministic action selection in single episode (iteration).

    <a href="https://www.codecogs.com/eqnedit.php?latex=25(1-\frac{1}{e^{0.05*(interation-2)}})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?25(1-\frac{1}{e^{0.05*(interation-2)}})" title="25(1-\frac{1}{e^{0.05*(interation-2)}})" /></a>

    <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/determ_acts.png" width="500" height="300">\
If you wish to change this function you can find it at:\
**Q_Learning_V3_1.py** --> **line number 157 & 185**.\
* In **Q(λ)-Learning** we are simply using **Epsilon Greedy** approach for the same which proved itself to be best of its kind. Epsilon greedy with selects best action with probability equals to (1-epsilon) and other all actions with uniformly distributed probability of (epsilon). To get the best results we are updating epsilon continuously with nos of iterations (actions). To be precise we are using following equation to update the epsilon values:
    

    <a href="https://www.codecogs.com/eqnedit.php?latex=(\frac{0.9}{e^{0.0005(iteration^{2}-1)}})&plus;0.1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(\frac{0.9}{e^{0.0005(iteration^{2}-1)}})&plus;0.1" title="(\frac{0.9}{e^{0.0005(iteration^{2}-1)}})+0.1" /></a>

    <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/epsilon.png" width="500" height="300">\
If you wish to change this function you can find it at:\
**qLamda_V1_2.py** --> **line number 162**.\
### 6) Lambda values in Q(λ) algorithm:
Lambda values can change the behavious of the Q(λ)-Learning algorithm very highly. We are using **lambda = 0.5** as prescribed by many professional.\
If you wish to change this constant val you can find it at:\
**qLamda_V1_2.py** --> **line number 42**.