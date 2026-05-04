---
name: uav-design-toolchain
description: 无人机设计全流程自动化工具链，涵盖概念设计(OpenVSP)→气动分析(XFOIL/AVL/AeroSandbox)→结构建模(CATIA/pycatia)→飞行仿真(JSBSim)→控制设计(MATLAB)。支持Python自动化、参数化设计、多学科优化。
---

# 无人机设计全流程工具链指南

## 概述

本skill提供无人机设计的**完整自动化工具链**，从概念设计到飞行验证：

```
需求确定 → 概念设计 → 气动分析 → 结构建模 → 控制设计 → 飞行仿真
    ↓          ↓          ↓          ↓          ↓          ↓
  参数表    OpenVSP    XFOIL/AVL   CATIA    MATLAB/Python   JSBSim
                               AeroSandbox
```

---

## 一、工具链架构

### 1.1 全流程软件矩阵

| 阶段 | 软件 | 自动化方式 | 开源/商业 | 推荐指数 |
|------|------|-----------|----------|---------|
| 概念设计 | OpenVSP | Python API | 开源 | ⭐⭐⭐⭐⭐ |
| 气动分析(2D) | XFOIL | Python封装 | 开源 | ⭐⭐⭐⭐⭐ |
| 气动分析(3D) | AVL | Python封装 | 开源 | ⭐⭐⭐⭐⭐ |
| 气动优化 | AeroSandbox | Python原生 | 开源 | ⭐⭐⭐⭐⭐ |
| 结构建模 | CATIA V5 | pycatia | 商业 | ⭐⭐⭐⭐ |
| 控制设计 | MATLAB/Simulink | Engine API | 商业 | ⭐⭐⭐⭐ |
| 飞行仿真 | JSBSim | Python模块 | 开源 | ⭐⭐⭐⭐⭐ |
| 可视化 | FlightGear | - | 开源 | ⭐⭐⭐ |

### 1.2 数据流转架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    无人机设计自动化系统                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                  │
│  │ 需求参数  │ →  │ OpenVSP  │ →  │ 气动参数  │                  │
│  │ (JSON)   │    │ 概念设计  │    │ 导出     │                  │
│  └──────────┘    └──────────┘    └──────────┘                  │
│                                        │                        │
│                    ┌───────────────────┼───────────────────┐    │
│                    ↓                   ↓                   ↓    │
│              ┌──────────┐       ┌──────────┐       ┌──────────┐ │
│              │  XFOIL   │       │   AVL    │       │AeroSandbox│ │
│              │ 翼型分析  │       │ 全机稳定性│       │ 一体化优化│ │
│              └──────────┘       └──────────┘       └──────────┘ │
│                    │                   │                   │    │
│                    └───────────────────┼───────────────────┘    │
│                                        ↓                        │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                  │
│  │ JSBSim   │ ←  │ MATLAB   │ ←  │  CATIA   │                  │
│  │ 飞行仿真  │    │ 控制设计  │    │ 结构建模  │                  │
│  └──────────┘    └──────────┘    └──────────┘                  │
│        │                                                        │
│        ↓                                                        │
│  ┌──────────┐                                                   │
│  │FlightGear│                                                   │
│  │ 可视化   │                                                   │
│  └──────────┘                                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 二、概念设计：OpenVSP

### 2.1 环境配置

```bash
# 下载安装
# https://openvsp.org/

# Python API (需匹配编译版本)
import openvsp as vsp
```

### 2.2 核心API模式

```python
import openvsp as vsp

# === 几何创建 ===
wing_id = vsp.AddGeom('WING', '')
fuse_id = vsp.AddGeom('FUSELAGE', '')
prop_id = vsp.AddGeom('PROP', '')

# === 参数设置 ===
vsp.SetParmVal(wing_id, 'Span', 'XSec_1', 15.0)
vsp.SetParmVal(wing_id, 'Root_Chord', 'XSec_1', 2.0)
vsp.SetParmVal(wing_id, 'Sweep', 'XSec_1', 25.0)
vsp.SetParmVal(wing_id, 'Dihedral', 'XSec_1', 5.0)

# === 批量更新（性能优化）===
vsp.Update()  # 一次调用更新所有

# === 错误检查 ===
while vsp.GetNumTotalErrors() > 0:
    err = vsp.PopLastError()
    print(err.GetErrorString())
```

### 2.3 翼型设置

```python
# 方法1: NACA翼型
vsp.SetParmVal(wing_id, 'ThickChord', 'XSecCurve_0', 0.12)  # 12%厚度
vsp.SetParmVal(wing_id, 'Camber', 'XSecCurve_0', 0.02)      # 2%弯度

# 方法2: 导入翼型文件
vsp.ReadFile('naca2412.af')

# 方法3: 四位数系列
vsp.InsertXSec(wing_id, 1, vsp.XS_FOUR_SERIES)
```

