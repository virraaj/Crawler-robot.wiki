The final program is created which imports every algorithm and the switches are programmed to Rpi. 
## Auto-Run Stage
This is a stage where once the Rpi is booted, it starts running the desired program. 
### Reference Material
For a reference you can check **try.py** program uploaded in the main page. 
You need to assign the GPIOs for different switches. And you can program the use of that Switch in your desired way.   
In the reference program, we have used it in such a way that, if Switch1 is ON, Qlearning will start and if it is OFF, Value Iteration takes place, And in those respective programs the shutdown or stop command is also given to stop the robot. And if Switch2 is ON by default, The Robot gets the shut-down command. 
## Execution  
Now you need to write the command to run the final program in a **/etc/rc.local** file.   
This makes the Command run when the Pi boots up. Add it before exit0.  
## Warning  
Because this command runs Pi continuously you need to fork the process by using ampersand & at the end of command. Here, in this case it would be   
> sudo /home/pi/Crawler-robot/try.py &  

Adding sudo because this command needs the admin rights because we are also using the process like shut-down over here.      
This makes your program run directly on the bootup stage. Hope it works well for you. 


