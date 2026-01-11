# Mesa Zink 硬件加速安装指南

## 概述

Mesa Zink是一个OpenGL到Vulkan的转换层驱动。它可以让OpenGL应用通过Vulkan后端运行，提供更好的性能和兼容性。

## 与其他加速方案的对比

| 方案 | 实现方式 | 适用设备 | 库文件来源 |
|------|---------|---------|-----------|
| **Virgl** | OpenGL ES over socket | 通用 | Android端（jniLibs） |
| **Turnip+Zink** | Adreno专用Vulkan驱动 | Adreno GPU | extra文件夹 |
| **Mesa Zink** | 通用Vulkan转换层 | 支持Vulkan的设备 | **容器内安装** |

**关键区别**：Mesa Zink的库文件不在Android端或extra文件夹中，而是需要在**容器内通过包管理器安装**。

## 架构说明

```
应用程序
    ↓ (OpenGL调用)
Mesa Zink驱动 (MESA_LOADER_DRIVER_OVERRIDE=zink)
    ↓ (转换为Vulkan)
Vulkan Loader (libvulkan.so.1)
    ↓
Vulkan ICD驱动:
    ├─ lavapipe (软件实现) ← 推荐初次测试
    ├─ Turnip (Adreno GPU)
    └─ 其他硬件驱动
```

## 安装步骤

### 方案一：使用 lavapipe（软件Vulkan，推荐测试）

lavapipe是Mesa的CPU软件Vulkan实现，兼容性最好但性能一般。

#### 1. 在容器终端中执行

```bash
# 更新包列表
sudo apt update

# 安装Mesa Zink和lavapipe
# Debian 12+ / Ubuntu 22.04+
sudo apt install -y mesa-vulkan-drivers libvulkan1 vulkan-tools

# 验证安装
vulkaninfo | head -20
```

#### 2. 检查驱动是否可用

```bash
# 查找lavapipe ICD配置文件
ls -la /usr/share/vulkan/icd.d/lvp_icd*.json

# 应该看到类似：
# /usr/share/vulkan/icd.d/lvp_icd.aarch64.json
# 或
# /usr/share/vulkan/icd.d/lvp_icd.arm64.json
```

#### 3. 测试Vulkan环境

```bash
# 设置环境变量强制使用lavapipe
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.aarch64.json

# 测试Vulkan
vulkaninfo --summary

# 应该看到：
# deviceName = llvmpipe (LLVM 15.0.6, 128 bits)
# 或类似信息
```

#### 4. 在Tiny Computer中启用Mesa Zink

1. 打开小小电脑应用
2. 进入设置 → 图形加速
3. **确保Virgl和Turnip都已禁用**
4. 配置Mesa Zink环境变量（默认值）：
   ```bash
   MESA_LOADER_DRIVER_OVERRIDE=zink GALLIUM_DRIVER=zink
   ```
5. 启用"Mesa Zink驱动"开关
6. 重新启动容器

#### 5. 验证Mesa Zink工作

在容器终端中测试：

```bash
# 查看Mesa驱动信息
glxinfo | grep -i "opengl\|vendor\|renderer"

# 应该看到类似：
# OpenGL vendor string: Mesa
# OpenGL renderer string: zink (lavapipe)
```

### 方案二：使用硬件Vulkan驱动（高级用户）

#### Turnip驱动（Adreno GPU设备）

如果你的设备有Adreno GPU，可以使用Turnip硬件驱动配合Mesa Zink：

```bash
# 1. 容器内安装Mesa
sudo apt update
sudo apt install -y mesa-vulkan-drivers libvulkan1

# 2. 在Tiny Computer中：
#    - 禁用Virgl
#    - 禁用Turnip+Zink（内置Turnip）
#    - 启用Mesa Zink
#    - 配置环境变量：
#      VK_ICD_FILENAMES=/home/tiny/.local/share/tiny/extra/freedreno_icd.aarch64.json
#      MESA_LOADER_DRIVER_OVERRIDE=zink GALLIUM_DRIVER=zink

# 3. 测试
vulkaninfo --summary
glxinfo | grep renderer
```

**注意**：这种方式使用extra文件夹中预编译的Turnip驱动作为Vulkan后端。

#### 其他GPU驱动

对于Mali、PowerVR等GPU，需要查找对应的开源Vulkan驱动（如Panfrost）：

```bash
# 查看可用的Vulkan驱动包
apt search vulkan | grep -i "mesa\|driver"

# 根据你的GPU安装对应的驱动包
```

## 文件路径说明

### 容器内标准路径

```
/usr/lib/aarch64-linux-gnu/
├── libvulkan.so.1              # Vulkan loader
├── dri/
│   └── zink_dri.so             # Mesa Zink驱动
└── libvulkan_lvp.so            # lavapipe库

/usr/share/vulkan/icd.d/
└── lvp_icd.aarch64.json        # lavapipe ICD配置

/usr/share/glvnd/egl_vendor.d/
└── 50_mesa.json                # EGL配置
```

### extra文件夹路径（对比参考）

```
Android端：$DATA_DIR/tiny/extra/
容器内：  /home/tiny/.local/share/tiny/extra/

示例（Turnip）：
freedreno_icd.aarch64.json      # Turnip ICD配置
libvulkan_freedreno.so          # Turnip驱动库
```