### 2.4 VSPAERO气动分析

```python
# 涡格法分析
analysis_name = 'VSPAEROSweep'
vsp.SetAnalysisInputDefaults(analysis_name)

# 设置分析参数
vsp.SetDoubleAnalysisInput(analysis_name, 'AlphaStart', [-5.0])
vsp.SetDoubleAnalysisInput(analysis_name, 'AlphaEnd', [15.0])
vsp.SetIntAnalysisInput(analysis_name, 'AlphaNpts', [21])
vsp.SetDoubleAnalysisInput(analysis_name, 'MachStart', [0.1])

# 执行分析
result_id = vsp.ExecAnalysis(analysis_name)

# 提取结果
cl_vec = vsp.GetDoubleResults(result_id, 'CLtot')
cd_vec = vsp.GetDoubleResults(result_id, 'CDtot')
cm_vec = vsp.GetDoubleResults(result_id, 'CMytot')
```

### 2.5 导出格式

```python
# CAD格式
vsp.SetComputationFileName(vsp.CFD_STL_TYPE, 'aircraft.stl')
vsp.ExportFile('aircraft.step', vsp.SET_ALL, vsp.EXPORT_STEP)

# CFD网格
vsp.ComputeCFDMesh(vsp.SET_ALL, vsp.SET_NONE, vsp.CFD_STL_TYPE)

# DegenGeom (用于其他工具)
vsp.WriteDegenGeomFile('aircraft_DegenGeom.csv')
```

### 2.6 OpenVSP最佳实践

| 技巧 | 说明 |
|------|------|
| 批量设置参数 | 设置多个参数后只调用一次`Update()` |
| 使用Sets | 用`vsp.SetSetFlag()`组织组件 |
| 并行计算 | `vspaero -omp 4`启用OpenMP |
| 检查错误 | 每次操作后检查`GetNumTotalErrors()` |
| 参数化驱动 | 使用DriverGroup控制截面定义方式 |

---

## 三、气动分析：XFOIL & AVL

### 3.1 XFOIL Python自动化

#### AeroSandbox接口（推荐）

```python
from aerosandbox import Airfoil
from aerosandbox.aerodynamics.aero_2D.xfoil import XFoil

# 创建翼型
airfoil = Airfoil("naca2412")

# XFOIL分析
xf = XFoil(
    airfoil=airfoil.repanel(n_points_per_side=100),
    Re=5e5,           # 雷诺数
    mach=0.1,         # 马赫数
    n_crit=9,         # 转捩因子
    max_iter=100,     # 最大迭代
)

# 角度扫描
results = xf.alpha([0, 2, 4, 6, 8, 10, 12])
print(f"CL: {results['CL']}")
print(f"CD: {results['CD']}")
```

#### NeuralFoil（ML加速）

```python
import neuralfoil as nf

# 30x-1000x更快，不会不收敛
aero = nf.get_aero_from_airfoil(
    airfoil="naca4412",
    alpha=np.linspace(-5, 15, 100),
    Re=1e6,
    model_size="xlarge"
)
# 返回: CL, CD, CM, 转捩位置, 置信度
```

### 3.2 XFOIL关键参数

| 参数 | 说明 | 推荐值 |
|------|------|--------|
| `n_crit` | 转捩放大因子 | 高空:12-14, 户外:9-11, 螺旋桨后:4-8 |
| `max_iter` | 粘性迭代限制 | 默认10，困难情况增加 |
| 面板数 | 翼型离散点数 | 160-279 (AeroSandbox默认279) |

### 3.3 AVL Python接口

```python
from avlwrapper import Geometry, Surface, Section, NacaAirfoil, Session, Case

# 定义翼型
airfoil = NacaAirfoil(naca='2412')

# 定义控制面
flap = Control(name="flap", gain=1.0, x_hinge=0.8, duplicate_sign=1.0)

# 定义翼段
root_section = Section(
    leading_edge_point=Point(0, 0, 0),
    chord=1.0,
    airfoil=airfoil,
    controls=[flap]
)

tip_section = Section(
    leading_edge_point=Point(0.3, 5, 0.2),
    chord=0.5,
    airfoil=airfoil
)

# 定义机翼
wing = Surface(
    name="MainWing",
    n_chordwise=8,
    chord_spacing=Spacing.cosine,
    n_spanwise=12,
    span_spacing=Spacing.cosine,
    y_duplicate=0.0,  # 对称
    sections=[root_section, tip_section]
)

# 定义全机
geometry = Geometry(
    name="UAV",
    reference_area=2.0,
    reference_chord=0.75,
    reference_span=10.0,
    reference_point=Point(0.25, 0, 0),
    surfaces=[wing]
)

# 运行分析
case = Case(name='Cruise', alpha=5.0)
session = Session(geometry=geometry, cases=[case])
results = session.get_results()
```

