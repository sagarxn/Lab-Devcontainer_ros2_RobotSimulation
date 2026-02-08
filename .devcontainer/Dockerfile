FROM osrf/ros:foxy-desktop
ARG USERNAME=USERNAME
ARG USER_UID=1000
ARG USER_GID=$USER_UID

# Delete user if it exists in container (e.g Ubuntu Noble: ubuntu)
RUN if id -u $USER_UID ; then userdel `id -un $USER_UID` ; fi

# Create the user
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME
RUN apt-get update \
    && apt-get install -y software-properties-common \
    && add-apt-repository -y universe \
    && apt-get update \
    && apt-get upgrade -y
RUN apt-get install -y --no-install-recommends \
        python3-pip \
        ros-foxy-moveit \
        ros-foxy-ros2-controllers \
        ros-foxy-gripper-controllers \
        gazebo11 \
        ros-foxy-gazebo-ros2-control \
        ros-foxy-gazebo-ros-pkgs \
        ros-foxy-xacro \
    && rm -rf /var/lib/apt/lists/*
RUN echo "source /opt/ros/foxy/setup.bash" >> /root/.bashrc

ENV SHELL=/bin/bash

CMD ["/bin/bash"]
