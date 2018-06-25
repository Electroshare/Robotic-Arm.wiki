# Introduction
Look at readme

# Some details of the kinematic and static of the robot

Here I will explain some basics of robotics in order to modelize the robot and forecast performances.

## Forward kinematic

Denavit Hartenberg

This method is based on a matrix approch (rotationnal and translation matrix) to get the position of the end effector knowing the angle and linear displacement.

The most important thing to me is to set correctly the reference frame and the joint. Once this is done it's really easy to find the Denavit Hartenberg parameters.

Here some explanations : https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters

![p1140345](https://user-images.githubusercontent.com/40203144/41869629-e028bb38-78b9-11e8-83d9-6c08ba48483c.JPG)
![p1140346](https://user-images.githubusercontent.com/40203144/41869630-e1744606-78b9-11e8-8530-d14dffc43bb8.JPG)

## Statics of manipulators

Using the Jacobian matrix we can easily get the torque on each joints.

# Motor detail

![motor_wiring](https://user-images.githubusercontent.com/40203144/41869619-dc4070e2-78b9-11e8-855a-86033148eb5c.jpg)
![motor_size](https://user-images.githubusercontent.com/40203144/41869624-de038626-78b9-11e8-8732-e7b7ff666ae3.jpg)


Motors have the following caracteristic
- reduction 1:522
- no load speed 7rpm
- hall encoder with 11ppr in quadrature
- 50kg.cm
- Commercial link https://fr.aliexpress.com/item/Nouvelle-Arriv-e-DC-12-V-7-RPM-50Kg-cm-Auto-Verrouillage-Vis-Sans-Fin-Moteur/32879825798.html?spm=a2g0s.9042311.0.0.255c6c375lh9qh