### 3.4 AVL输入文件格式

```
# xxx.avl 几何文件
UAV Design
0.0                    # 马赫数
0  0  0.0             # iYsym iZsym Zsym
2.0  0.75  10.0       # Sref Cref Bref
0.25  0.0  0.0        # Xref Yref Zref

SURFACE
MainWing
8  1.0  12  1.0       # Nchord Cspace Nspan Sspace
YDUPLICATE
0.0
SECTION
0.0  0.0  0.0  1.0  0.0   # xle yle zle chord incidence
NACA
2412
SECTION
0.3  5.0  0.2  0.5  0.0
NACA
2412
```

### 3.5 UAV典型气动参数

#### 雷诺数范围

| UAV类型 | 弦长(m) | 速度(m/s) | Re范围 |
|---------|---------|----------|--------|
| 小型 | 0.15-0.25 | 10-20 | 100k-300k |
| 中型 | 0.3-0.5 | 15-30 | 300k-1M |
| 大型 | 0.5-1.0 | 25-50 | 800k-3M |

#### 推荐翼型

| Re范围 | 推荐翼型 | 特点 |
|--------|---------|------|
| <500k | S1223, E387, SD7037 | 高升力，低Re优化 |
| 500k-1M | NACA 2412, Clark Y, S1214 | 平衡性能 |
| >1M | NACA 63-series, NASA LS | 高速优化 |

---

## 四、一体化优化：AeroSandbox

### 4.1 核心优势

- **自动微分**: CasADi提供精确梯度
- **端到端优化**: 气动+结构+任务一体化
- **统一API**: Python原生，无需文件交换

### 4.2 快速上手

```python
import aerosandbox as asb
import aerosandbox.numpy as np

# 定义飞机
airplane = asb.Airplane(
    name="MyUAV",
    xyz_ref=[0, 0, 0],
    wings=[
        asb.Wing(
            name="MainWing",
            xyz_le=[0, 0, 0],
            symmetric=True,
            xsecs=[
                asb.WingXSec(
                    xyz_le=[0, 0, 0],
                    chord=0.5,
                    twist=3,  # 度
                    airfoil=asb.Airfoil("naca2412"),
                ),
                asb.WingXSec(
                    xyz_le=[0.2, 5, 0.3],
                    chord=0.25,
                    twist=1,
                    airfoil=asb.Airfoil("naca2412"),
                ),
            ],
        ),
        asb.Wing(
            name="HTail",
            xyz_le=[4, 0, 0.5],
            symmetric=True,
            xsecs=[
                asb.WingXSec(chord=0.3, airfoil=asb.Airfoil("naca0012")),
                asb.WingXSec(xyz_le=[0, 1.5, 0], chord=0.15, airfoil=asb.Airfoil("naca0012")),
            ],
        ),
    ],
)

# 涡格法分析
vlm = asb.VortexLatticeMethod(
    airplane=airplane,
    op_point=asb.OperatingPoint(
        velocity=25,  # m/s
        alpha=5,      # deg
    ),
)
results = vlm.run()

print(f"CL = {results['CL']:.4f}")
print(f"CD = {results['CD']:.6f}")
print(f"L/D = {results['CL']/results['CD']:.1f}")
```

### 4.3 优化示例

```python
opti = asb.Opti()

# 设计变量
wingspan = opti.variable(init_guess=10, lower_bound=5)
root_chord = opti.variable(init_guess=0.5, lower_bound=0.2)
taper_ratio = opti.variable(init_guess=0.5, lower_bound=0.3, upper_bound=1.0)

# 定义目标函数
# ... 构建飞机并计算气动 ...

# 约束条件
opti.subject_to(CL >= required_CL)
opti.subject_to(CM_alpha < 0)  # 静稳定
opti.subject_to(wing_weight <= max_weight)

# 目标
opti.minimize(CD)  # 最小化阻力

# 求解
sol = opti.solve()
print(f"优化翼展: {sol(wingspan):.2f} m")
print(f"优化根弦: {sol(root_chord):.3f} m")
```

### 4.4 与其他工具集成

```python
# 导出OpenVSP
airplane.export_OpenVSP_vspscript('uav.vsp3')

# 导出STEP (CAD)
airplane.export_STEP('uav.step')

# AVL接口
avl = asb.AVL(airplane=airplane)
avl.open_interactive()
```

---

## 五、结构建模：CATIA V5 (pycatia)

### 5.1 CATIA界面与导航

