# First approach

In order to realize inference regarding driver behavior, in first place, we implement face recognition models within OpenVINO's toolkit, that result to be very usefull for face detection due to their great accuracy. 

It is important to highlight that currently the facial landmarks detection model included in OpenVino's toolkit (facial-landmarks-35-adas-0001) presents some detection limitation for facial movement recognition. Instead, we decided to integrate it to an external model, by implementing "dlib’s facial landmarks detector".

From this point, we separete the face recognition into two processes: First this we use OpenVINO's models for defining a "face ROI" (Region of Interest); in second place, we use this face ROI to identify certain facial landmarks as points of interest, with the external model, that will allow us to calculate eye/mouth movement. 

By using these points of interest -6 for each eye and 6 for the mouth- we are able to calculate what is called 'Eye Aspect Ratio (EAR)' that provides us two (2) values for eye/mouth open or close respectively. Those values will be crucial for detecting and notifying about what we have defined as "Drowsiness Detection".

## Drowsiness state detection





