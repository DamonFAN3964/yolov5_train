# 数据集图片映射到 AprilTag 位置

本项目用于将 `数据集图片` 中的所有图片，透视贴图到 `apriltag图片` 中指定 AprilTag 的四边形区域。

当前实现特性：
- 支持一键全量处理
- 支持自定义：数据集目录、tag 目录、输出目录、tag 家族、tag ID
- 输出目录结构与数据集目录结构一致
- 若 tag 文件夹中任意图片未识别到指定 tag，立即报错并退出

---

## 1. 环境要求

- Python 3.8（`loong` 环境为 3.8.20）
- OpenCV contrib（必须包含 `cv2.aruco`）
- NumPy

推荐直接安装项目依赖：

```bash
pip install -r requirements.txt
```

如果你使用 conda 环境 `loong`，可按下面方式安装并运行：

```bash
conda activate loong
pip install -r requirements.txt
python map_dataset_to_apriltag.py
```

---

## 2. 主要脚本

- `map_dataset_to_apriltag.py`：推荐入口脚本（直接运行它）
- `map_dataset_to_apriltag_preview.py`：核心实现脚本

---

## 3. 默认目录约定

在脚本同级目录下，默认读取：

- 数据集目录：`数据集图片`
- Tag 目录：`apriltag图片`
- 输出目录：`数据集图片_映射apriltag`

示例结构：

```text
数据集构建/
  ├─ 数据集图片/
  │   ├─ supplies/
  │   ├─ vehicle/
  │   └─ weapon/
  ├─ apriltag图片/
  └─ map_dataset_to_apriltag.py
```

---

## 4. 一键运行

### 4.1 使用默认参数

```bash
python map_dataset_to_apriltag.py
```

### 4.2 使用自定义参数（推荐明确写出）

```bash
python map_dataset_to_apriltag.py \
  --dataset-dir 数据集图片 \
  --tag-dir apriltag图片 \
  --output-dir 数据集图片_映射apriltag \
  --tag-family tag16h5 \
  --tag-id 0
```

在你的环境中可直接运行：

```bash
C:/Users/a1523/.conda/envs/loong/python.exe map_dataset_to_apriltag.py --dataset-dir 数据集图片 --tag-dir apriltag图片 --output-dir 数据集图片_映射apriltag --tag-family tag16h5 --tag-id 0
```

---

## 5. 参数说明

- `--dataset-dir`：数据集根目录（递归扫描图片）
- `--tag-dir`：tag 背景图目录（递归扫描图片）
- `--output-dir`：输出根目录
- `--tag-family`：AprilTag 家族，可选：`tag16h5`、`tag25h9`、`tag36h10`、`tag36h11`
- `--tag-id`：目标 tag 编号（整数）

支持图片后缀：`.jpg` `.jpeg` `.png` `.bmp` `.tif` `.tiff` `.webp`

---

## 6. 输出规则

- 每张源图会映射到每张 tag 背景图上
- 输出文件名格式：`源图名__on__tag图名.jpg`
- 输出会保持数据集原始子目录结构（如 `supplies/vehicle/weapon`）

输出数量约为：

```text
源图总数 × tag背景图总数
```

---

## 7. 失败退出机制（重要）

脚本会先校验 `tag-dir` 中全部图片：
- 如果任意图片读取失败，报错退出
- 如果任意图片未检测到指定 `tag-family + tag-id`，报错退出

这是为了保证生成数据的一致性，避免混入无效背景图。

---

## 8. 常见问题

### Q1: 提示某些 tag 图片未检测到指定 ID
请确认：
- 家族参数是否正确（如 `tag16h5`）
- ID 是否正确（如 `0`）
- Tag 图片中是否清晰可见目标码

### Q2: 生成结果方向不对
当前代码已按需求在映射前对源图做 180° 旋转；如后续需要改为 90° 或不旋转，可在 `map_dataset_to_apriltag_preview.py` 中调整 `overlay_image_on_quad` 逻辑。

### Q3: 中文路径读取失败
本项目已使用 `np.fromfile + cv2.imdecode` / `cv2.imencode + tofile` 处理中文路径。

---

## 9. 快速检查参数帮助

```bash
python map_dataset_to_apriltag.py --help
```
