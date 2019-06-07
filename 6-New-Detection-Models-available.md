It is very important to mention that the OpenVINO’s latest release (2019 R1) offers a new detection models specialized in inferencing “Driver’s Actions”:

* _driver-action-recognition-adas-0002-decoder_
* _driver-action-recognition-adas-0002-encoder_

Adding these new models to the logic of “Driver Assistance System" will allow us to improve our inferencing accuracy for potentially dangerous situations detection, by complementing driver's behaviors analysis (through Drowsiness/Distraction detection and Facial/Head position Recognition) with information regarding actions not caught by facial recognition models: (e.g) Being able to determine when an "Eye out of the Road" event is caused because of receiving/sending sms (as rootcause).

Currently some of the "Driver's Actions" that can be detected through these new models are the following:
* Drinking
* Doing hair/Making up
* Operating the Radio
* Reaching Behind
* Safe Driving
* Talking on the Phone
* Texting.

Furthermore, the camera angle suggested in the [Intel OpenVINO's guide](https://docs.openvinotoolkit.org/latest/_docs_IE_DG_Introduction.html) show how for using these detection models it is crucial to caught most of the driver's body. Also, the greater the clarity in the image, the greater the action's inferencing confidence (messuared in percentaje).

For further details please check the following [link](https://docs.openvinotoolkit.org/latest/_driver_action_recognition_adas_0002_encoder_description_driver_action_recognition_adas_0002_encoder.html)

