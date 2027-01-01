# SCU Methods of Mathematical Physics Exam

四川大学 2024--2025 学年第一学期《数学物理方法》自拟期末模拟试卷（C卷）及其答案速查与试题详解（LaTeX 源码与编译 PDF）。

## 免责声明

> **请注意：本卷为学生个人自拟练习卷，试题结构、考试时间、出题风格、难度分布及分数设置均与真实的期末考试试卷迥异，不反映真实考题类型与考察范围，请勿被误导。**

- 本项目最初为作者在学习《数学物理方法》课程期间，出于梳理课程知识体系与练习 LaTeX 排版的目的而编写，题目主要源自课程 PPT 例题/作业变式、个人整理与网络公开题目，仅具一定复习练习与排版参考价值。
- 试卷与解析中的符号及用语习惯主要遵循任课教师授课风格（例如自然常数 $\mathrm{e}$ 采用正体 `\mathrm{e}`、虚数单位 $i$ 采用默认斜体等），与部分主流教材可能存在差异。

## 审核与勘误说明

本试卷与解析的开源版本最终由 **Google Gemini 4 Neon** 全面审核并校订后发布，修正了原作者（Asround）初稿中的部分数学错误、笔误与排版问题。如您在阅读过程中发现仍有错漏，欢迎在 [Issues](https://github.com/Asround/SCU-Methods-of-Mathematical-Physics-Exam/issues) 中提出；后续勘误与核实工作亦将主要借助大模型完成，感谢您的阅读与纠错！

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

## 模板与相关链接

- 博客分享页：[数学物理方法试卷及解析 - Asround](https://asround-blog.pages.dev/paper-of-methods-of-mathmatical-physics/)
- 试卷模板参考：[如何用 LaTeX 出数学卷子？ - 知乎](https://www.zhihu.com/question/402111484)
- 解析模板：[`exam-zh`](https://github.com/stone-zeng/exam-zh)

## 许可协议

本项目采用 [CC BY-SA 4.0](LICENSE)（知识共享署名-相同方式共享 4.0 国际许可协议）开源。