```
┌─────────────────────────────────────────────────────────┐
│ 菜单栏：文件、编辑、视图、插入、工具...                    │
├─────────────────────────────────────────────────────────┤
│ 工具栏：常用命令快捷按钮                                  │
├──────────────────┬──────────────────────────────────────┤
│                  │                                      │
│   特征树         │         图形区                        │
│   (Spec Tree)    │       (3D视图)                       │
│                  │                                      │
│   - PartBody     │                                      │
│   - Parameters   │                                      │
│   - Relations    │                                      │
│                  │                                      │
├──────────────────┴──────────────────────────────────────┤
│ 提示区：命令操作提示                                      │
└─────────────────────────────────────────────────────────┘
```

### 5.2 核心快捷键

| 操作 | 快捷键 | 说明 |
|------|--------|------|
| 隐藏/显示特征树 | F3 | 快速获得更大视图空间 |
| 视图旋转 | 鼠标中键拖动 | 3D旋转 |
| 视图平移 | 鼠标中键点击后拖动 | 移动视图 |
| 视图缩放 | Ctrl + 鼠标中键拖动 | 放大缩小 |
| 快速局部放大 | Shift + 中键框选 | 框选区域放大 |
| 属性 | Alt + Enter | 查看元素属性 |
| 撤销 | Ctrl + Z | 撤销操作 |
| 重做 | Ctrl + Y | 重做操作 |
| 保存 | Ctrl + S | 保存文件 |
| 更新 | Ctrl + U | 重新生成模型 |
| 物体选择器 | Ctrl + F11 | 快速选择元素 |

### 5.3 主要工作台（Workbench）

| 工作台 | 路径 | 用途 |
|--------|------|------|
| **零件设计** | Start → Mechanical Design → Part Design | 实体建模 |
| **创成式外形设计** | Start → Shape → Generative Shape Design | 曲面建模 |
| **装配设计** | Start → Mechanical Design → Assembly Design | 装配体 |
| **工程图** | Start → Mechanical Design → Drafting | 2D图纸 |
| **线框和曲面** | Start → Mechanical Design → Wireframe and Surface Design | 基础曲面 |

### 5.4 飞机建模步骤概览

```
┌─────────────────────────────────────────────────────────────┐
│                    飞机CATIA建模流程                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 准备工作                                                 │
│     ├── 确定设计参数（翼展、弦长、后掠角等）                   │
│     ├── 准备翼型数据文件（NACA .dat文件）                     │
│     └── 导入三视图作为参考                                   │
│                                                             │
│  2. 机翼建模                                                 │
│     ├── 创建参考平面（翼根、翼尖）                           │
│     ├── 导入/绘制翼型曲线                                    │
│     ├── 缩放、扭转、平移翼型                                 │
│     └── 多截面曲面生成机翼                                   │
│                                                             │
│  3. 机身建模                                                 │
│     ├── 创建多个截面平面                                     │
│     ├── 绘制各截面轮廓                                       │
│     └── 多截面曲面/放样生成机身                              │
│                                                             │
│  4. 尾翼建模                                                 │
│     ├── 平尾（与机翼类似）                                   │
│     └── 垂尾（对称生成）                                     │
│                                                             │
│  5. 细节与装配                                               │
│     ├── 操纵面切割                                          │
│     ├── 内部结构（翼梁、翼肋）                               │
│     └── 整机装配                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.5 机翼建模详细步骤

```python
# 机翼建模的核心流程（手动操作或pycatia脚本）

# Step 1: 创建参考平面
# - 以YZ平面为参考
# - 偏移创建翼根平面和翼尖平面

# Step 2: 绘制翼型
# - 方法A: 从NACA .dat文件导入坐标点
# - 方法B: 手动绘制样条曲线
# - 方法C: 使用公式生成NACA翼型

# Step 3: 翼型变换
# - 缩放: 根据弦长比例缩放翼型
# - 扭转: 绕前缘点旋转翼型
# - 平移: 移动到正确位置

# Step 4: 生成曲面
# - 使用"多截面曲面"(Multi-sections Surface)
# - 选择翼根和翼尖翼型作为截面
# - 添加引导线（如前缘线）
```

### 5.6 机身建模详细步骤

```python
# 机身建模流程

# Step 1: 创建截面平面
# - 以ZX平面为参考
# - 根据机身外形变化创建多个平行平面

# Step 2: 绘制截面轮廓
# - 在每个平面上绘制机身截面
# - 通常为椭圆形或圆形

# Step 3: 生成机身曲面
# - 使用"多截面曲面"命令
# - 依次选择各截面
# - 设置适当的引导线

# Step 4: 机头处理
# - 使用旋转命令创建机头整流罩
# - 或使用放样曲面
```

### 5.7 环境配置

```bash
pip install pycatia
```

**CATIA配置要求（必须配置否则pycatia无法正常工作）:**
1. 禁用CGR缓存系统
2. 禁用"打开时不激活默认形状"
3. 参数名称不使用反引号

```
路径：Tools → Options → General → Parameters and Measure → Knowledge
```

### 5.8 Python自动化基础代码

```python
from pycatia import catia
from pycatia.mec_mod_interfaces.part_document import PartDocument

