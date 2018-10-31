To enter this stage, you need to create a **shellscript.**
# Reference Material
For a reference you can check **try.sh** shellscript uploaded in the main page. 
You need to assign the GPIOs for different switches. And you can program the use of that Switch in your desired way.   
In the reference program, we have used it in such a way that, if Switch1 is ON, Qlearning will start and if it is OFF, Value Iteration takes place, And in those respective programs the shutdown or stop command is also given to stop the robot. And if Switch2 is ON by default, The Robot gets the shut-down command. 
## Execution  
And to execute the shellscript the command is:  
> sudo bash nameofshellscript. sh  

 ***
# Now comes the Autorun Stage:
Till now you wrote a shellscript that will run the Robot when you call the shellscript.  
Now you need to write the command to run the shellscript in a **/etc/rc.local** file.   
This makes the Command run when the Pi boots. Add it after the comments befor exit0.  
## Warning  
Because this command runs Pi continuously you need to fork the process by using ampersand & at the end of command. Here, in this case it would be   
> sudo bash /home/pi/Crawler-robot/try.sh &  

Adding sudo because this command needs the admin rights because we are also using the process like shut-down over here.      
This makes your program run directly on the bootup stage. Hope it works well for you. 


