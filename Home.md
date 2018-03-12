Welcome to the ECE387-Midterm wiki!

ECE 387 Midterm
Alex Tutkovics

For my project, I connected my Raspberry Pi 3 Model B to a webcam and a servo motor.  My goal was to have the webcam track the user’s face.  I found a project online that was similar to what I wanted to do. The main problem I had, was I was not familiar at all with my Raspberry Pi nor was I familiar with Python.
  
Once I became familiar with both, it was time to download a library called openCV.  OpenCV already had functions that could be called to connect my Raspberry Pi to a webcam.  After the lengthy process of downloading and installing openCV on my Pi, I had to learn how to control servo motors using Python.  I did this through many video tutorials, including the second link listed in references. 

Once all the setup was done, it was time to connect the servo and webcam accordingly. The servo is connect straight to the Pi using male-to-female wiring.  While the webcam is connect via USB.  

![](http://www.toptechboy.com/wp-content/uploads/2015/06/Raspberry-Pi-Servo.jpg)
  
Next I had to modify the base code to fit my specifications.  The base code had a function that would have the camera scan side to side until it found a face, the issue with this is it made the servo motor move in a clunky fashion.  To try and prevent the clunky aspect of it, I also altered the speed at which the motor increments after each scan.  This makes the servo move in faster increments, which got rid of the stutter issue I had.

I also made it so that when a face is detected, it slows down the increment speed.  I did this because I would run into an issue where the camera would overshoot the face once it was detected, but with a slowed down increment speed, the camera zeros in on the face a lot more efficiently.



References
openCV
[openCV-Link](https://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/)
Servo
[Servo-Link](http://www.toptechboy.com/raspberry-pi/raspberry-pi-lesson-28-controlling-a-servo-on-raspberry-pi-with-python/)
Base Project
[BaseProject-Link](http://www.instructables.com/id/Face-Tracking-Desk-Fan/)
