# 家庭巡检机器人仿真与 Web 控制台

Ubuntu 22.04 虚拟机内的 ROS 2 Humble + Gazebo 巡检仿真，配一个自建的 HTTPS 网页控制台，
把仿真画面、ROS 话题和 Linux 终端搬到浏览器上；浏览器只访问一个 HTTPS 端口，所有操作以文本命令提交。

## 目录

```
ros2_ws/src/home_patrol_system/   巡检业务包（节点、launch、config、地图、文档）
console/                          HTTPS 控制台服务端
  server.py                       主服务（页面、命令、终端、ROS 桥接、异常识别结果页）
  topic_hub.py                    ROS 话题转 HTTP
  scene_render.py                 Gazebo 场景渲染
  live_frame.py / cam_pump.py / cam2jpg.py   相机取帧
  navi_cam.rviz                   RViz 配置
  https-echo.service              systemd 单元
scripts/                          patrol.sh / patrol_headless.sh
docs/                             设计文档、已知限制、常见问题
```

## 环境要求

完整清单见 [ENVIRONMENT.md](ENVIRONMENT.md)：宿主 Windows + VMware + netsh portproxy，
虚拟机 Ubuntu 22.04 + ROS 2 Humble + Gazebo 11，控制台额外依赖 tmux、Xvfb、xdotool、
ImageMagick、openssl，Python 依赖 numpy/opencv/yaml/cv_bridge 全部走 apt。

## 部署

```bash
# 业务包
cp -a ros2_ws/src/home_patrol_system ~/ros2_ws/src/
cd ~/ros2_ws && colcon build --packages-select home_patrol && source install/setup.bash

# 控制台
sudo mkdir -p /opt/https-echo && sudo cp console/*.py console/*.txt /opt/https-echo/
sudo cp console/https-echo.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now https-echo
```

仿真依赖第三方包 wpr_simulation2（含 Gazebo 世界、模型网格），不在本仓库内，
需另行放入 `~/ros2_ws/src/`。

## 控制台命令

| 命令 | 说明 |
| --- | --- |
| `/$` | 打开网页终端；`/$ 编号` 指定编号 |
| `/$ 命令` | 单次执行 Linux 命令 |
| `/$destroy 编号` / `/$destroyall` | 关闭终端 |
| `/run 包名.启动名` | 在网页终端里跑 ROS launch 或节点 |
| `/echo` `/title` `/image` `/rminfo` `/ros` | 输出文本、标题、图片、清空历史、话题列表 |
| `/help` | 返回技术栈说明全文（只读，不写入历史） |

## 终端规则

- 一个终端窗口对应一个进程，窗口关闭即结束进程；
- 只要有程序存活，控制台就自动把它对应的终端推回页面；
- 同一程序未结束前不允许再起第二个实例。

## 文档

`docs/` 下有系统总览、文件地图、节点详解、话题接口、参数手册、地图与航点、常见问题、修改指南、已知限制。
`/help` 返回的《技术栈说明》正文见 `console/help.txt`。
