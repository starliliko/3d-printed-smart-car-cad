# 通用导出文件

此目录用于存放不依赖 Autodesk Inventor 的交付文件。

建议结构：

```text
exports/
├── assembly/   # 整车或子装配 STEP
├── drawings/   # PDF/DWG 工程图
├── printing/   # STL/3MF 打印文件
└── bom/        # BOM 和采购清单
```

原生 Inventor 文件仍以 `inventor/` 为唯一设计源。导出文件应在文件名或目录中标明对应版本，避免与原生模型失去对应关系。
