# 02 - 核心编程与标准库

> **阶段目标**：理解面向对象和模块化组织方式，能安全地处理文件、JSON、异常与常见标准库任务。

## 知识点清单

- [ ] **文件与数据交换**：`with open(...)` 上下文管理器、文本/CSV/JSON 读写、`pathlib` 路径处理
- [ ] **异常处理**：`try / except / else / finally`、常见异常类型、主动 `raise` 与自定义异常
- [ ] **模块与包**：`import` 机制、`__name__ == "__main__"`、按模块拆分多文件代码
- [ ] **面向对象（OOP）**：类与对象、`__init__`、封装/继承/多态、`@property`、`@dataclass`、常用魔术方法（`__str__` / `__repr__`）
- [ ] **Pythonic 进阶特性**：
  - [ ] `lambda` 与高阶函数（`map` / `filter` / `sorted(..., key=...)`）
  - [ ] 迭代器与生成器（`yield`）
  - [ ] 装饰器（理解原理并会写简单装饰器）
- [ ] **高频标准库**：`pathlib`、`datetime`、`json`、`re`（正则）、`collections`、`itertools`

## 参考资料（`python-100-days`）

- `../python-100-days/Day01-20/` 的 **Day 16 ~ Day 20**（函数进阶与面向对象）
- `../python-100-days/Day21-30/` 的 **Day 21 ~ 23、Day 30**（文件、异常、JSON、CSV、正则）
- `../python-100-days/Day31-35/31.Python语言进阶.md`

## 阶段验收练习

1. `todo_app/`：把阶段 1 的通讯录或待办清单改写为 **面向对象 + JSON 持久化 + 多模块结构**
2. `log_parser.py`：用 `pathlib` + `re` + 生成器解析一个日志文件并输出统计结果
