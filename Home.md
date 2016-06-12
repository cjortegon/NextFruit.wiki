# Welcome to the Next Fruit wiki!

## About this project

This is an academic project witch can be adapted for industrial use. It is under development by Juan D. Cuero and Camilo J. Ortegón, students in Software Engineering from Icesi University (Cali, Colombia), supervised by the professors Carlos A. Arce Ph.D. and Luis E. Múnera Ph.D.

### Motivation

In the context of finding an alternative from TICs to improve the quality in the process of selection and classification of strawberries in Colombian fruit industry, this project has born. This aims to eliminate human error and reduce physical contact with the fruit.

### Objective

Design, implement and test models of quality assessment strawberries existing algorithms based on artificial intelligence, according to a set of parameters obtained using artificial vision.

### Design paradigm

As this project is intended to be reused in the development of other pieces of software, it has been developed under the methodology of reuse and compatibility. To be reused, every important component from the processing system is independent from the visual implementation, and the MVC design paradigm is followed tightly. Data models used are fully compatible with Weka, witch is a Data Mining Software in Java.

### Modules

#### Calibration
To identify the relationship between the colors perceived by the camera used to take pictures in specific conditions of light, and the relationship between the number of pixels at a constant distance using the international unit system, in this case centimeter.

#### Computer Vision
The purpose of this module is to abstract the characteristics of each case of study and facilitate the understanding of data using interactive graphs where he can visualize the different types of measurements applied to the fruit.

#### Machine learning
This module generates files in ".arff" format that can be processed by Weka visual interface. These files contain the abstraction of characteristics from each fruit in numeric values.

#### Classification
After processing data in Weka, you can use this module to load new cases and test if your classification model works properly.

## Views from the software

![](https://dl.dropboxusercontent.com/u/13898729/github_wiki/nextfruit/calibration1.png)

Calibration Module

![](https://dl.dropboxusercontent.com/u/13898729/github_wiki/nextfruit/characterization2.png)

Analyzing data with Characterization Module

![](https://dl.dropboxusercontent.com/u/13898729/github_wiki/nextfruit/characterization3.png)

Creating matching colors with Characterization Module

![](https://dl.dropboxusercontent.com/u/13898729/github_wiki/nextfruit/characterization4 .png)

Showing color statistics

![](https://dl.dropboxusercontent.com/u/13898729/github_wiki/nextfruit/classification3 .png)

Classifying a new case