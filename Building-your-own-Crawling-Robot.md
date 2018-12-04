## Hello and welcome to the Crawler Robot building. 
We are really excited to release both Software and Hardware of Crawling Robot as Opensource for all the curious and interested person wanting to have one.

<img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_assy2_new.bmp" width="800" height="450">

This document will take you through all the procedure of building your own. So get ready and hold tight.

***

**First** thing you need to do is to download the BOM.xls (Bill of Materials) file in the repository and order the listed items from your trusted resources or if you want to use any alternatives from existing stuffs you are good to go just make sure its functionality should at least match that of standard materials suggested here.

***

**Second** step is to 3D print the required part. We have provided all the 3D models in the folder **"3D_Models"** in repository. And also .stl files are available in **3D_Models/STL 3D** printed parts may have rough surfaces. If you want your crawler to look better then you may add some more allowance to the walls of models and then give it a finished look by filing or machining extra and uneven material from the surfaces. If the holes are rough and uneven please make sure to remove extra material from them in this step itself.\
<img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_Parts.jpeg" width="700" height="500">


***

Great! Now you are just one step from having your own Crawler working.


**Third** task is to assemble the crawler. 
* To give it a start simply assemble a servo on the so called main body the Crawler as shown in the picture below. You may need to use a center drill or a center punch. Here you need to keep an extra care of not breaking the protruded supports for the motor. Please pay attention while assembling because of the  servos' position and limited working angle. Take first servo and place it approximately in its position and make sure its orientation is correct.


   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_Motor.jpeg" width="600" height="300">

* Then just assemble the switches into the holes given. Make sure to use 3 position switch for algorithm selection and 2 position switches for other two purpose.
* In the next step you need to attach the Raspberry Pi Zero to it as shown in picture. You can simply use screws or some nut-bolt assembly.


   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_Pi.jpg" width="700" height="500">


* Let's prepare "Wheel assembly" as shown in picture for next step.(Here insted of a axel you can also use M4 bolt of correct size and use nuts to get correct positions of wheels and bearings)


   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_wheel1.jpeg" width="700" height="500">
   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_wheel2.jpeg" width="700" height="500">

* Now attach this wheel assemble to the crawler as shown in figure (We've used screws to assemble it to crawler). Also attach rotary encoder at one end of the assembly.



* You are almost there. You just need to assemble arms of crawler. Now make sure that when you rotate the servo from top to bottom it passes the front side of the robot (i.e arm side and not wheel side). Now you can attach the first arm in its position as shown in picture.


   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_arm1.jpg" width="500" height="500">

Now you need to follow the same steps for attaching second arm by keeping in mind that when first arm is in horizontal position second arm should be able to perform its action passing the bottom side.


   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_arm2.jpg" width="700" height="500">



* Now let's attach legs. After which your crawler should look something similar to the one shown in image below.


   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_Leg.jpeg" width="700" height="400">



* Then finally put the battery on top and screw battery cover on top of it. You may need to change the cover design if you are using other battery.


   <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_Battery.jpeg" width="730" height="500">

We have changed arm color to make it look more decent and we have glued a little sand paper at the working tip of arm2 to avoid slip during operation.


  <img src="https://raw.githubusercontent.com/wiki/virraaj/Crawler-robot/z_Final.jpeg" width="800" height="400">

***

**Last** step is to connecting the wires to proper pins of R-Pi board.
Follow the given circuit diagram and make no mistakes.

That's it!!
Now you just need to download / clone repository on your RPI board and enjoy using it.
you can run programs
1. valueiteratingpolicy.py (for Valueiteration)
2. Q-learning_v3.1.py (for Q-learning)
3. qLamda_v1.0.py (Q(λ) learning)\
individually to test it. You can find syntax for calling individual programs in **main.py**.

And then just follow simple steps described in "Autorun Stage" page on wiki of the repository to make your Crawler work with out giving commands from command line or running programs individually. Autorun allows you to control your robot just using switches.
Have fun!!