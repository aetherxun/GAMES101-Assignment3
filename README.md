# GAMES101 Assignment 3 - Pipeline & Shading

基于 **GAMES101（现代计算机图形学入门）** 作业 3 实现的软光栅化器与片元着色器，支持透视矫正插值、Z-Buffer 深度测试以及多种经典着色模型。

## 实现内容

- **光栅化管线 (`Code/rasterizer.cpp`)**
  - 三角形包围盒计算与 2D 叉积采样点判定 (`insideTriangle`)
  - 屏幕空间重心坐标计算与 Z-Buffer 深度测试
  - 透视矫正属性插值（颜色、法线、纹理坐标 UV、观察空间位置 `view_pos`）
- **片元着色器 (`Code/main.cpp`)**
  - `normal_fragment_shader`：法线可视化着色
  - `phong_fragment_shader`：Blinn-Phong 光照模型（环境光 + 漫反射 + 镜面高光 + 距离平方衰减）
  - `texture_fragment_shader`：纹理映射 + Blinn-Phong 光照
  - `bump_fragment_shader`：切线空间 TBN 矩阵构造与凹凸贴图法线扰动
  - `displacement_fragment_shader`：位移贴图（顶点位置偏移 + 法线扰动 + Blinn-Phong 光照）
- **纹理采样边界保护 (`Code/Texture.hpp`)**
  - 对 `(u, v)` 坐标进行 `[0, 1]` 截断与像素索引边界保护，防止采样越界

## 渲染效果展示

| Normal Shading | Blinn-Phong Shading | Texture Mapping |
| :---: | :---: | :---: |
| ![Normal](images/normal.png) | ![Phong](images/phong.png) | ![Texture](images/texture.png) |

| Bump Mapping | Displacement Mapping |
| :---: | :---: |
| ![Bump](images/bump.png) | ![Displacement](images/displacement.png) |

## 目录结构

```text
GAMES101-Assignment3/
├── Code/                 # C++ 源码与 CMakeLists.txt
│   ├── main.cpp          # 主程序、MVP 变换与各类 Fragment Shader
│   ├── rasterizer.cpp    # 光栅化与透视矫正插值实现
│   ├── rasterizer.hpp
│   ├── Shader.hpp        # 着色器数据载荷定义
│   ├── Texture.hpp       # 纹理读取与采样
│   ├── Triangle.cpp / .hpp
│   ├── OBJ_Loader.h
│   ├── global.hpp
│   └── CMakeLists.txt
├── models/               # Spot 奶牛模型与贴图资源
├── images/               # 5 种着色模式渲染结果
├── .gitignore
└── README.md
```

## 编译与运行

依赖库：**Eigen3**、**OpenCV**

```bash
cd Code
mkdir build && cd build
cmake ..
cmake --build .
```

运行命令行参数格式：`./Rasterizer <输出文件名> <着色模式>`

```bash
./Rasterizer normal.png normal
./Rasterizer phong.png phong
./Rasterizer texture.png texture
./Rasterizer bump.png bump
./Rasterizer displacement.png displacement
```
