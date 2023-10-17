## Pyaudio installation fails
`ERROR: Could not build wheels for pyaudio, which is required to install pyproject.toml-based projects`
* On mac: `brew install portaudio`
## Model loading (vision.py)
I modified line 25 from 'yolov3-tiny' to 'yolov3' because I only had the weights and configuration files for the latter. 
## Reading lines from a file: On line 39 of vision.py
I got an error related to encoding. I specified 'utf-8' encoding to resolve the issue.
## Face recognition (in vision.py)
The XML file for face cascades was not found in the 'models' folder. Students will need to download it separately. You can provide a link to the relevant pre-trained cascades, such as those available here: https://github.com/opencv/opencv/tree/master/data/haarcascades