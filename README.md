# LaTeX 模板仓库

个人 LaTeX 模板集合，提供常用的文档模板和配置。

## 目录结构

```
LatexTemplate
├── .vscode/              # VS Code LaTeX 工作区配置
│   └── settings.json     # LaTeX Workshop 编译和 PDF 查看配置
│
├── QuickCheckBook/        # LaTeX 速查手册模板
│   ├── Latex速查.tex      # LaTeX 常用命令速查文档
│   └── tmp/              # 编译输出目录
│
├── Notes_on_"Paper"_Template/  # Paper 模板笔记
│   └── tmp/              # 编译输出目录
│
├── docs/                  # 文档资料
│   └── references.md     # LaTeX 参考资料链接
│
└── README.md             # 本文档
```

## .vscode/settings.json

VS Code LaTeX Workshop 扩展配置，包含：

- **编译工具**：支持 XeLaTeX 和 PdfLaTeX 两种编译链
- **输出目录**：编译产物输出到各目录的 `tmp/` 子目录
- **PDF 预览**：支持 PDF 反色模式（夜间阅读）
- **自动保存**：编辑器延迟自动保存

编译快捷键：`Ctrl+Alt+B`（或 `Cmd+Alt+B`）

## QuickCheckBook/

LaTeX 速查手册模板，包含常用命令和语法示例，适合日常编写文档时快速查阅。

## Notes_on_"Paper"_Template/

Paper 模板的学习笔记，记录模板使用方法。

## docs/

存放相关文档和外部参考资料链接。

## 编译输出目录

各模板的 `tmp/` 目录用于存放编译过程中生成的辅助文件（.aux, .log, .synctex.gz 等），这些文件不需要提交到仓库。
