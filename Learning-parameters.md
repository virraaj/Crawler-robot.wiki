To see how learning parameters affect Crawler behavior is the fun part.
In this page you can find all the learning parameters that are involved, their values / functions and how you can change them.
1) Range of Servo motors
2) Nos. of states (size of the matrix of working space) 
3) discount factor (γ)
4) Learning rate (α)
5) Random action selection policy 
6) Lambda values in Q(λ) algorithm
So let's get started..
1) Range of Servo motors:
It is possible to adjust the working range of Servos. This means you can change starting and ending position of both the arms.To do so you need to change it in two separate files namely **action_22.py** and **gotopos.py**.
* **action_22** Line number 44: for i in frange(3.0, 6.3, n) --> 3.0 and 6.5 is starting and closing frequencies(positions) for first servo (i.e first arm).
      and Line number 50: for j in frange(8.5, 3.5, n) --> 8.5 and 3.5 is starting and closing frequencies(positions) for second servo (i.e second arm).
* **gotopos** Line number 30 and 34 defines same for first and second servo respectively.
2) Nos of states:
If we are talking about Reinforcement learning we are always talking in terms of states and actions. And in case of Crawler one of cool things is, it is possible to change nos of states associated with it. To be more clear, once you fix the range of arms (i.e working range of motors) now you can divide the space in as many nos of equidistant stages as you want. And it is relatively easy.
When you call the algorithm of your choice you pass the Nos of states as an argument. We are using default size of 3 steps which you can change by:
* open main.py
* go to line number 40 to change size for Value iteration: you'll see
     valueiteratingpolicy.valueiteratingpolicy(3, p, p1, encoder, ENClast) --> here 3 is Nos of states.
* in the same file at line number 45 and 55 you can find calling function for Q-Learning and Q(λ)-Learning and there 3 is again Nos of states which can be changed.
3) discount factor (γ):
The discount factor accounts for the ratio by which new values on V or Q matrix depend on old values. 0 < γ ≤ 1.
High discount factor means a slower convergence of algorithm. Also too low discount factor will lead to learn wrong policy. We after experimenting settled down to the value of gamma to be between 0.7 and 0.9.
if you want to change value of γ you can find it at:
ValueIteration.py --> line number 21.
Q_Learning_V3_1.py --> line number 40.
qLamda_V1_2.py --> line number 43.

4) Learning rate (α):
Learning rate defines how big the effect of current (new) reward is.
We are using a continuous function learning rate for better results. It depends on the number of times the State Action pair is visited during the operation.

    <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_{k}(s,a))&space;=&space;\frac{1}{k^{\beta&space;}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_{k}(s,a))&space;=&space;\frac{1}{k^{\beta&space;}}" title="\alpha_{k}(s,a)) = \frac{1}{k^{\beta }}" /></a> 

    where 0.5 < β ≤ 1 and k = number of times the State Action pair is visited and performed

   ![Graphical representation of the equation](https://raw.githubusercontent.com/wiki/square/okhttp/interceptors@2x.png)

5) Random action selection policy 
6) Lambda values in Q(λ) algorithm