## Abstract

Here we give a step by step guide in building a Crawler. This Crawler follows the **Reinforcement learning, Q learning and Q-Lemda Learning** algorithms. This guide gives you a quick start to start the Crawler and testing it using the existing algorithms. 

## Introduction

Let us divide Introduction into two prospects of **Hardware and Software**.  
### _Hardware_:   
Here, We selected Raspberry pi Zero Wireless as the main controller. It was selected because of it's easily available programmable GPIO's, A cheaper and smaller computer with its WiFi and Bluetooth features. It enables user the following modes of Operation.  
* Autorun mode: This is the final end user mode. Here the final user can just start the Crawler by turning ON Rpi and using the switches to start Crawler running with corresponding Algorithms.  
* SSH Mode: [Using this mode](https://en.wikipedia.org/wiki/Secure_Shell), the User can gain to the hardware remotely. This was one of the special reason that Raspberry pi was chosen to be the main controller. Initially, User needs to configure the networking conditions and get the IP address. By the use of IP address, user can login to Rpi remotely and run the crawler.  
* Debugging mode: If there is any kind of unpredictable behaviour from Crawler, and user cannot ssh over Rpi, in that case, user will need to connect a Desktop to Raspberry Pi to examine the Crawler.

### _Software_:  
Here, We introduce you with the algoriths that are programmed into the Crawler.
* Reinforcement Learning: 
* Q-Learning:
* Q-Lamda Learning:

### _References_:  
[click here](https://www.raspberrypi.org/products/raspberry-pi-zero-w/) to get a beginner's tour for Rpi Zero Wireless.   
[click here](https://www.raspberrypi.org/documentation/usage/gpio/) to know more about the GPIO structure of Rpi Family.  
[click here](https://www.raspberrypi.org/documentation/remote-access/ssh/) to get a reference to set up the ssh settings on raspberry pi.  

 


