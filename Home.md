Welcome to the sergem_robocar wiki!

<a href="http://www.youtube.com/watch?feature=player_embedded&v=xK2RTwvaCCo
" target="_blank"><img src="http://img.youtube.com/vi/xK2RTwvaCCo/0.jpg"
alt="Video: Robocar driving autonomously" width="640" height="360" border="10" /></a>



# Architecture

This is a modified version of the donkeycar rewritten with ROS.
![serge-m robocar architecture](img/sergem-robocar-diagram.svg)

The Robocar runs on [Robot Operating System](https://www.ros.org/) (ROS).
I use Ubuntu 18 with ROS Melodic. 
The original version was based on  [Ubiquiti ROS Kinetic image preinstalled ROS](https://downloads.ubiquityrobotics.com/pi.html).

The system consists of the following nodes.
* `raspicam_node` - captures the images from Raspberry Pi camera and publishes to a ROS topic
* `ai_driver` - takes the image and produces steering and throttle values. The values are normalized. The range is (-1, 1).
* `steering_translator` - an auxiliary node that converts normalized steering to PWM signal for the servos.
* `arduino bridge` - listens to the converted steering topic and publishes the data to the arduino via serial port (USB). In addition it serves as a bridge for the PWM signals captured by arduino from RC-receiver.
* Arduino sketch takes care of several things:
    * measuring PWM signal from RC-receiver,
    * publishing this received PWM to ROS
    * listening for PWM commands produced by `ai_driver` and translated by `steering_translator`
    * listening for a special topic that controls which PWM to use (one from radio or one from `ai_driver`)
    * shuts down throttle if there is no RC signal (safety measure)

# Minimum required knowledge
* Hardware setup
  * Basic electronics
  * Optional - soldering
* Software setup
  * Linux basics
  * Python
  * [Python virtual environments](https://docs.python.org/3.6/tutorial/venv.html)
  * ROS basics
  * How to upload firmware to Arduino
  * Yaml
* AI training
  * Python
  * Jupyter Notebooks
  * Keras/Tensorflow
  * Basic deep neural networks
* Development of Arduino firmware
  * Arduino Programming
  * C++
* Development of the core functionality
  * ROS
  * C++
  * Python


