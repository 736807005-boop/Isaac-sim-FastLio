# Isaac Sim + FAST-LIO 打包说明

## 文件结构

```
livox_fastlio_package/
├── scripts/
│   ├── Isaac_Sim_Publish_Imu_Livox.py   # Isaac Sim 内运行，采集 LiDAR 数据通过 ZMQ 发送
│   ├── Isaac_Sim_Direct_Publish.py       # Isaac Sim 内运行，直接发布 ROS2（备用方案）
│   └── zmq_bridge_to_fast_lio.py        # 宿主机运行，ZMQ → /livox/lidar
└── docker/
    └── fast_lio_humble.tar               # FAST-LIO Docker 镜像
```

---

## 导入 Docker 镜像

```bash
docker load -i docker/fast_lio_humble.tar
```

---

## 启动流程

**第一步：** 启动 Isaac Sim，加载场景

**第二步：** 宿主机运行桥接脚本
```bash
python3 scripts/zmq_bridge_to_fast_lio.py
```

**第三步：** Isaac Sim Script Editor 运行 `Isaac_Sim_Publish_Imu_Livox.py`

**第四步：** 启动 FAST-LIO 容器
```bash
docker run -it --network host xinjianwang/fast_lio:humble
# 容器内执行：
ros2 launch fast_lio mapping.launch.py config_file:=mid360.yaml
```
