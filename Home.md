# How to setup the environment
## current environment
ubuntu 18.04  
ros melodic
### hardware
RTX3070

## Step 1 installing px4 
The simulation modules in my project relies on the px4 firmware and sitl_gazebo in it. Therefore we need to intall the px4 environment in advance.  
The px4 firmware I used here is the one modified by Amovlab: [promethus_px4](https://gitee.com/amovlab/prometheus_px4)  

* installing firmware  
```git clone https://gitee.com/amovlab/prometheus_px4.git  
cd prometheus_px4  
git submodule update --init --recursive  
pip3 install --user toml empy jinja2 packaging  
make amovlab_sitl_default gazebo
```

* setting up environment
```
cd prometheus_px4/Tools/setup    
source ./ubuntu.sh
```

## Step 2 install mavros
Please refer to the [mavros](https://github.com/mavlink/mavros)

## Step 3 install the aquatic environment
* Please refer to the [vrx](https://github.com/osrf/vrx)  
* Kindly notice, we are using ROS melodic in ubuntu 18.04. The installation procedure for vrx is for ubuntu 20.04. We need to modify some command during the installation.  
For example, we need to modify  
`DIST=noetic GAZ=gazebo11`  
into  
`DIST=melodic GAZ=gazebo9`
* The detailed usage of vrx can refer to [vrx_tutorial](https://github.com/osrf/vrx/wiki/vrx_api_tutorials)

## Some unnecessary configuration

vscode include directory 
Include path
check gcc -v -E -x c++ -

${workspaceFolder}/**
/usr/include/c++/7
/usr/include/x86_64-linux-gnu/c++/7
/usr/include/c++/7/backward
/usr/lib/gcc/x86_64-linux-gnu/7/include
/usr/local/include
/usr/lib/gcc/x86_64-linux-gnu/7/include-fixed
/usr/include/x86_64-linux-gnu
/usr/include
/opt/ros/melodic/include
/home/clp/Prometheus/devel/include


