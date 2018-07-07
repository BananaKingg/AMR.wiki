# Maze Project

![](https://fbe-gitlab.hs-weingarten.de/mat-iki/amr-mat/raw/master/.img/tier_z.png)

***

# Table of Contents
1. [Chosen approach](#chosen-approach)
2. [Useful Links](#useful-links)
3. [Useful Commands](#useful-commands)
4. [Useful Tools](#useful-tools)

***


# Chosen approach [\[Top\]](#table-of-contents)

- Turn towards goal pubished on ```/maze_goal_master```
   - To do so: get orientation of bot (transform quaternion to euler coordinates from ```/odom```) -> angle1
   - Get orientation of goal to origin (```numpy.arctan2```) of goal -> angle2
   - Turn bot until both values (angle1 & angle2) are the same
- check if any obstacle is in the way (smaller distance at the sides accepted than at the front)
- if no obstacle: drive untill one is reached and remember the position of the obstacle for circle detection
- to overcome obstacle:
   - go through laserdata until a jump in distances between two following values is found
   - take the angle of the greater distance (= edge of obstacle) and distance value of scanner to calculate a new goal point
      - [![Calculate coordinates of new point](/uploads/e193eec9eb00b984cbb22e917fa2b987/calculate_coordinates_of_new_point.jpg "Calculate coordinates of new point")](/uploads/e193eec9eb00b984cbb22e917fa2b987/calculate_coordinates_of_new_point.jpg)
      - The sought point can be calculated by taking the `x-coordinate of the current position + side A of triangle` and analogously for the y-coordinate
   - as long as no new obstacle is in the way: drive
- repeat these steps 
- saving a position checks if that position has already been visited; if so:
   - orient to goal from publisher and remember orientation
   - save `total_angle_turned`
   - as long as `total_angle_turned < 360`:
      - turn untill you can drive
      - drive untill next obstacle and turn again


# Useful Links [\[Top\]](#table-of-contents)

* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [VIM Cheatsheet](https://vim.rtorr.com)
* [Python Glossary Codeacademy](https://www.codeacademy.com/articles/glossary-python)

Ros Wiki:
* [ROS Packages](http://wiki.ros.org/Packages)
* [ROS Nodes](http://wiki.ros.org/Nodes)
* [Parameter Server](http://wiki.ros.org/Parameter%20Server)
* [ROScore](http://wiki.ros.org/roscore)
* [ROS Environment Variables](http://wiki.ros.org/ROS/EnvironmentVariables)


# Useful commands [\[Top\]](#table-of-contents)

## Reset gazebo
```
rosservice call /gazebo/reset_world
rostopic pub /mobile_base/commands/reset_odometry std_msgs/Empty "{}"
```
For some reason the orientation values seem not to reset with ```ctrl + r``` or ```ctrl + shift + r```, but ~~restarting gazebo~~ ```rostopic pub /mobile_base/commands/reset_odometry std_msgs/Empty "{}"``` does the trick here


# Useful Tools [\[Top\]](#table-of-contents)

## Debugging Tools
- rqt_console `rqt_console`
- rqt_graph: `rosrun rqt_graph rqt_graph`
- RViz: `rosrun rviz rviz`
- ipython:
	- Terminal: `ipython`
	- Code: `import ipdb; ipdb.set_trace()`


