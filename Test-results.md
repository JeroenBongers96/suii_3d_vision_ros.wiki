# Test Results

The [suii_3d_vision_ros](https://github.com/JeroenBongers96/suii_3d_vision_ros) code has been tested and is compared with the test results from [2D_Camera_Accuracy_Test](https://github.com/RoboHubEindhoven-User/suii/wiki/Camera_accuracy_test-results). Before testing a testplan has been written. This testplan can be found in the Design_Doc file in the [docs](https://github.com/JeroenBongers96/suii_3d_vision_ros/tree/master/docs) folder.

## Accuracy X,Y,Z and Theta
### Axis
![Axis accuracy results](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_axis.png) ![Axis](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Axis.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |14.04          |1.21           |
|Standard deviation Y [mm]         |40.93          |0.98           |
|Standard deviation Z [mm]         |-              |0.15           |
|Standard deviation Theta [degrees]|-              |2.60           |

3D-vision results in a better accuracy for the X and Y direction. In 2D-vision, the problem for the Axis was the shiny surface of the object, which influenced the results. With the IR approach of the 3D-vision camera, this isn’t a problem anymore. The z direction results in great accuracy due to the stable PCD results of the camera because of the objects color. Due to the bigger length in rate with the width the theta is good.

---

### Bearing
![Bearing accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_bearing.png) ![Bearing](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Bearing.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |0.89           |0.92           |
|Standard deviation Y [mm]         |1.38           |0.55           |
|Standard deviation Z [mm]         |-              |0.38           |
|Standard deviation Theta [degrees]|-              |-              |

The results of the 2D and 3D-vision solution are approximately the same. In the X direction 2D scored better, where 3D scored better in the Y-direction. For 2D-vision, the advantage of this object is that it also contains a black ring on the surface. For 3D-vision, the advantage of this object is that is has also a silver ringed part on the surface. The standard deviation in the Z direction is great due to the objects flat surface. The Theta isn’t measured because it is a round object, meaning it isn’t important how the robot will grab the object. 

---

### Bearing box
![Bearing box accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_bearing_box.png) ![Bearing box](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Bearing_box.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |9.79           |0.38           |
|Standard deviation Y [mm]         |8.95           |1.60           |
|Standard deviation Z [mm]         |-              |0.34           |
|Standard deviation Theta [degrees]|-              |11.92          |

The conclusion for this object is the same as the axis in the X, Y and Z direction. The theta in comparison with the axis, is worse. This is because of the shape of the object. The shape of the bearing box is almost like a square, meaning a difference in the PCD in the length or width, will influence the theta more than with a more rectangle like shaped object.

---

### Big black profile
![Big black profile accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_big_black_profile.png) ![Big black profile](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Big_black_profile.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |0.86           |10.89          |
|Standard deviation Y [mm]         |0.86           |2.18           |
|Standard deviation Z [mm]         |-              |0.12           |
|Standard deviation Theta [degrees]|-              |1.16           |

The 3D-vision resulted in a worse accuracy in the X and Y direction. This is due to the working principle of the 3D-camera. The black/ dark material of the object will absorb the IR-light, making these object more instable for getting a smooth PC. The Z direction has a good result, due to the flat surface of the object. The theta has a good result due to the rate between the length and the width of the object.

---

### Big nut
![Big nut accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_big_nut.png) ![Big nut](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Big_nut.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |0.83           |0.90           |
|Standard deviation Y [mm]         |0.71           |0.74           |
|Standard deviation Z [mm]         |-              |0.16           |
|Standard deviation Theta [degrees]|-              |-              |

The results between 2D and 3D-vision are approximately the same. The 2D-vision scored a bit better due to the dark surface of the object. Due to the flat surface of the object, the Z direction has stable accuracy results. The theta isn’t calculated because of the six equal sides of the object. The six sides enable the gripper to pick the object in multiple ways so the rotational precision is less important.

---

### Distance tube
![Distance tube](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Distance_tube.png)

The distance tube was not recognized by the segmentation algorithm with the current filter values. The object is too small to be detected and is seen as table (showed in image below). This could be solved when YOLO is fully integrated and other, more aggressive, filter values can be used. By now there is no data that can be compared with the 2D vision test results.

![Distance tube error](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/distancetube_z_35.png)

---

### Motor
![Motor accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_motor.png) ![Motor](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Motor.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |1.92           |4.86           |
|Standard deviation Y [mm]         |3.29           |1.49           |
|Standard deviation Z [mm]         |-              |2.50           |
|Standard deviation Theta [degrees]|-              |9.74           |

The 3D-vision solution scored worse in the X direction and the 2D-vision solution scored worse in the Y direction. Because of the asymmetric shape of the motor, the place on the table and the rotation of the object, determines the measured length of the object. Due to the changes in length, the CenterPoint of the X and Y will change. Depending on how the object is placed under the camera, determines in which direction is the biggest offset. Expected is that with the 2D-vision, the motor is rotated 90° compare to the 3D-vision solution measurements. Due to the shape and the color of the object, also the Z direction is influenced badly. The closer the motor came to the camera, the more PC data we got from the motor Figure 1, the more of the round shape was found, changing the surface for the Z direction.

---

### R20
![R20 accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_r20.png) ![R20](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/R20.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |0.87           |3.10           |
|Standard deviation Y [mm]         |1.44           |1.63           |
|Standard deviation Z [mm]         |-              |0.63           |
|Standard deviation Theta [degrees]|-              |4.88           |

The 3D-vision solution shows to get worse results compared to the 2D-vision solution. This is due to the black material of the object. Giving 2D-vision an advantage and 3D-vision a disadvantage. The height in z differs also due to the black material. When the object gets closer to the camera, it sees more of the object. Because it is a round black tube, the software will see more of the round shape, changing the center in the Z direction. The theta differs due to the black material and the small and almost square size of the object. 

---

### Small aluminum profile
![Small aluminum profile accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_small_aluminum_profile.png) ![Small aluminum profile](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Small_uluminum_profile.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |8.45           |0.58           |
|Standard deviation Y [mm]         |1.42           |0.52           |
|Standard deviation Z [mm]         |-              |0.05           |
|Standard deviation Theta [degrees]|-              |0.79           |

The 3D-vision solution scored better with the small aluminum profile compared to the 2D-vsion solution. This is due to the color of the object, giving the 3D-vision solution an advantage and the 2D-vision solution a disadvantage. The Z direction scored well due to the flat surface of the object and the clear PCD due to the color of the object. The Theta is good due to the shape of the object.

---

### Small black profile
![Small black profile accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_small_black_profile.png) ![Small black profile](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Small_black_profile.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |-              |6.47           |
|Standard deviation Y [mm]         |-              |0.67           |
|Standard deviation Z [mm]         |-              |0.15           |
|Standard deviation Theta [degrees]|-              |0.63           |

Since RoboHub Eindhoven didn’t test this object, the result aren’t compared. The standard deviation in the X direction is 6.47 mm. This is due to the color of the object. Since the object lay in the x direction, the camera had a hard time seeing the whole object in the X direction, resulting in fluctuating outcomes. The Z is well due to the flat surface of the object. The theta is good due to the size of the object.

---

### Small nut
![Small nut accuracy test](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Accuracy_test_small_nut.png) ![Small nut](https://github.com/JeroenBongers96/suii_3d_vision_ros/blob/master/images/Small_nut.png)

|                                  |2D-vision Error|3D-vision Error|
|---                               |---            |---            |
|Standard deviation X [mm]         |0.98           |0.81           |
|Standard deviation Y [mm]         |1.31           |0.31           |
|Standard deviation Z [mm]         |-              |0.77           |
|Standard deviation Theta [degrees]|-              |-              |

The small nut resulted better in the 3D-vision solution, due to the shiny glance of the surface of the object. The Z direction is good due to the flat top surface.

---