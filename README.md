# SCU Methods of Mathematical Physics Exam

四川大学 2024--2025 学年第一学期《数学物理方法》自拟期末模拟试卷（C卷）及其答案速查与试题详解（LaTeX 源码）。

## 目录结构

- `exam/`：期末模拟试卷（`ctexart`，A3 横向双栏）
- `solutions/`：答案速查、试题详解与拓展延伸（`exam-zh`，A3 双栏）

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
