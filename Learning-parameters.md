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
