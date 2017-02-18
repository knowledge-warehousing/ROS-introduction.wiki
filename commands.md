##配置

配置账户需要输入的

`rosdep update`


将ros包的环境加入到当前控制台

`source ./devel/setup.bash`

将ros环境加入到当前控制台的环境变量

`source /opt/ros/indigo/setup.bash`

获取所有已安装ROS软件包列表清单

`rospack list`


编译

`catkin_makecatkin_make install`


编译工程

`catkin_make`

看依赖

`rospack depends1 beginner_tutorials`

切到包中

`roscd beginner_tutorials`


输出包的安装目录

`pwd`


创建功能包 

`catkin_create_pkg package-name`


在roslaunch中请求输出详细信息

`roslaunch -v package-name launch-file-name`



在控制台中设置所有节点的输出

`roslaunch -screen package-name launch-file-name`



新窗口中显示数据

`加入前缀， launch-prefix=“xetrm-e”`
`xterm -e rosrun package node`



更换节点名

`rosrun turtlesim turtlesim_node turtle1/pos:=tim<remap from="org-name"to "new-name">`




##操作


运行核心程序

`roscore` 



运行某一个节点

`rosrun turtlesim turtlesim_node`



## 调试

查看当前系统运行情况的动态图形

`rosrun rqt_graph rqt_graph`



问题检查

`roswtf`



查看/rosout消息

`rqt_console`



查看参数列表

`rosparam list`

查看参数值

`rosparam get param_name`

设置参数

`rosparam set param_name`

`<param name="distro" value="blue">

## ROS node



完全删除已经运行完毕节点的记录

`rosnode cleanup`



获取特定节点的信息

`rosnode info node-name`








查看发布到某个话题上面的图形

`$ rosrun rqt_plot rqt_plot`









## ROS topic

查看消息类型

`$ rostopic type /turtle1/cmd_vel`

`你应该会看到:geometry_msgs/Twist`



将数据发布到某个正在广播的话题上

`rostopic pub topic [args]`



查看在某个话题上发布的数据

`rostopic echo [topic]`

示例代码：

`rostopic echo /turtle1/cmd_vel`

查看tf tree
`rosrun rqt_tf_tree rqt_tf_tree`

列出当前发布的话题

`rostopic list -v`

查看frame id

`rostopic echo /first -n 1 --noarr 找到frame id`

查看更多信息

`rostopic info topic-name`

`rostopic echo topic-name -n 1 --noarr`



使用命令行发布数据

`rostopic pub -r rate-in-hz topic-name message-type message content`



查找使用某消息的话题

`$ rostopic find /message_type: `



## ROS messages

查看消息的详细情况

`$ rosmsg show geometry_msgs/Twist`

```
    geometry_msgs/Vector3 linear
    
      float64 x
    
      float64 y
    
      float64 z
    
    geometry_msgs/Vector3 angular
    
      float64 x
    
      float64 y
    
      float64 z
```



`$ rosmsg list: This lists all message`

`$ rosmsg package [package_name]: This lists messages in a package`



## ROS services

```

    rosservice list         输出可用服务的信息
    
    rosservice call         调用带参数的服务
    
    rosservice type         输出服务类型
    
    rosservice find         依据类型寻找服务find services by service type
    
    rosservice uri          输出服务的ROSRPC uri
```





## ROS bags



录制

`$ rosbag record  topic_name -o bag_name`

 We can also record all topics using the -a argument.`

播放
`$ rosbag play [bag_name]: This will playback the existing bag file.`

查看信息

`rosbag info NAME`

`rosbag play NAME`









