# sign-lang-ml-model
## Abstract
Sign Language Community Project 
This work describes the creation of an SLR system capable of recognizing signs through computer vision and deep learning technologies in real-time to help overcome communication barriers between the deaf and hard-of-hearing and the hearing communities. Due to sign languages being the means of expression and communication used by millions of people, such systems could contribute greatly to accessibility, inclusion, and Human-Computer Interaction (HCI).
For this study, a novel system is created which uses the MediaPipe Hands framework for detecting 21 three-dimensional hand landmarks in real-time on the basis of video feed provided by a webcam. To make sure the output data was invariant under different orientations of hands or distances from the camera, each landmark detection was made relative to the location of the wrist joint. Then, the resulting values were flattened into a 42-dimensional feature vector.
CNNs developed via TensorFlow and Keras frameworks were chosen to recognize hand signs as they demonstrated success in capturing complex spatial hierarchies, which helps the algorithm distinguish signs based on small differences in geometry of hand poses.
A specially crafted dataset containing 24,000 samples of labeled hand gesture images across varied lighting and orientation settings was gathered in order to increase generalization capabilities of the proposed solution. The dataset was then split into training and validation sets in an 80-20 ratio, resulting in 19,200 training samples and 4,800 validation samples. Training was performed across 100 epochs with a batch size of 180 using Adam optimization method and categorical cross entropy as the loss function. Convergence to training accuracy of 90.60% and validation accuracy of 71.12% were obtained.
In conclusion, this project proves that it is possible to combine landmark features with deep learning methods in order to efficiently recognize sign language.