# 连接到运行中的CATIA
application = catia()

# 创建新零件
documents = application.documents
part_document: PartDocument = documents.add('Part')
part = part_document.part

# 获取关键对象
bodies = part.bodies
parameters = part.parameters
relations = part.relations
hybrid_bodies = part.hybrid_bodies  # 几何图形集

# 创建几何图形集
geo_set = hybrid_bodies.add()
geo_set.name = "WingGeometry"

# 获取参考平面
origin_elements = part.origin_elements
plane_xy = origin_elements.plane_xy
plane_yz = origin_elements.plane_yz
plane_zx = origin_elements.plane_zx

# 更新零件
part.update()
```

### 5.9 创建参数与公式

```python
from pycatia import catia

application = catia()
part = application.active_document.part
parameters = part.parameters

# 创建长度参数
wing_span = parameters.create_dimension("WING_SPAN", "LENGTH", 2000.0)  # 2000mm

# 创建角度参数
sweep_angle = parameters.create_dimension("SWEEP_ANGLE", "ANGLE", 25.0)  # 25度

# 创建实数参数
taper_ratio = parameters.create_real("TAPER_RATIO", 0.5)

# 创建公式关联
relations = part.relations
relations.create_formula("Formula.Chord", "", tip_chord, "`ROOT_CHORD` * `TAPER_RATIO`")

# 修改参数后自动更新
wing_span.value = 2500.0
part.update()
```

### 5.10 机翼曲面生成示例

```python
from pycatia import catia
from pycatia.mec_mod_interfaces.part_document import PartDocument
from pathlib import Path

# 连接CATIA
application = catia()
documents = application.documents
part_document: PartDocument = documents.add('Part')
part = part_document.part

# 创建几何图形集
hybrid_bodies = part.hybrid_bodies
geo_set = hybrid_bodies.add()
geo_set.name = "Wing"

# 获取曲面工厂
hybrid_shape_factory = part.hybrid_shape_factory

# 读取翼型坐标点（假设从文件读取）
# points_root = [(x1, y1), (x2, y2), ...]  # 翼根翼型点
# points_tip = [(x1, y1), (x2, y2), ...]   # 翼尖翼型点

# 创建翼根样条曲线
spline_root = hybrid_shape_factory.add_new_spline()
spline_root.set_spline_type(0)  # 平面样条
spline_root.set_closing(1)       # 闭合

# 添加点（需要创建点对象和引用）
for pt in points_root:
    point = hybrid_shape_factory.add_new_point_coord(pt[0], pt[1], 0)
    ref_point = part.create_reference_from_object(point)
    spline_root.add_point(ref_point)

geo_set.append_hybrid_shape(spline_root)

# 类似创建翼尖样条曲线...

# 创建多截面曲面（Loft）
loft = hybrid_shape_factory.add_new_loft()
loft.add_section_to_loft(ref_spline_root, 1, None)
loft.add_section_to_loft(ref_spline_tip, 1, None)
geo_set.append_hybrid_shape(loft)

# 更新
part.update()
```

### 5.11 使用上下文管理器

```python
from pycatia.base_interfaces.context import CATIADocHandler
from pycatia.mec_mod_interfaces.part_document import PartDocument

# 自动管理文档生命周期
with CATIADocHandler(new_document='Part') as handler:
    document = handler.document
    part = document.part

    # 执行操作...

    # 保存文件
    document.save_as('C:/path/to/wing.CATPart')
```

### 5.12 参数化设计原理

```
参数(Parameter) ← 公式(Formula) → 几何特征(Feature)
         ↑
    修改参数值
         ↓
    自动更新几何
```

**创建参数步骤:**
1. 点击工具栏中的"公式"图标
2. 选择参数类型（长度、角度、实数等）
3. 输入参数名称和初始值
4. 点击确定

**关联参数与几何:**
1. 双击尺寸约束
2. 在对话框中右键点击数值
3. 选择"编辑公式"
4. 选择已创建的参数
5. 确定后，约束后会出现fx标记

### 5.13 关联设计（Publication发布机制）

```
┌─────────────────────────────────────────────────────────┐
│                   关联设计流程                           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  零件A (骨架零件)                                        │
│     └── 发布关键几何元素 (Publication)                   │
│              ↓                                          │
│  零件B (详细设计)                                        │
│     └── 复制 → 特殊粘贴 → "作为结果与链接"               │
│              ↓                                          │
│  修改零件A → 自动更新零件B                               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**操作步骤：**
1. 在骨架零件中，右键点击几何元素 → Publication
2. 在目标零件中，复制已发布的元素
3. 使用"特殊粘贴" → "作为结果与链接"
4. 修改源零件，目标零件自动更新

