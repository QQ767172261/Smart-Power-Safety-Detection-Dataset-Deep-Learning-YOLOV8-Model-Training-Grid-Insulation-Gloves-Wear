智慧电力安全检测数据集 深度学习YOLOV8模型训练 电网绝缘手套穿戴检测数据集 深度学习在电力安全智慧电力方面的应用
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/67f54ed76dea4df0b6aa7ff0ff6fe359.png)
以下是您提供的图片中的文字信息：

---

### 广东电网绝缘手套穿戴检测数据集

【数据背景】电网作业人员每天需要在现场进行验电断电操作，为保证操作安全，必须要求验电人员必须佩戴橡胶绝缘手套才可进行验电停电等操作。同时，现场需要有监护人员在旁监督验电人员的动作规范，以及意外情况发生时及时报警救助。该场景提供的训练数据集中，包含的具体标签及解释如下：

- **badge**: 监护袖章（只识别红色袖章）
- **person**: 图中出现的所有在场人员
- **glove**: 绝缘手套（橡胶材质）
- **wrongglove**: 未穿戴绝缘手套（其它手套或裸露手掌）
- **operatingbar**: 操作杆
- **powerchecker**: 验电笔

通过上述信息，要求目标检测算法能够在电网现场作业过程中，模型最终以“人”为单位自动检测出以下内容：

1.1 识别出所有在场人员，并具体区分出监护人员（佩戴红色袖章）；

1.2 识别出在场的合规佩戴绝缘手套（到小臂处的橡胶材质）人员，以及不合规佩戴绝缘手套（佩戴其他材质手套、赤裸手掌、半裸手掌、手部皮肤有裸露等，均属于不合规）人员；

1.3 识别出现场人员是否有手持工具(操作杆或绝缘笔)；

其中有几种特殊情况需要注意：

**情况1**: 两只手都可以观察到，但是只佩戴了1只手套，为不合规佩戴。

**情况2**: 两只手只能看到一只手，也只佩戴了一只手套，为合规佩戴。

**情况3**: 手套没有戴在手上，手拿手套，为不合规佩戴。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ba4708dbdd1e4da7883402e3e9ac197b.png)


---1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/dd6982028c2a4ae3b584e8fdfe0a8252.png)

### 广东电网绝缘手套穿戴检测数据集

【算法结果】需要在测评集合上进行预测，提交评估结果。要求以单个json文件提交。具体文件要求如下：

```json
[
    {
        "image_id": int,
        "category_id": int,
        "bbox_2d": [xmin, ymin, xmax, ymax],
        "score": float
    }
]
```

- `image_id` 为测试数据中 image 在 csv 当中的序列号，从 0 开始，为 0、1、2、3…… 的 int 类型数字，其最大值小于 599，超出则会报错；因为存在同一个框多个识别结果的情况，提交结果的条数不设限，可以超过 600 条。
- `category_id` 为需要检测的结果类别，同样为 int，`category_id` 每次只提交 1 个类别，若一个框满足多个识别结果，需要分 block 来写。需要提交的测试结果为以下几类，且图像的 `category_id` 应与下方的注释保持相同：
    - **guarder**（监护人员）
    - **gloveperson**（规范佩戴绝缘手套人员）
    - **wronggloveperson**（不合规佩戴绝缘手套人员）
    - **operator**（有手持工具人员）

【数据文件】数据集的文件列表共包含 4 个文件：`1_testa_user.csv`、`1_train_rname.csv`、`1_images.tar.gz` 和 `1_test_images.tar.gz`。

- `1_images.tar.gz` 为训练图像集，大小约 11.0GB；
- `1_test_images.tar.gz` 为测试图像集，大小约 2.5GB；
- `1_train_rname.csv` 为训练集标注；
- `1_testa_user.csv` 为测试集信息。

---

### 数据文件详细说明

#### 训练集文件 (`1_images.tar.gz`)
- 包含所有用于模型训练的图像数据。
- 图像格式为 `.jpg` 或 `.png`，每张图像都具有高分辨率，便于模型学习细节特征。
- 图像数量较多，总大小约为 11.0GB，确保模型能够充分学习不同场景和条件下的绝缘手套穿戴情况。

#### 测试集文件 (`1_test_images.tar.gz`)
- 包含用于模型评估的图像数据。
- 图像格式与训练集一致，但未提供标注信息，需要通过模型预测生成。
- 总大小约为 2.5GB，图像数量适中，能够有效评估模型性能。

