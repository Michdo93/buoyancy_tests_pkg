cmake_minimum_required(VERSION 2.8.3)
project(buoyancy_tests_pkg)

## Add support for C++11, supported in ROS Kinetic and newer
add_definitions(-std=c++11)

## Find catkin macros and libraries
find_package(catkin REQUIRED COMPONENTS
  rospy
  spawn_robot_tools_pkg
  roscpp
)

# Depend on system install of Gazebo
find_package(gazebo REQUIRED)


link_directories(${GAZEBO_LIBRARY_DIRS})
include_directories(${Boost_INCLUDE_DIR} ${catkin_INCLUDE_DIRS} ${GAZEBO_INCLUDE_DIRS})

# model_mass_controler plugin
add_library(model_mass_controler_plugin src/model_mass_controler.cpp)
target_link_libraries(model_mass_controler_plugin ${catkin_LIBRARIES} ${GAZEBO_LIBRARIES})

# fluid resitance plugin
add_library(fluid_resitance_plugin src/fluid_resitance.cpp)
target_link_libraries(fluid_resitance_plugin ${catkin_LIBRARIES} ${GAZEBO_LIBRARIES})

# Propulsion plugin
add_library(propulsion_plugin src/propulsion.cpp)
target_link_libraries(propulsion_plugin ${catkin_LIBRARIES} ${GAZEBO_LIBRARIES})


catkin_package(
  DEPENDS
    roscpp
    rospy
    gazebo_ros
    spawn_robot_tools_pkg
)

###########
## Build ##
###########

# include_directories(include)
include_directories(
  ${catkin_INCLUDE_DIRS}
)