# R2 Uppity Spinner Installation

![Boards](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Boards.jpg)

## Uppity board

![Uppity](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Uppity.png)

* ABC Logic is 5 pins. Starting from the top: Ground - A - B - C - Ground
* Serial header can only receive. There are two headers to allow you to daisy chain devices. 
* Do NOT supply 5V to the board. Power should only be applied to the board via the 12V terminal or the USB connector. The Uppity board can supply 5V 5A to other boards. Two extra screw terminals are provided should you wish to use them.

## Rotary board

![Rotary](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Rotary.jpg)

## Step #1

![Step1](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Step1.jpg)

* Secure your 12V supply wire using the screw terminal. Not powered.

## Step #2

![Step2](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Step2.jpg)

* Connect the USB cable to the board. Leave the other end of the USB cable disconnected.

## Step #3

![Step3](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Step3.jpg)

* Using one screw gently tighten the board so that it stands straight. Do NOT over tighten the screw. The USB cable can torque the board and break some solder joints.

## Step #4

![Step4](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Step4.jpg)

* Connect the ribbon cable

## Step #5

![Step5](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Step5.jpg)

* Connect the top/bottom limit switches

## Step #6

![Step6](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Step6.jpg)

* Connect the lifter motor as marked on the board. White wire on top. Red wire on bottom.

## Step #7

![Step7](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/Step7.jpg)

* Connect the other end of the USB cable to your computer and connect your 12V supply.

## Calibration

![Calibration](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/gifs/psc.gif)

* Open a Serial Terminal on your computer and connect at 115200 baud to the board.
* Type #PSC and hit Enter
* If the board responds with Invalid. Try again.

[![Calibration](https://i.vimeocdn.com/video/1562251310-677779490366f67cc1164a10624823a7ebb599adc6b72c53742bd9929c1a936f-d?mw=1000&mh=1778&q=70)](https://vimeo.com/778424001)

## Commands

![PS0](https://raw.githubusercontent.com/reeltwo/R2UppitySpinnerV3/main/images/gifs/ps0.gif)

* Now you should be able to send it commands like :PS0
* For full list of commands check-out https://github.com/reeltwo/R2UppitySpinnerV3