#### 训练集标注文件 (`1_train_rname.csv`)
- 提供了训练图像的详细标注信息，包括图像 ID、类别 ID、边界框坐标和置信度分数。
- 标注内容与上述 `category_id` 对应，帮助模型理解不同类别的特征和分布。
- 文件格式为 CSV，便于导入和处理。

#### 测试集信息文件 (`1_testa_user.csv`)
- 提供了测试图像的基本信息，如图像 ID 等。
- 用于匹配预测结果与实际图像，确保提交的 JSON 文件符合要求。

---

### 示例 JSON 提交文件

以下是一个示例 JSON 提交文件，展示了如何根据检测结果组织数据：

```json
[
    {
        "image_id": 0,
        "category_id": 1,
        "bbox_2d": [100, 200, 300, 400],
        "score": 0.95
    },
    {
        "image_id": 0,
        "category_id": 2,
        "bbox_2d": [150, 250, 350, 450],
        "score": 0.85
    },
    {
        "image_id": 1,
        "category_id": 3,
        "bbox_2d": [50, 100, 250, 300],
        "score": 0.92
    },
    ...
]
```

### 注意事项

- 确保每个检测结果的 `image_id` 和 `category_id` 正确无误。
- 边界框坐标 `[xmin, ymin, xmax, ymax]` 需要准确对应检测对象的位置。
- 置信度分数 `score` 反映模型对检测结果的置信程度，通常取值范围为 0 到 1。

训练“广东电网绝缘手套穿戴检测数据集”需要结合目标检测任务的特点和该数据集的特殊要求（如多类别、合规/不合规判断、以“人”为单位的逻辑推理等）。以下是**完整、系统化的训练流程指南**，涵盖从数据准备到模型部署的全过程。

---

## ✅ 一、任务理解与目标拆解

### 🎯 最终输出要求：
模型需以“人”为单位，输出以下四类结果（`category_id`）：
1. `guarder`：监护人员（佩戴红色袖章）
2. `gloveperson`：规范佩戴绝缘手套人员
3. `wronggloveperson`：不合规佩戴手套人员（裸手、错戴、半戴等）
4. `operator`：手持操作杆或验电笔的人员

> ⚠️ 注意：这不是简单的6类目标检测（badge, person, glove...），而是基于原始标签的**逻辑后处理合成新类别**。

---

## ✅ 二、训练策略设计：两阶段法（推荐）

由于最终类别是复合判断结果，建议采用 **“基础检测 + 后处理逻辑推理”** 的两阶段方法：

| 阶段 | 任务 | 输出 |
|------|------|------|
| **阶段一：基础目标检测** | 检测原始6类对象 | `person`, `badge`, `glove`, `wrongglove`, `operatingbar`, `powerchecker` |
| **阶段二：逻辑融合判断** | 基于检测框空间关系进行规则判断 | `guarder`, `gloveperson`, `wronggloveperson`, `operator` |

---

## ✅ 三、阶段一：基础目标检测训练

### 1. 数据准备

#### （1）解压数据
```bash
tar -xzf 1_images.tar.gz
tar -xzf 1_test_images.tar.gz
```

#### （2）解析 CSV 标注文件
使用 `pandas` 读取 `1_train_rname.csv`，结构化标注信息：

```python
import pandas as pd

df = pd.read_csv("1_train_rname.csv")
# 示例字段：image_id, category_name, xmin, ymin, xmax, ymax, ...
```

#### （3）构建 YOLO 格式标注
将原始类别映射为数字 ID：

| class_id | name              |
|----------|-------------------|
| 0        | person            |
| 1        | badge             |
| 2        | glove             |
| 3        | wrongglove        |
| 4        | operatingbar      |
| 5        | powerchecker      |

创建 YOLO 所需的 `.txt` 文件（每图一个）：
```
class_id center_x center_y w h  # 归一化坐标
```

目录结构示例：
```
dataset/
├── images/
│   ├── train/
│   └── val/
├── labels/
│   ├── train/
│   └── val/
└── data.yaml
```

#### （4）划分训练/验证集
建议按 8:2 或 9:1 划分（原始未提供划分），保留部分用于验证。

---

### 2. 配置 YOLO 训练参数（以 YOLOv8 为例）

