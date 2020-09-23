# Installation on Raspberry Pi


* Install Ros Melodic on Rasberry Pi according to the guide at [https://serge-m.github.io/ros-experience.html](https://serge-m.github.io/ros-experience.html).
  Alternatively one can use ROS Kinetic from [ubiquity image](https://downloads.ubiquityrobotics.com/pi.html). That may imply some changes in the installation procedure.

* `sudo apt install -y libatlas-base-dev libhdf5-dev libhdf5-serial-dev libjpeg62 git`


* We will work in a [virtual environment](https://docs.python.org/3.6/tutorial/venv.html) for python to keep the system python clean.
We will call our environment `py3` to note that we use python version 3.
```
sudo apt install python3-venv
cd ~/robocar/
python3 -m venv py3
source py3/bin/activate
pip install --upgrade pip
```


* Installing requirements. To avoid building python packages from sources on Raspberry we will try to use precompiled version
for Raspberry from piwheels.org.
```
mkdir -p $HOME/.config/pip/
echo -e "[global]\nextra-index-url=https://www.piwheels.org/simple\n" >> $HOME/.config/pip/pip.conf
```
Actual installation:
```
pip install cython wheel
pip install rospkg tensorflow pillow
```

* Installing required ROS packages
```
sudo apt install ros-melodic-ackermann-msgs ros-melodic-rosserial-python
```

* Get the code
```
git clone https://github.com/serge-m/sergem_robocar.git robocar
cd robocar
git submodule update  --init
```

* Create ROS workspace, build and activate the development environment.
```
source /opt/ros/melodic/setup.bash
cd ~/robocar/catkin_ws/
catkin_make build
source devel/setup.bash
```

Now one can run the code of the robocar.



# Installation of Arduino firmware
The Arduino (or compatible controller) is used as a proxy between hardware (servos, ESC), radio receiver and ROS on Rasbperry.
It is connected to the Raspberry via USB cable. At the same time the Arduino can be connected to any other computer for installation
and debugging.

Connect the Arduino to your computer, launch Arduino IDE, open `catkin_ws/src/pwm_radio_arduino/arduino/pwm_radio_arduino`
and upload it to the arduino.

From that moment you should be able to control your car via radio. (TODO: check, maybe you need to run the next section first)




# Launching the robocar software stack

## Preparing NN model
To launch the robocar software stack you need to prepare a machine learning model that controls the steering.
You can either train it yourself or use the pretrained one.

### Pretrained models

* 2019-12-03 [linear_20191203_aug2_fliplr_relu4dense_moredata.model](https://yadi.sk/d/gQXnkZ2WyhVaow) - model from the Berlin Robocar competition 2019


## Launching
 

To start the stack without the AI driver:
```
roslaunch ./scripts/robocar_record.launch
```

To start the stack with AI driver:
```
roslaunch ./scripts/robocar.launch
```


## Control modes
The car is controlled by radio (via RC receiver) and AI driver. 

If the radio is completely off the car stops. It's a protection against running away.
Arduino determines if the radio is on by checking voltage on one of the pins. 
That pin is connected to the power supply of the radio receiver. 


If the radio is on and all the controls are on "idle" state then the controls from the AI driver are used.

If the radio is on and radio controls are non-default, then the signal from radio is used.
 
# Camera setup
To achieve good results you may need to configure your Raspberry Pi camera. Launch the robocar stack, open the preview for
the camera, camera settings and adjust the camera parameters so that the image looks natural (not too dark, not too light, not blurred, etc...)

Preview images from raspicam:
```
rqt_image_view
```

Set up camera parammeters with
```
rosrun rqt_reconfigure rqt_reconfigure
```

Save parameters to a file. By default the `robocar*.launch` files use `catkin_ws/src/robocar_config/camera_settings.yaml` as a config for camera.
You can either overwrite it with your settings, or create your own launch file.

To load custom camera parameters manually from file run
```
rosrun dynamic_reconfigure dynparam load /raspicam_node your_camera_settings.yaml
```

# Steering and speed range
The AI driver uses ranges [-1, 1] for steering and speed control. The RC car uses PWM values for the same purpose.
Steering translator node is converting the [-1, 1] to the values of PWM.

To tune steering angles and speed range change the corresponding parameters of translation using rqt_reconfigure:
rosrun rqt_reconfigure rqt_reconfigure


## Checking data values
To understand if everything works correctly one can plot the values of the steering :
```
rqt_plot
```

or (for /pwm_radio_arduino/driver_pwm)

```
rostopic echo /pwm_radio_arduino/driver_pwm
```

# Possible issues

## libhdf5_serial error while runnign AI driver

`ImportError: libhdf5_serial.so.100: cannot open shared object file: No such file or directory`
Try to install h5py with a fixed version of HDF5:

  ```
  pip uninstall h5py
  HDF5_VERSION=1.8.16 pip install --no-binary=h5py h5py
  ```


## load_img from keras or Pillow load empty (black) image

Script for reproducing:
```python
from keras_preprocessing.image.utils import load_img, img_to_array

from io import BytesIO
import numpy as np

from PIL import Image, ImageFile

ImageFile.LOAD_TRUNCATED_IMAGES = False

with open("za.jpg", "rb") as f:
    d = f.read()
p = load_img(BytesIO(d))
print(p.getdata()[0])
```

Prints `(0,0,0)` - black pixel

**Solution**
update pillow. Version 6.1.0 doesn't work
Version 6.2.1 works
 
