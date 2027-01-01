# SCU Methods of Mathematical Physics Exam

四川大学 2024--2025 学年第一学期《数学物理方法》自拟期末模拟试卷（C卷）及其答案速查与试题详解（LaTeX 源码）。

## 目录结构

```text
.
├── exam/                           # 期末模拟试卷（ctexart，A3 横向双栏）
│   ├── 数物期末试卷.tex             # 主入口文件
│   ├── preamble.tex                # 导言区配置与自定义命令
│   ├── sections/                   # 分章节内容
│   │   ├── header.tex              # 卷头与评分说明
│   │   ├── part1_problems.tex      # 一、解答题（11 题）
│   │   ├── part2_bonus.tex         # 二、附加题（9 题）
│   │   └── appendix_transforms.tex # 附、参考积分变换
│   └── 数物期末试卷.pdf
└── solutions/                      # 答案速查与试题详解（exam-zh，A3 双栏）
    ├── 数物试卷解析.tex             # 主入口文件
    ├── preamble.tex                # 导言区配置
    ├── figures/                    # 插图及 AxGlyph 源文件
    ├── sections/                   # 分章节与分题源码
    │   ├── 01_quick_answers.tex    # 答案速查
    │   ├── 02_part1.tex            # 解答题总入口
    │   ├── part1/q01.tex..q11.tex  # 解答题逐题源码
    │   ├── 03_part2.tex            # 附加题总入口
    │   ├── part2/b01.tex..b09.tex  # 附加题逐题源码
    │   ├── 04_extensions.tex       # 拓展延伸
    │   └── 05_summary.tex          # 小小总结
    └── 数物试卷解析.pdf
```

## 编译方式

本项目使用 **XeLaTeX** 编译（推荐使用 TeX Live 2024+ 与 `latexmk`）：

```bash
# 编译试卷
cd exam && latexmk -xelatex 数物期末试卷.tex

# 编译解析
cd solutions && latexmk -xelatex 数物试卷解析.tex
```

## 相关链接

- 博客分享页：[数学物理方法试卷及解析 - Asround](https://asround-blog.pages.dev/paper-of-methods-of-mathmatical-physics/)
