# Hardware Mini Project: Car Counting with Raspberry Pi

Addison Ogonoski 
ogonoski@bu.edu
U86198710


Thomas Cimino 
tpcimino@bu.edu
U49042173


## Background 

Air pollution contributes to climate change, numerous health defects, and the degradation of the ozone layer (EPA). In order to reduce the negative effects of air pollution, we must understand the sources of such pollution. Understanding traffic trends can provide information on how to curb vehicle-related air pollution in the future. The goal of this project is to image Boston streets near Boston University and count the air-polluting vehicles (i.e. cars, trucks) present over a period of time. This project also aims to resemble projects assigned in professional engineering industry (Hirsch). Our team used a Raspberry Pi and accompanying NoIR camera enabled with Python code and OpenCV libraries to record street video and process each video frame. 

## Code Design and Assumptions
We began this project by connecting the hardware. We installed the Raspbian operating system onto a 16GB micro SD card, which we inserted into the Raspberry Pi. We connected the Pi NoIR camera, and begin writing basic programming to access the camera and save images or record video. To do so, we used the hardware library PiCamera, which provided easy access to the selected camera. We used this library to record video in our final code as well. 
We continued by researching imaging libraries in Python. We selected OpenCV which provided a library of functions aimed at real-time computer vision. OpenCV is free, and provides fast analysis of video frames. The library’s functions are easy to troubleshoot due to the abundance of online tutorials, and it allowed us to use a car classifier, which meant that the program would disregard other moving object in the video. 

* We made the following assumptions when programming the final code:
* The system will only work during daytime hours.
* The system will work best on a straight section of highway running vertically with respect to the video frames. We selected the Mass Pike for our trials.
* The system will operate under fair weather conditions with no precipitation. 
* The acquired data will not be live.
* All vehicles are considered to be “cars” in the final count.

The last functionality we implemented was connecting a laptop to our Pi through SSH using the PuTTY program.  BU’s wifi gave us a bit of trouble with this at first, but we have no connection problems over a mobile hotspot or through a direct local connection.

## Code 
In lines 6-10, our code initializes the Pi Camera and sets its resolution and framerate. Lines 12-16 record a video to the file path shown and display a preview of the video should the system be connected to a display. The OpenCV library function VideoCapture() then breaks the video into frames for analysis in line 19.

![](https://github.com/ogonoski/SeniorDesignMiniProject/blob/master/code1.PNG)

The program then uses the car classifier to identify the car location in each frame, as shown in line 38. A blue and green line are printed on each frame in lines 42 and 43. These lines serve as a reference point for when we count cars. A dot is placed in the bottom, right-hand corner of each car in line 46. When this dot passes through the frame’s region between the two drawn lines, a car is counted using counter. These lines are spaced so that in a video taken from the St. Mary’s bridge, no car’s dot passes through the region more than once. 

![](https://github.com/ogonoski/SeniorDesignMiniProject/blob/master/code2.PNG)

A test of an early version of our analysis program produced the frame shown below with the border lines and car dots displayed visually:

![](https://github.com/ogonoski/SeniorDesignMiniProject/blob/master/edited_frame.jpg)

Should a display be used,  line 52 could be uncommented to display the edited frames, where each car should have a dot and the border lines are shown. In line 53, the total amount of cars present are calculated using counter, which calculates the number of cars present in a single frame. This total count and the frame number of the total count are written to the text file opened in line 25. The video analysis waits for the escape key to be pressed to stop. As an additional feature, our code runs automatically upon booting up the Raspberry Pi system. 

![](https://github.com/ogonoski/SeniorDesignMiniProject/blob/master/code3.PNG)

## Results 
We downloaded one highway video from the internet to test our analysis on. This video, combined with 5 fifteen-second videos we took using our video acquisition code, counted cars to travel through our region of interest for an accuracy of 62%. Approximately 10% of cars were counted as false positives, and the other approximately 28% of cars represent missed detections.

Our file successfully writes the total car count vs. time data to a .txt file. To demonstrate this functionality, we created a graph of cars vs. time for a seven-second window after running our final code. 

![](https://github.com/ogonoski/SeniorDesignMiniProject/blob/master/output.PNG)


![](https://github.com/ogonoski/SeniorDesignMiniProject/blob/master/graph.PNG)

## Future Improvements
We have several recommendations for how to improve our system. While we tested the system by acquiring and analyzing fifteen-second videos, we would like to test the system by taking longer videos under different conditions. For instance, all of our videos were taken in daylight on the St. Mary’s bridge under no precipitation. The short length of the videos is due to the slow processing power of the Pi. A more successful system would be robust and capable of quickly analyzing longer videos for vehicles other than cars (e.g. trucks, trains, etc).

Our system was also only tested with videos taken as cars traveled towards or away from the camera, never across the field of view, under only two frame rates and resolutions. The system could also be more customizable or generalized for different camera resolutions and frame rates. A more accurate classifier could also improve the counting accuracy. An improved system would also be able to analyze live data accessed remotely through Bluetooth or WiFi.

## Individual Contribution 
All work was done with both partners working simultaneously, each contributing to the project fully and equally. 

## References
The basis for our use of OpenCV, our classifier, and a test video file came from the following project (Nantakaew): 
https://raspberrypi4u.blogspot.com/2018/06/raspberry-pi-car-detection-with-opencv.html

## Works Cited
Projects.raspberrypi.org, Raspberry Pi Foundation, projects.raspberrypi.org/en/projects/getting-started-with-picamera/4.

“Air Pollution: Current and Future Challenges.” EPA, Environmental Protection Agency, 22 Mar. 2018, www.epa.gov/clean-air-act-overview/air-pollution-current-and-future-challenges.

Hirsch, Michael. “BostonUniversitySeniorDesign/Hardware-Project-2018.” GitHub, Boston University , github.com/BostonUniversitySeniorDesign/hardware-project-2018/wiki.

Nantakaew, Adun. “Raspberry Pi Projects.” Raspberry Pi Car Detection with OpenCV, 1 Jan. 1970, 
raspberrypi4u.blogspot.com/2018/06/raspberry-pi-car-detection-with-opencv.html.

Shaanhk. “Shaanhk/New-GithubTest.” GitHub, 28 Dec. 2016, github.com/shaanhk/New-GithubTest.


