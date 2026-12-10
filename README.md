# Compiler

用 C 从零实现一个小型 C 子集编译器的学习项目，目标是把编译器前端的每一步亲手走一遍。

## 进度

| 阶段 | 文件 | 状态 |
|---|---|---|
| 词法分析 | `src/lexer.c`、`src/token.c` | ✅ |
| 语法分析（递归下降 + AST） | `src/parser.c`、`src/ast.c` | ✅ |
| 语义分析（符号表、类型检查、作用域） | `src/semantic.c` | ✅ |
| 中间代码生成（IR） | `src/ir.c` | 🚧 进行中 |
| 优化 / 目标代码生成 | — | 未开始 |

支持的语法示例（`test_file/test_simple.c`）：

```c
int add(int a, int b) { return a + b; }

int main() {
  int x = 1 + 2 * 3;
  int y = add(x, 10);
  if (y > 15) { return 1; }
  return 0;
}
```

## 构建与运行

```bash
make        # 构建
make run    # 跑演示
make test   # 测试词法分析器
make clean
```

> Makefile 目前写的是 `SHELL = cmd.exe`，在 Windows 下开发；在 macOS/Linux 上需要去掉这一行。

## 学习笔记

`docs/` 下是每一课的讲解：

1. [词法分析](docs/lesson_01_lexical_analysis.md)
2. [语法分析](docs/lesson_02_syntax_analysis.md)
3. [语义分析](docs/lesson_03_semantic_analysis.md)
4. [中间代码生成](docs/lesson_04_ir_generation.md)

整体路线见 [compiler_learning_roadmap.md](docs/compiler_learning_roadmap.md)。学习过程借助了 AI 讲解，`Step-by-Step Compiler Guide.md` 是当时的对话记录。