### 5.14 关键设计参数表

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `WING_SPAN` | LENGTH | 翼展 (mm) |
| `ROOT_CHORD` | LENGTH | 翼根弦长 |
| `TIP_CHORD` | LENGTH | 翼尖弦长 |
| `SWEEP_ANGLE` | ANGLE | 后掠角 (deg) |
| `DIHEDRAL` | ANGLE | 上反角 |
| `TWIST_ANGLE` | ANGLE | 翼尖扭转角 |
| `FUSELAGE_LENGTH` | LENGTH | 机长 |
| `FUSELAGE_DIAMETER` | LENGTH | 机身直径 |

### 5.15 VBA宏开发

**宏录制：**
1. Tools → Macros → Start Recording
2. 选择保存位置（VBA项目或外部文件）
3. 执行操作
4. 停止录制

**宏保存位置：**
| 位置 | 特点 |
|------|------|
| 当前文档 | 随文档分发，仅当前文档可用 |
| VBA项目 | 全局可用，适合个人工具库 |
| 外部文件(.catvba) | 可共享，适合团队使用 |

**VBA基础代码模板:**
```vba
' 连接CATIA应用
Dim CATIA As Application
Set CATIA = GetObject(, "CATIA.Application")

' 如果CATIA未运行
If CATIA Is Nothing Then
    Set CATIA = CreateObject("CATIA.Application")
End If

' 获取当前文档
Dim doc As Document
Set doc = CATIA.ActiveDocument

' 获取Part对象
Dim part As Part
Set part = doc.Part

' 获取选择对象
Dim sel As Selection
Set sel = doc.Selection
```

**批处理模式:**
```bash
# 命令行批处理运行CATIA宏
CNEXT.exe -batch -macro C:\path\to\macro.catvba
```

### 5.16 创成式外形设计（GSD）核心命令

**线框命令（Wireframe）:**

| 命令 | 功能 | 飞机设计应用 |
|------|------|-------------|
| Point | 创建点 | 翼型坐标点 |
| Line | 创建直线 | 前缘线、后缘线 |
| Plane | 创建平面 | 翼型参考平面 |
| Spline | 样条曲线 | 翼型轮廓 |
| Helix | 螺旋线 | 螺旋桨 |
| Corner | 倒角 | 圆角处理 |
| Projection | 投影 | 曲面上的曲线 |
| Intersection | 求交 | 截面线 |

**曲面命令（Surfaces）:**

| 命令 | 功能 | 飞机设计应用 |
|------|------|-------------|
| Extrude | 拉伸曲面 | 简单翼型 |
| Revolve | 旋转曲面 | 机头整流罩 |
| Offset | 偏移曲面 | 蒙皮厚度 |
| Sweep | 扫掠曲面 | 复杂外形 |
| Fill | 填充曲面 | 封闭区域 |
| Multi-sections | 多截面曲面 | **机翼、机身** |
| Blend | 过渡曲面 | 曲面拼接 |

**操作命令（Operations）:**

| 命令 | 功能 | 用途 |
|------|------|------|
| Join | 接合 | 合并多个曲面 |
| Heal | 修复 | 修复曲面间隙 |
| Split | 分割 | 切割曲面 |
| Trim | 修剪 | 修剪相交曲面 |
| Extract | 提取 | 提取边界线 |
| Fillet | 倒圆 | 圆角处理 |

### 5.17 曲面质量检查

```
Analysis → Connect Checker
```
- 检查曲面连续性（G0, G1, G2）
- 识别间隙和重叠

### 5.18 常见问题与解决方案

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| 曲面无法生成 | 截面数量不足 | 添加引导线或中间截面 |
| 更新失败 | 参数冲突 | 检查参数依赖关系 |
| 文件无法保存 | 文件被占用 | 关闭其他引用 |
| pycatia连接失败 | CATIA未运行 | 先启动CATIA |

### 5.19 性能优化建议

1. **隐藏不需要的元素** - 减少显示负担
2. **使用几何图形集组织特征** - 便于管理
3. **适时使用"仅当前几何体"模式** - 提高操作效率
4. **定期清理临时文件** - CATTemp, CATSettings

### 5.20 翼型数据来源

