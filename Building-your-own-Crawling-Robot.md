## Hello and welcome to the Crawler Robot building. 
We are really excited to release both Software and Hardware of Crawling Robot as Opensource for all the curious and interested person wanting to have one.

This document will take you through all the procedure of building your own. So get ready and hold tight.

***

**First** thing you need to do is to download the BOM (Bill of Materials) file in the repository and order the listed items from your trusted resources or if you want to use any alternatives from existing stuffs you are good to go just make sure its functionality should at least match that of standard materials suggested here.

***

**Second** step is to 3D print the required part. We have provided all the 3D models in the folder "3D Models" in repository. 3D printed parts may have rough surfaces. If you want your crawler to look better then you may add some more allowance to the walls of models and then give it a finished look by filing or machining extra and uneven material from the surfaces. If the holes are rough and uneven please make sure to remove extra material from them in this step itself.

***

Great! Now you are just one step from having your own Crawler working.\
<a href="https://imageresize.org" target="_blank">Image Resizer</a>

**Third** task is to assemble the crawler. 
* To give it a start assemble the RasberryPi Zero on the so called main body of the Crawler as shown in the picture below. 

(Picture)

* Lets prepare "Wheel assembly" as shown in picture for next step.

(Pictures..)

* Now lets attach legs and so called wheel assembly to your Crawler so that it can get its the height. After which your crawler should look something similar to the one shown in image below.

(picture)

* You are almost there. You just need to assemble arms of crawler. In this step  you need to give extra attention because of the  servos' position and limited working angle. Take first servo and place it approximately in its position and make sure its orientation is correct. Now make sure that when you rotate the servo from top to bottom it passes the front side of the robot (i.e arm side and not wheel side). Now you can attach the first arm in its position as shown in picture.

(picture)

Now you need to follow the same steps for attaching second arm by keeping in mind that when first arm is in horizontal position second arm should be able to perform its action passing the bottom side.

(picture)

***

**Last** step is to connecting the wires to proper pins of R-Pi board.
Follow the given circuit diagram and make no mistakes.

That's it!!
Now you just need to download the folder "Crawler_Programs" from repository and enjoy using it.
you can run programs
1. valueiteratingpolicy.py (for Valueiteration)
2. Q-learning_v3.1.py (for Q-learning)
3. qLamda_v1.0.py (Q(λ) learning)