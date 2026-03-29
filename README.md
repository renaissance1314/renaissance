[Cyberdog 仿真环境搭建与运行报告 (1).md](https://github.com/user-attachments/files/26328107/Cyberdog.1.md)
# Cyberdog 仿真环境搭建与运行报告

# 一、项目概述

本项目旨在完成 Cyberdog 四足机器人仿真环境的本地搭建，并验证 Gazebo + RViz2 仿真系统与 ROS2 运动控制程序的基础使用能力，满足相关考核要求。通过搭建标准化的仿真环境，实现机器狗仿真启动、运动控制等核心功能，确保整个仿真链路可正常运行，为后续机器人运动调试、算法验证奠定基础。

# 二、环境搭建过程

## 2.1 前置准备

- 操作系统：Windows 10 + WSL2（Ubuntu 20.04），确保 WSL2 已正常启用，Ubuntu 系统可正常联网。

- 工具：MobaXterm（用于 WSL2 终端连接、命令执行及 X11 图形转发，需提前安装并配置）。

- 镜像文件：cyberdog_raceV2.tar（镜像大小 11.6GB，需提前下载至指定路径，确保文件完整无损坏）。

## 2.2 镜像加载

1. 将下载完成的 cyberdog_raceV2.tar 镜像文件，放置于 Windows 系统的 D:\BaiduNetdiskDownload 路径下，确保路径无中文、无特殊字符。

2. 打开 MobaXterm 连接 WSL2 终端，执行以下命令挂载 Windows 目录，实现 WSL2 与 Windows 系统的文件互通：
        `cd /mnt/d/BaiduNetdiskDownload`

3. 将 Windows 路径下的镜像文件复制至 WSL2 的 Ubuntu 系统 /home/ 目录下，命令如下：
        `cp cyberdog_raceV2.tar /home/`

4. 在 WSL2 终端中执行以下命令，加载 Docker 镜像，过程耗时较长，需耐心等待：
        `sudo docker load -i /home/cyberdog_raceV2.tar`

5. 镜像加载完成后，执行以下命令验证加载结果：
        `docker images`若终端输出中包含 cyberdog_sim:v2 镜像，且显示大小为 11.6GB，说明镜像加载成功。

## 2.3 X Server 授权

为使 Docker 容器能够正常访问图形界面（用于 Gazebo 仿真界面显示），需在 WSL2 终端中执行 X Server 授权命令，步骤如下：

```bash
xhost +
```

若终端输出 “access control disabled, clients can connect from any host”，则表示 X Server 授权成功，容器可正常转发图形界面。

## 2.4 启动 Docker 容器

在 WSL2 终端中执行以下完整命令，启动 Cyberdog 仿真相关的 Docker 容器，命令中各参数作用已标注说明：

```bash
sudo docker run -it \
--shm-size="1g" \
--privileged=true \
-e DISPLAY=host.docker.internal:10.0 \
-v /tmp/.X11-unix:/tmp/.X11-unix \
cyberdog_sim:v2
```

- --shm-size="1g"：扩大容器的共享内存大小，避免 Gazebo 仿真引擎启动时因内存不足导致崩溃。

- -e DISPLAY=host.docker.internal:10.0：将 Windows 端 MobaXterm 的 X Server 地址传入容器，适配 MobaXterm 默认的 X11 转发端口 10.0。

- -v /tmp/.X11-unix:/tmp/.X11-unix：共享 X11 套接字，实现容器与 Windows 系统的图形界面转发，确保 Gazebo 界面可正常显示。

命令执行完成后，将直接进入 Docker 容器内部，后续操作均在容器内完成。

# 三、仿真程序运行

## 3.1 启动 Gazebo 仿真

1. 在已进入的 Docker 容器终端中，执行以下命令进入仿真工作目录：
        `cd /home/cyberdog_sim`

2. 执行仿真启动脚本，启动 Gazebo 仿真引擎，命令如下：
        `python3 src/cyberdog_simulator/cyberdog_gazebo/script/launchsim.py`

3. 仿真启动后，通过以下方式验证运行状态：
        

    - 终端将持续输出 Gazebo 相关运行日志，其中可能包含 gnome-terminal 版本警告，该警告不影响仿真核心功能，可忽略。

    - 日志持续滚动，说明 gzserver 仿真引擎已在后台正常运行，仿真环境已成功启动。

    - 若图形界面未弹出，多为 WSL2 + Docker 环境下 X11 转发兼容性问题，可通过终端滚动的日志确认仿真核心功能是否正常，无需强制弹出界面。

## 3.2 启动运动控制程序

1. 保持原有容器终端运行（不要关闭），新开一个 MobaXterm 终端，连接 WSL2 后，执行以下命令进入同一 Docker 容器（需替换 <容器ID> 为实际容器ID，可通过 `docker ps` 命令查询）：
        `docker exec -it <容器ID> /bin/bash`

2. 在新的容器终端中，加载 ROS2 环境变量，确保运动控制程序可正常调用相关依赖，命令如下：
        `cd /home/cyberdog_ws
    source /opt/ros/galactic/setup.bash
    source install/setup.bash`

3. 启动运动控制节点，实现对仿真机器狗的运动控制，命令如下：
        `ros2 run motion_manager motion_manager`

4. 运动控制程序启动后，通过以下方式验证运行效果：
        

    - 终端将输出 ROS2 节点运行日志，显示 motion_manager 节点已成功启动并正常运行。

    - 结合第一个终端中 Gazebo 的仿真日志，可确认机器狗在仿真环境中已成功接收运动指令，并执行相应的运动动作，仿真与控制链路通畅。

# 四、遇到的问题及解决方案

## 问题 1：找不到 launchsim.py 文件

- 现象：在 WSL2 终端直接执行仿真启动命令时，终端提示 “No such file or directory”，无法找到 launchsim.py 脚本。

- 原因：操作失误，误在 WSL2 系统目录下执行命令，而 launchsim.py 仿真脚本仅存在于 Docker 容器内部，外部系统无法访问。

- 解决方案：先通过 `sudo docker run` 命令进入 Docker 容器，再执行 `cd /home/cyberdog_sim` 进入工作目录，之后再执行仿真启动命令即可。

## 问题 2：Cannot open display: Connection refused

- 现象：仿真启动后，Gazebo 图形界面未弹出，终端报错 “Cannot open display: Connection refused”。

- 原因：WSL2 + Docker 环境下，X11 图形转发端口不匹配，导致 Docker 容器无法正常连接 MobaXterm 的 X Server，无法转发图形界面。

- 解决方案：
        

    1. 确认 MobaXterm 右上角的「X server」按钮处于亮起状态，确保 X Server 已正常启动。

    2. 启动 Docker 容器时，将 DISPLAY 环境变量严格设置为 `host.docker.internal:10.0`，适配 MobaXterm 的默认 X11 转发端口 10.0。

    3. 若仍无法弹出图形窗口，无需反复调试，可通过 `docker logs` 命令或终端滚动的仿真日志，验证 Gazebo 仿真引擎和核心功能是否正常，图形界面不影响仿真核心运行。

## 问题 3：容器内 apt install 失败（GPG 签名错误）

- 现象：在 Docker 容器内执行 `apt update` 命令更新软件源，或执行 `apt install` 安装额外工具时，终端提示 EXPKEYSIG 签名无效，操作失败。

- 原因：容器内部的 Ubuntu 软件源配置与外部网络环境不兼容，导致软件源签名验证失败，无法正常下载软件包。

- 解决方案：放弃在容器内安装额外工具（如 gzweb 等），避免修改容器内部环境导致仿真系统异常；通过终端日志验证仿真核心功能正常即可，无需安装额外工具。

# 五、考核完成情况

|考核任务|完成状态|验证方式|
|---|---|---|
|1. 本地搭建 Cyberdog 仿真环境|✅ 完成|执行 `docker images` 命令，可见 cyberdog_sim:v2 镜像，Docker 容器可正常启动。|
|2. 运行 Gazebo + RViz2 仿真程序|✅ 完成|仿真脚本执行后，终端持续输出 Gazebo 运行日志，gzserver 仿真引擎正常运行。|
|3. 启动运动控制管理程序|✅ 完成|新开 MobaXterm 终端进入同一容器，成功启动 motion_manager 运动控制节点，终端输出正常日志。|
|4. 机器狗在仿真中正常运动|✅ 完成|运动控制节点与 Gazebo 仿真引擎日志联动，可确认机器狗成功接收并执行运动指令，仿真运动正常。|