- [Airfoil Tools](http://airfoiltools.com/) - NACA系列翼型
- [UIUC Airfoil Database](https://m-selig.ae.illinois.edu/ads.html) - 低速翼型
- .dat文件格式：每行两个数值（x, y坐标）

### 5.21 pycatia示例脚本

pycatia仓库提供丰富的示例：
- `wing_surface_from_naca_profile.py` - NACA翼型生成机翼曲面
- `example__hybrid_shape_factory__*.py` - 曲面建模示例
- `example__parameters__001.py` - 参数化设计示例

### 5.22 学习资源

| 资源 | 链接 |
|------|------|
| pycatia官方文档 | https://pycatia.readthedocs.io |
| pycatia GitHub | https://github.com/evereux/pycatia |
| CATIA V5 Automation Help | CATIA安装目录\code\bin\V5Automation.chm |

---

## 六、飞行仿真：JSBSim

### 6.1 Python集成

```bash
pip install jsbsim
```

```python
import jsbsim

# 创建飞行力学模型
fdm = jsbsim.FGFDMExec(None)

# 加载飞机配置
fdm.load_model('c172p')

# 设置初始条件
fdm['ic/h-sl-ft'] = 5000      # 高度 (ft)
fdm['ic/vc-kts'] = 100        # 校准空速 (kts)
fdm['ic/theta-deg'] = 0       # 俯仰角

# 运行初始条件
fdm.run_ic()

# 仿真循环
while fdm.run():
    # 获取状态
    altitude = fdm['position/h-sl-ft']
    velocity = fdm['velocities/vc-kts']
    alpha = fdm['aero/alpha-deg']

    # 设置控制输入
    fdm['fcs/throttle-cmd-norm'] = 0.7
    fdm['fcs/elevator-cmd-norm'] = 0.0

    # 记录数据...
```

### 6.2 飞机配置文件

**目录结构:**
```
aircraft/my_uav/
├── my_uav.xml      # 主配置
├── Metrics.xml     # 几何参数
├── Mass.xml        # 质量惯性
├── Aero.xml        # 气动系数
├── Propulsion.xml  # 推进系统
└── initCruise.xml  # 初始条件
```

**主配置示例:**
```xml
<?xml version="1.0"?>
<fdm_config name="MyUAV" version="3.0">
    <fileheader>
        <author>Designer</author>
        <filecreationDate>2026-03</filecreationDate>
        <description>Custom UAV</description>
    </fileheader>

    <metrics file="Metrics.xml"/>
    <mass_balance file="Mass.xml"/>
    <aerodynamics file="Aero.xml"/>
    <propulsion file="Propulsion.xml"/>
</fdm_config>
```

**气动系数示例:**
```xml
<aerodynamics>
    <axis name="LIFT">
        <function name="aero/force/Lift_alpha">
            <description>Lift due to alpha</description>
            <product>
                <property>aero/qbar-area</property>
                <table>
                    <independentVar lookup="row">aero/alpha-rad</independentVar>
                    <tableData>
                        -0.20 -0.2
                         0.00  0.0
                         0.10  0.6
                         0.20  1.0
                         0.30  1.1
                    </tableData>
                </table>
            </product>
        </function>
    </axis>
</aerodynamics>
```

### 6.3 四旋翼配置示例

```xml
<!-- F450四旋翼 -->
<propulsion>
    <engine file="DJI_E305" name="front_right">
        <thruster file="DJI_9450">
            <location unit="M">
                <x>-0.165</x> <y>0.165</y> <z>0.025</z>
            </location>
            <orient unit="DEG">
                <roll>0</roll> <pitch>90</pitch> <yaw>0</yaw>
            </orient>
            <sense>1.0</sense>  <!-- CW/CCW -->
        </thruster>
    </engine>
    <!-- 其他三个电机... -->
</propulsion>

<!-- 控制混合器 -->
<flight_control>
    <channel name="ControlMixer">
        <summer name="cmdFrontRight">
            <input>fcs/throttle</input>
            <input>fcs/roll_cmd</input>
            <input>fcs/pitch_cmd</input>
            <input>fcs/yaw_cmd</input>
        </summer>
    </channel>
</flight_control>
```

### 6.4 输出日志

```xml
<output name="flight_log.csv" type="CSV" rate="10">
    <simulation>ON</simulation>
    <atmosphere>OFF</atmosphere>
    <massprops>OFF</massprops>
    <rates>ON</rates>
    <velocities>ON</velocities>
    <position>ON</position>
    <coefficients>ON</coefficients>
    <ground_reactions>OFF</ground_reactions>
</output>
```

---

## 七、控制设计：MATLAB/Simulink

### 7.1 UAV Toolbox

```matlab
% 创建固定翼引导模型
model = uavGuidanceModel('fixedwing');

% 设置参数
model.LiftCoeff = 0.8;
model.DragCoeff = 0.05;

% 模拟
state = model.state;
deriv = model.derivative(state, control);
```

### 7.2 PID控制设计

```matlab
% 创建传递函数
sys = tf([1], [1, 2, 1]);

% 自动调参
[C, info] = pidtune(sys, 'PID');

% 验证稳定裕度
margin(C * sys);
```

### 7.3 Python-MATLAB集成

```python
import matlab.engine

# 启动MATLAB引擎
eng = matlab.engine.start_matlab()

# 调用MATLAB函数
result = eng.eval('2 + 3')

# 使用UAV Toolbox
eng.workspace['altitude'] = 1000.0
eng.eval('traj = waypointTrajectory([0 0 altitude; 1000 0 altitude]);')

# 关闭
eng.quit()
```

### 7.4 代码生成

**目标硬件:**
- Pixhawk Autopilot (PX4)
- ArduPilot
- 自定义嵌入式系统

```matlab
% 生成C代码
slbuild('my_controller');

% 部署到Pixhawk
deploy(ctrlModel, 'Pixhawk');
```

---

## 八、完整自动化流程示例

### 8.1 Python主控脚本架构

```python
#!/usr/bin/env python3
"""
无人机设计自动化主控脚本
"""
import json
import aerosandbox as asb
import jsbsim
# import openvsp as vsp  # 如有安装

class UVADesignAutomation:
    def __init__(self, requirements_file):
        with open(requirements_file) as f:
            self.req = json.load(f)

    def conceptual_design(self):
        """概念设计阶段"""
        # OpenVSP参数化建模
        pass

    def aerodynamic_analysis(self):
        """气动分析阶段"""
        # AeroSandbox VLM分析
        self.airplane = asb.Airplane(...)
        self.vlm = asb.VortexLatticeMethod(self.airplane, ...)
        self.aero_results = self.vlm.run()

    def structural_design(self):
        """结构设计阶段"""
        # pycatia建模
        pass

    def flight_simulation(self):
        """飞行仿真阶段"""
        self.fdm = jsbsim.FGFDMExec(None)
        self.fdm.load_model('my_uav')
        # 运行仿真...

    def validate(self):
        """设计验证"""
        # 检查是否满足需求
        pass

    def run(self):
        """运行完整流程"""
        self.conceptual_design()
        self.aerodynamic_analysis()
        self.structural_design()
        self.flight_simulation()
        return self.validate()

if __name__ == '__main__':
    design = UVADesignAutomation('requirements.json')
    success = design.run()
    print(f"设计{'成功' if success else '失败'}")
```

### 8.2 需求文件示例

```json
{
    "mission": "surveillance",
    "payload_weight_kg": 2.0,
    "range_km": 50,
    "endurance_min": 60,
    "cruise_speed_ms": 25,
    "max_altitude_m": 3000,
    "layout": "fixed_wing",
    "constraints": {
        "wing_span_max_m": 5.0,
        "static_margin_min": 0.05
    }
}
```

---

## 九、学习资源

### 9.1 官方文档

| 工具 | 文档链接 |
|------|---------|
| OpenVSP | https://openvsp.org/wiki/doku.php |
| XFOIL | https://web.mit.edu/drela/Public/web/xfoil/ |
| AVL | https://web.mit.edu/drela/Public/web/avl/ |
| AeroSandbox | https://aerosandbox.readthedocs.io |
| NeuralFoil | https://github.com/peterdsharpe/NeuralFoil |
| JSBSim | https://jsbsim-team.github.io/jsbsim-reference-manual/ |
| pycatia | https://pycatia.readthedocs.io |
| MATLAB UAV | https://www.mathworks.com/help/uav/ |

### 9.2 GitHub仓库

| 项目 | Stars | 用途 |
|------|-------|------|
| OpenVSP | 699+ | 概念设计 |
| AeroSandbox | 高 | 一体化优化 |
| NeuralFoil | 新 | ML翼型分析 |
| JSBSim | 1.9k+ | 飞行仿真 |
| pycatia | 315+ | CATIA自动化 |
| AVLWrapper | - | AVL Python接口 |

### 9.3 NASA Ground School

OpenVSP官方培训课程:
- Core Concepts & Interface
- Wing/Fuselage Modeling
- VSPAERO Analysis
- Mesh Export

---

## 十、故障排查

### 10.1 常见问题

| 问题 | 工具 | 解决方案 |
|------|------|---------|
| XFOIL不收敛 | XFOIL | 降低alpha步长，增加max_iter |
| VLM结果不准 | AVL | 增加网格密度，检查截面对齐 |
| pycatia连接失败 | CATIA | 确保CATIA已启动，检查COM配置 |
| 仿真不稳定 | JSBSim | 检查气动系数符号，验证CG位置 |
| 优化无解 | AeroSandbox | 放宽约束，检查初始猜测值 |

### 10.2 性能优化

1. **批量操作**: 设置多个参数后只更新一次
2. **并行计算**: 使用OpenMP或多进程
3. **缓存结果**: 避免重复计算
4. **简化模型**: 概念阶段使用低精度模型

---

## 检查清单

开始无人机设计前确认:

- [ ] Python环境配置完成 (>=3.9)
- [ ] 核心库已安装: aerosandbox, jsbsim, numpy, scipy
- [ ] CATIA V5已安装并配置 (如需结构建模)
- [ ] 设计需求已明确 (任务、载重、航程、速度)
- [ ] 参考翼型数据已准备
- [ ] 目标平台已确定 (固定翼/旋翼)