## 故障排查

### 问题1：启用后没有效果

```bash
# 检查环境变量是否生效
echo $MESA_LOADER_DRIVER_OVERRIDE  # 应该输出：zink
echo $GALLIUM_DRIVER              # 应该输出：zink

# 检查是否安装了必要的包
dpkg -l | grep -E "mesa|vulkan"
```

### 问题2：应用崩溃或花屏

```bash
# 1. 验证Vulkan环境
vulkaninfo

# 2. 检查Mesa版本（需要23.0+推荐）
apt show mesa-vulkan-drivers | grep Version

# 3. 如果版本过旧，尝试添加backports源（Debian）
sudo apt install -y debian-backports-keyring
echo "deb http://deb.debian.org/debian bookworm-backports main" | sudo tee /etc/apt/sources.list.d/backports.list
sudo apt update
sudo apt install -y -t bookworm-backports mesa-vulkan-drivers
```

### 问题3：性能低于预期

lavapipe是CPU实现，性能天然比Virgl低。如果性能不可接受：

1. **考虑使用Virgl**：对于日常使用，Virgl通常更快
2. **考虑使用Turnip+Zink**：如果有Adreno GPU且应用需要Vulkan
3. **降低分辨率**：减少渲染负担
4. **关闭特效**：在应用设置中禁用动画和特效

### 问题4：冲突提示

如果提示"不能同时启用多个图形加速方式"：

1. 进入图形加速设置
2. 确保只有Mesa Zink开关处于启用状态
3. 将Virgl和Turnip+Zink都关闭

## 环境变量说明

### 必需环境变量（默认已配置）

```bash
MESA_LOADER_DRIVER_OVERRIDE=zink  # 强制Mesa使用Zink驱动
GALLIUM_DRIVER=zink               # Gallium使用Zink后端
```

### 可选调试变量

```bash
# 启用Mesa调试信息
MESA_DEBUG=1

# Zink详细日志
ZINK_DEBUG=nir,spirv,tgsi

# Vulkan验证层
VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation

# 强制特定Vulkan驱动
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.aarch64.json
```

## 性能对比参考

| 测试场景 | Virgl | Mesa Zink + lavapipe | Turnip+Zink |
|---------|-------|---------------------|-------------|
| glxgears | ~60 FPS | ~20-30 FPS | ~100+ FPS |
| 2D应用 | 流畅 | 可接受 | 流畅 |
| 3D应用 | 一般 | 较慢 | 较好 |
| 兼容性 | 高 | 最高 | 中（仅Adreno） |

## 适用场景

### 推荐使用Mesa Zink的情况

- ✅ 应用需要较新的OpenGL特性（3.3+, 4.x）
- ✅ Virgl不支持某些OpenGL扩展
- ✅ 调试或开发需要完整的OpenGL实现
- ✅ 有硬件Vulkan驱动可用

### 不推荐使用的情况

- ❌ 追求最佳性能（推荐Virgl或Turnip）
- ❌ 设备配置较低（lavapipe消耗CPU资源）
- ❌ 只运行简单2D应用

## 技术细节

### Mesa Zink工作原理

1. 应用发起OpenGL调用
2. Mesa Zink驱动拦截调用
3. 转换为SPIR-V着色器和Vulkan命令
4. 通过Vulkan Loader发送给ICD驱动
5. ICD驱动（lavapipe/Turnip/等）执行渲染
6. 返回结果给应用

### 为什么需要在容器内安装

- Virgl：使用Android端的native库通过socket通信
- Turnip：使用extra文件夹中的预编译库
- **Mesa Zink**：需要与容器内的Mesa版本严格匹配，必须通过包管理器安装正确版本

### 版本兼容性

| Mesa版本 | Zink特性 | 推荐度 |
|---------|---------|--------|
| 23.0+ | 完整OpenGL 4.6支持 | ⭐⭐⭐⭐⭐ |
| 22.0-22.3 | OpenGL 4.6部分支持 | ⭐⭐⭐⭐ |
| 21.x | OpenGL 4.3支持 | ⭐⭐⭐ |
| < 21.0 | 不推荐 | ⭐ |

检查版本：
```bash
glxinfo | grep "OpenGL version"
apt show mesa-vulkan-drivers | grep Version
```

## 更多资源

- [Mesa Zink官方文档](https://docs.mesa3d.org/drivers/zink.html)
- [Vulkan规范](https://www.vulkan.org/)
- [lavapipe介绍](https://docs.mesa3d.org/drivers/lavapipe.html)
- [Tiny Computer项目](https://github.com/tiny-computer/tiny_computer)

## 总结

Mesa Zink为小小电脑提供了一个通用的图形加速方案，特别适合需要高兼容性OpenGL支持的场景。通过容器内的包管理器安装，配置简单，维护方便。

**快速开始**：
```bash
# 1. 容器内安装
sudo apt update && sudo apt install -y mesa-vulkan-drivers libvulkan1

# 2. 应用中启用Mesa Zink（确保禁用其他加速方式）

# 3. 重启容器并测试
glxinfo | grep renderer
```