#### `data.yaml`
```yaml
train: ./dataset/images/train
val: ./dataset/images/val

nc: 6
names: ['person', 'badge', 'glove', 'wrongglove', 'operatingbar', 'powerchecker']
```

#### 训练命令
```bash
yolo train \
    model=yolov8s.pt \
    data=data.yaml \
    epochs=100 \
    imgsz=640 \
    batch=32 \
    name=power_safety_detection
```

> ✅ 可选更轻量模型 `yolov8n` 用于边缘部署，或 `yolov8m/l` 提升精度。

---

## ✅ 四、阶段二：逻辑后处理（关键步骤）

在推理阶段，对每个 `person` 检测框，分析其周围是否有其他对象，并应用规则判断其身份。

### 逻辑判断规则（Python伪代码）

```python
def judge_person_role(person_box, detections):
    """
    detections: 所有检测结果 [{'class_id': int, 'bbox': [x1,y1,x2,y2], 'score': float}]
    """
    has_badge = False
    has_glove = False
    has_wrongglove = False
    has_tool = False

    for det in detections:
        if iou(person_box, det['bbox']) > 0.5:  # IOU阈值判断是否属于同一人
            if det['class_id'] == 1:  # badge
                has_badge = True
            elif det['class_id'] == 2:  # glove
                has_glove = True
            elif det['class_id'] == 3:  # wrongglove
                has_wrongglove = True
            elif det['class_id'] in [4, 5]:  # operatingbar or powerchecker
                has_tool = True

    # 特殊情况处理（根据题意）
    # 情况1：两只手可见但只戴一只 → 不合规
    # 情况2：只看到一只手且戴一只 → 合规（需姿态估计辅助，否则默认合规）
    
    # 角色判断
    role = None
    if has_badge:
        role = "guarder"
    elif has_glove and not has_wrongglove:
        role = "gloveperson"
    elif has_wrongglove or not has_glove:
        role = "wronggloveperson"
    
    if has_tool:
        return role, "operator"
    else:
        return role, None
```

> 💡 提示：可引入 **人体关键点检测**（如 YOLOv8-pose）提升手部判断准确性。

---

## ✅ 五、生成提交结果（JSON格式）

最终输出符合要求的 JSON 数组：

```json
[
    {
        "image_id": 0,
        "category_id": 1,
        "bbox_2d": [100, 200, 300, 400],
        "score": 0.95
    },
    ...
]
```

### `category_id` 映射表（必须一致）：

| category_id | 对应角色               |
|-------------|------------------------|
| 1           | guarder                |
| 2           | gloveperson            |
| 3           | wronggloveperson       |
| 4           | operator               |

> ❗ 注意：`image_id` 是 `1_testa_user.csv` 中的索引（从 0 开始），最大不超过 599。

---

## ✅ 六、评估与优化建议

### 1. 评估方式
- 使用测试集预测结果提交平台评估；
- 内部可用 mAP@0.5 评估基础检测模型性能。

### 2. 提升精度建议
| 方法 | 说明 |
|------|------|
| 数据增强 | Mosaic、RandomAffine、色彩抖动（尤其光照变化） |
| 添加 Hard Examples | 收集遮挡、小目标、远距离样本 |
| 多模型融合 | YOLOv8 + RT-DETR 提升小目标检测 |
| 引入姿态估计 | 判断手部是否戴手套更准确（推荐 MMPose 或 YOLOv8-pose） |
| 模型蒸馏 | 大模型（YOLOv8m）指导小模型（YOLOv8n）训练，兼顾速度与精度 |

---

## ✅ 七、部署建议

| 场景 | 推荐方案 |
|------|-----------|
| 边缘设备（Jetson） | 导出 ONNX → TensorRT 加速 |
| 视频监控中心 | 多路视频流并行推理（DeepStream） |
| 无人机巡检 | 轻量化模型（YOLOv8n）+ 4G回传告警 |
| Web平台展示 | Flask/FastAPI 接口 + 前端可视化 |

---

## ✅ 八、完整流程图

```
原始图像
   ↓
[YOLOv8 检测] → person, glove, badge, tool, etc.
   ↓
[逻辑融合模块] → guarder, gloveperson, wronggloveperson, operator
   ↓
[生成 JSON 提交文件]
   ↓
上传平台评估
```

---



---

