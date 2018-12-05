The final program is created which imports every algorithm and the switches that are programmed to Rpi. 
## Auto-Run Stage
This is a stage where once the Rpi is booted, it starts running the desired program. 
### Reference Material
For a reference, you can check **main.py** program uploaded in the main page. 
This is the main program that calls every other program depending on switch logic. There are three Algorithms which are  used here namely:
* Value-Iteration
* Q-Learning
* Q(λ)-Learning
## Execution  
Now you need to write the command to run the final program in a **/etc/rc.local** file.   
This makes the Command run when the Pi boots up. Add it before exit0.  
## Warning  
Because this command runs Pi continuously you need to fork the process by using ampersand & at the end of the command. Here, in this case it would be   
> sudo python /home/pi/Crawler-robot/main.py &  

Adding sudo because this command needs the admin rights because we are also using the process like shut-down over here if needed.        
This makes your program run directly on the bootup stage. Hope it works well for you. 


