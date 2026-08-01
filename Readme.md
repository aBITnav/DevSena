
# ACCIDetect ![CI status](https://img.shields.io/badge/build-passing-brightgreen.svg)
<h3><b>AI based accident detection system</b></h3>

We are providing a system to integrate with the CCTV cameras of roads and provide a quick response to accident victim<br/>

Accident happens + facts x number of death due to road accident happens y% die due to late response by the tespective authority
People fear+ many places like highway there are no people to make a complain neither police
There are CCTV installed but very few people are assigned to very large recordings
We are providing a system to integrate with the CCTV cameras of roads and provide a quick response to accident victim
Computer Vision with deep learing is used on a dataset of about 1000 road accidents.
We were suggested to include more features to it such as using the same for robbery detection,fire etc

## Technologies Used

* **Tensor Flow**

## Installation


### Requirements
* Android 5.0 and higher
[Get the app here](https://drive.google.com/open?id=1XwSxOZ09ntXjW8ngqldEI5Z8WpLnH05)


## WorkFlow
* The data set is resized,added in to a vector,normalised between values of 0 and 1,convoluted pooled ,flattened ,to extract the important featured and reduce rhe vector size of the input.
* We have used a normal CNN and aiming to use better algorithm such as resNet to improve the accuracy
* The cleaned data is fed in to a neural network to classify if an accident has happened or not



## System Documentation

### Machine Learning Architecture
The core of our accident detection system is based on Computer Vision and Deep Learning techniques.
- **Data Preprocessing:** Input images from CCTV feeds are decoded, converted to RGB, and resized to a standard dimension (e.g., 224x224). Image augmentation techniques (rotation, zoom, shifts, shear, and flips) are applied during training to improve the model's robustness.
- **Model Architecture:** The system employs Convolutional Neural Networks (CNNs). We extract spatial features using convolution and pooling layers. Currently, we utilize a custom CNN, but our roadmap includes transitioning to advanced architectures like **ResNet50** to achieve higher accuracy through deep residual learning.
- **Classification:** The extracted features are flattened and passed through dense fully connected layers. The final output layer uses softmax/sigmoid activation to classify the event into categories such as Accident, Fire, Flood, or Robbery.

### LLM Architecture
To enhance the system beyond visual detection, we plan to integrate Large Language Models (LLMs) to provide rich, context-aware reporting and automated alerting.
- **Contextual Analysis & Reporting:** When an incident is detected by the CV model, the LLM will generate a human-readable, detailed description of the scene. It interprets structured data (incident type, time, location, severity estimation) to produce an actionable narrative.
- **Automated Dispatching:** The LLM can automatically draft alert messages for emergency services (Police, Fire Department, Ambulance) and prioritize them based on the severity of the incident detected.
- **Querying & Insights:** First responders or operators can interact with the system via a natural language interface powered by the LLM, enabling them to quickly request information about historical accident trends or specific incident logs.

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
Please make sure to update tests as appropriate.

## The Team
* [Abhinav Jha](https://github.com/aBITnav)
* [Nizdain Ahmed](https://github.com/nizd)
* [Shubham Jha](https://github.com/shubhamjha15)
* [Sanket Agarwal](https://github.com/xterm-hackslash)



