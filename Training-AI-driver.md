1. [Collecting data](#collecting-data)
2. [Software setup](#software-setup)
3. [Preprocessing](#preprocessing) - converting data from rosbag to CSVs + images
4. [Training neural network](#training-neural-network)

The AI driver is based on a convolutional neural network that is trained in a supervised setup. The input of the NN
is images from the camera. The output is steering angle and speed.

Normally one would collect the data using the hardware at hand. Alternatively one can start with some preprocessed data
and skip to the last part



## Collecting data 
Data collection is required for training an AI driver node that controls the car in autonomous mode.
For data collection you need to [setup your car](Setup.html), remote control and start rosbag recording.
Then you have to drive the car on a track manually. 
The recorded images, steering and throttle values will later be used for training a neural network.


### Recording data via terminal

Run required nodes with
```
roslaunch ./scripts/robocar_record.launch
```

Start recording of camera data and steering data:
```
rosbag record --split --duration=180s -o robocar_recording_ /raspicam_node/image/compressed /pwm_radio_arduino/control_result
```


### Recording data via UI
Use the corresponding commands in the [UI](Web-UI.html)


## Software setup
The process of preprocessing and NN training requires a lot of computation.
It's better to run it on a normal computer, not raspberry pi. Follow the same installation steps as for raspberry.

Activate the development environments:

```
source catkin_ws/devel/setup.bash
source py3/bin/activate
```

Install the dependencies
```
pip install -U pandas opencv-python pyyaml pycrypto rospkg gnupg jupyter plotly
```

Run Jupyter
```
jupyter notebook --port 9999
```



## Preprocessing
On this step we convert the recorded data from rosbag format to separate images and CSV files to make it available for the
standard data loading in Keras.

Place the recorded rosbags in `catkin_ws/src/ai_pilot_keras/scripts/bags`.


Open and run jupyter notebook from `catkin_ws/src/ai_pilot_keras/scripts/extract_from_rosbag_multiple.ipynb`

Alternatively one can try to use command line converted (may be obsolete):
```
./extract_from_rosbag.py -rb PATH_TO_ROSBAG -d OUTPUT_DIRECTORY
```


## Training neural network

### Some preprocessed data to start with

* [sergem_robocar_20191003_v3](https://yadi.sk/d/BL9948a4K9lKJw)
* [sergem_robocar_20191106](https://yadi.sk/d/Elce3X5ecgctDg)
* [sergem_robocar_20191127](https://yadi.sk/d/r4hCJQXwDqOwvA)
* [sergem_robocar_20191202](https://yadi.sk/d/c0QAxwun7jD8DQ)


### Actually training
Use `catkin_ws/src/ai_pilot_keras/scripts/train_nn.ipynb` notebook for network training.


