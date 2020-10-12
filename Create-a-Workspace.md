# Installing prerequisites

## Install Colcon
Open Windows PowerShell as administrator, then

> `pip install -U colcon-common-extensions`

## Install Git
on Windows PowerShell as administrator,

> `choco install git`


# Creating a Workspace

## Source ROS2 Environment
Open a command prompt,
> `call C:\dev\ros2_foxy\local_setup.bat`

## Create new directory
create a workspace directory on your user folder

> C:\Users\<Username>\Desktop\ros2lecture> `md \test1_ws\src`

## Clone a sample repo
move to the directory `\test1_sw\src`

> C:\Users\<Username>\Desktop\ros2lecture> `cd \test1_ws\src`

In the `test1_ws/src` directory, run the following command
> `git clone https://github.com/ros/ros_tutorials.git -b foxy-devel`

# Build the workspace with colcon
Open new **Visual Studio Developer Command Prompt**,then go to the root of your workspace (`\test1_ws\`), 
call ros2 environment by

> `call C:\dev\ros2_foxy\local_setup.bat`

then build the workspace on the directory `\test1_sw\`
> `colcon build --merge-install`
