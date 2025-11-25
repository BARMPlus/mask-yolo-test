## 安装 conda
Conda 是一个开源的 包管理器和环境管理器，用于 Python 的依赖管理和环境隔离。

可以进入 [官网](https://www.anaconda.com/download) 安装 或者 自行寻找教程安装

## 利用conda，创建隔离的虚拟环境

 ```shell
 conda create -n yolo_env python=3.12
 conda activate yolo_env
 ```

## 安装相关依赖

 ```shell
 pip install torch torchvision
 ```

## 安装YOLO CLI

 ```shell
 pip install ultralytics
 ```

## 训练数据集
```shell
 # 进入工作目录
 cd src 
 # epochs 代表训练轮数，batch代表每次训练的图片数量，若电脑训练速度过慢，可以降低 epochs（降低后，图片识别精度会下降）
 yolo train data=./data.yaml model=./yolo12n.pt project=./epochs-50 epochs=50 batch=15
```

## 使用数据集
```shell

# 图片检测
yolo predict model=./epochs-50/train/weights/best.pt  source='./test-images' project=./detect

# 视频检测
yolo predict model=./epochs-50/train/weights/best.pt  source='./test-video' project=./detect
```