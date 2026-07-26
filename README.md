# PETG 3D 打印智能车机械平台

这是一套使用 Autodesk Inventor 完成的智能车机械平台。项目围绕底盘、四轮结构、前轮转向、舵机安装、光栅编码器、控制板和电源布局进行一体化设计，主体机械件采用 PETG 3D 打印制造。

该设计已完成实际生产与装配，共制造 **50 套**，不是仅停留在 CAD 阶段的概念模型。

![智能车实物总览](docs/photos/prototype-overview.jpg)

## 项目特点

- Autodesk Inventor 原生参数化零件与装配工程
- PETG 3D 打印底盘和机械连接件
- 前轮舵机转向机构
- 后轮驱动与光栅编码器结构
- 控制主板、功率板、电池和线束的一体化布局
- 已经过 50 套批量制造与装配验证
- 保留 Pack and Go 生成的完整 Inventor 工作环境

## 实物展示

| 前视图 | 侧视图 |
| --- | --- |
| ![前轮转向与整车布局](docs/photos/prototype-front.jpg) | ![智能车侧视图](docs/photos/prototype-side.jpg) |

![底盘、控制板和编码器组件](docs/photos/prototype-side-left.jpg)

## 使用 Inventor 打开

1. 安装 Autodesk Inventor。
2. 在 Inventor 项目管理器中选择：
   [`inventor/整体测试.ipj`](inventor/整体测试.ipj)
3. 激活该项目后打开主装配：
   [`inventor/整体测试.iam`](inventor/整体测试.iam)
4. 首次打开时检查是否存在未解析引用，再执行“全部更新”。
5. 保存修改前建议另建分支或复制工作目录，不要直接覆盖生产归档版本。

> `inventor/` 是一个完整的 Pack and Go 工作集。为保证装配引用可以继续解析，
> 其中的 `.iam`、`.ipt`、`Design Data` 和 `Templates` 没有按展示分类拆散。

## 机械系统

| 模块 | 代表文件 | 作用 |
| --- | --- | --- |
| 整车装配 | `整体测试.iam` | 汇总底盘、车轮、转向、电控和旗杆 |
| 底盘 | `底板改中.ipt` | 承载电池、电路板和前后机构 |
| 前轮转向 | `舵机固定件.ipt`、`舵向轮连接座*.ipt`、`转向摇臂*.ipt` | 舵机驱动左右前轮转向 |
| 车轮与传动 | `新前轮.ipt`、`新后轮.ipt`、`正齿轮21.ipt` | 行驶与机械传动 |
| 编码器 | `编码器自制齿轮.ipt`、`自制光栅编码器齿轮。新.ipt` | 轮速/里程检测机械结构 |
| 电控模型 | `47115 STC32 base board 2023.ipt`、`47513 Electromagnetic Amplifier(1).iam` | 控制板与功率板空间校核 |
| 电源 | `电池.ipt`、`电池盒.ipt` | 电池安装与固定 |
| 标志结构 | `旗杆.ipt`、`旗杆台.ipt` | 旗帜安装 |

## 仓库结构

```text
.
├── README.md
├── inventor/               # 可直接使用的完整 Inventor 工作集
│   ├── 整体测试.ipj         # Inventor 项目入口
│   ├── 整体测试.iam         # 整车主装配
│   ├── Design Data/        # 材料、样式和设计数据
│   ├── Templates/          # Inventor 模板
│   └── *.ipt / *.iam       # 零件和子装配
├── docs/
│   ├── MANUFACTURING.md    # 制造与维护说明
│   └── photos/             # 实物照片
└── exports/                # STEP、STL、PDF 等通用交付文件
```

## 材料与制造状态

- 主体打印材料：PETG
- 制造方式：FDM 3D 打印
- 已完成数量：50 套
- 状态：已制造、装配并形成实物

详细记录和后续补充项见
[`docs/MANUFACTURING.md`](docs/MANUFACTURING.md)。

## 版本管理说明

Inventor 文件属于二进制工程文件，Git 无法像文本源码一样合并内部差异。建议：

- 一次提交只包含一个明确的机械改动；
- 修改装配时同时提交受影响的零件；
- 不并行修改同一个 `.iam` 或 `.ipt`；
- 发布版本使用 Git Tag，并同步导出 STEP/STL/PDF；
- 上传 GitHub 前根据仓库规模决定是否使用 Git LFS。

## 许可

项目当前未声明开源许可证。除非另有书面许可，设计文件仅用于项目归档与成果展示。
