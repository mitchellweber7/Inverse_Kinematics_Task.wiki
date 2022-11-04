Part 1.
The file called ar_ik_task.cpp handles part 1. It prints the calculated angles q(0), q(1) and q(2) and inputs them into the forward kinematic function to check the result. It is assumed that joint q(1) and q(2) can move from $-\pi$ to $\pi$ and q(0) can move from 0 to $\pi$ so it dose not go through the ground. Based on the forward kinematics equation, the robot digram. I am using an optimization library from Eigen that implements the Levenberg–Marquardt algorithm to use the least squares method to find a solution for the joint angles. This library requires a definition of a struct that implements a functor. I got a generic definition of this from an example, it can solve for a vector of arbitrary length, in this case it's 3 for the 3 angles.

<img src="https://github.com/mitchellweber7/Inverse_Kinematics_Task/blob/master/planar_robot.jpg" width=25% height=25%>

Part 2.
The API code is in ar_ik_api.cpp where an example of using the API is in user.cpp. The API contains functions for calculating the inverse kinematics based on the goal in an Eigen Transformation object, the forward kinematics based from three input angles, graphing the error values by iteration and timing the inverse kinematics function. 

Part 3.
The way this code could be used is by setting up a control loop program, then calling the inverse kinematic function when a new input occurs. The new Cartesian space input is converted to joint angles, which can be sent to the motor controllers to initiate the movement. The drawback of an iterative algorithm is that the program must wait for the iteration to stop. If converging on the solution takes a long time, or it does not converge at all then the robot may not move in time. This depends on the frequency of new inputs into the system. The IK algorithm could be timed and have a stop condition based on the timer.

Some common use cases for offline use may be analysing statistics about the iterations, graphing the errors, checking the time it takes to solve. The real-time use considerations would be to optimise it's run time, record statistics or adjust the error stop condition, just to name some examples. For real-time use it may be desirable to make the program into a ROS node that subscribes to a signal for doing the IK calculation and then publishes the resulting angles.
