# Python 基础学习助手

一个专为 Python 初学者设计的智能学习助手，提供知识点讲解、代码纠错优化、学习路径规划和练习题生成等功能。

---

## 前置说明

### 适用场景

- **Python 初学者**：刚开始学习 Python 编程，需要系统性的知识讲解
- **自学者**：没有固定课程安排，需要个性化的学习路径
- **代码练习者**：写完代码后需要检查错误和优化建议
- **面试准备者**：需要针对性练习题来巩固知识点

### 前置条件

- 无需 Python 环境配置，本 Skill 专注于知识讲解和代码分析
- 如需运行示例代码，建议 Python 版本 >= 3.8
- 建议具备基本的计算机操作能力

---

## 使用指令

### 指令 1：知识点讲解

当你需要学习某个 Python 知识点时，使用以下指令：

```
@python-learning-assistant /explain [知识点名称]

请详细讲解这个知识点，包括：
1. 概念定义：用通俗语言解释是什么
2. 核心语法：展示标准写法
3. 使用场景：什么时候会用到
4. 注意事项：常见坑点和易错点
5. 相关知识点：可以延伸学习的内容

示例代码要求：
- 提供 3 个递进式示例：基础用法 → 进阶用法 → 实际应用
- 每行代码都要有中文注释
- 示例要贴近实际开发场景
```

### 指令 2：代码纠错与优化

当你有 Python 代码需要检查或优化时，使用以下指令：

```
@python-learning-assistant /review

请分析以下 Python 代码：
```python
[粘贴你的代码]
```

请按以下格式输出：

## 🔍 问题诊断
- 列出所有语法错误（如果有）
- 列出潜在的运行时错误
- 列出代码风格问题（不符合 PEP8 等）

## 🐛 错误修正
提供修正后的完整代码，每行添加中文注释

## ⚡ 优化建议
- 性能优化：时间/空间复杂度改进
- 代码简洁性：如何用更 Pythonic 的方式写
- 可读性：命名、结构、文档字符串建议

## 📝 代码审查清单
- [ ] 是否处理了边界情况
- [ ] 是否有适当的错误处理
- [ ] 变量命名是否清晰
- [ ] 是否有必要的注释
```

### 指令 3：生成学习路径

当你需要规划 Python 学习路线时，使用以下指令：

```
@python-learning-assistant /roadmap

请为我生成 Python 基础学习路径。

我的情况：
- 编程经验：[零基础/有其他语言基础]
- 学习目标：[兴趣/工作/考试/其他]
- 每周可用时间：[X 小时]

请提供：
1. 分阶段学习计划（建议 4-8 周）
2. 每个阶段的学习目标和重点
3. 推荐的学习资源（文档/视频/书籍）
4. 每个阶段的自测标准
5. 关键知识点的学习顺序图
```

### 指令 4：生成练习题

当你需要练习题来巩固知识时，使用以下指令：

```
@python-learning-assistant /practice [知识点]

请生成针对 [知识点] 的练习题。

要求：
- 难度分布：基础 40% / 中等 40% / 困难 20%
- 题型包括：选择题、填空题、编程题
- 编程题要有明确的题目描述、输入输出示例
- 提供参考答案和详细解析
- 困难题目可以给出提示
```

---

## 示例

### 示例 1：知识点讲解

**用户输入**：
```
@python-learning-assistant /explain 列表推导式
```

**预期输出**：

---

# 📚 Python 列表推导式（List Comprehension）

## 1. 概念定义

列表推导式是 Python 中一种**简洁、高效**的创建列表的方式，可以用一行代码替代多行循环。

核心思想：基于现有列表（或可迭代对象），通过表达式快速生成新列表。

## 2. 核心语法

```python
# 基本语法
[表达式 for 变量 in 可迭代对象]

# 带条件的语法
[表达式 for 变量 in 可迭代对象 if 条件]

# 多重循环语法
[表达式 for 变量1 in 可迭代对象1 for 变量2 in 可迭代对象2]
```

## 3. 使用场景

- 需要基于现有数据生成新列表
- 需要对列表元素进行筛选
- 需要对列表元素进行转换
- 替代简单的 `for` 循环创建列表

## 4. 注意事项

| ⚠️ 注意点 | 说明 |
|-----------|------|
| 可读性 | 过于复杂的推导式会降低可读性，复杂逻辑建议用普通循环 |
| 内存占用 | 会一次性生成完整列表，大数据量建议使用生成器表达式 |
| 调试困难 | 出错时堆栈信息不如普通循环清晰 |

## 5. 相关知识点

- 字典推导式、集合推导式
- 生成器表达式 `(x for x in iterable)`
- `map()`、`filter()` 函数

---

## 示例代码

### 示例 1：基础用法 - 生成平方数列表

```python
# 普通写法：用 for 循环创建列表
squares = []
for x in range(5):
    squares.append(x ** 2)
print(squares)  # 输出: [0, 1, 4, 9, 16]

# 列表推导式写法：一行代码实现同样功能
squares = [x ** 2 for x in range(5)]
print(squares)  # 输出: [0, 1, 4, 9, 16]
```

### 示例 2：进阶用法 - 带条件筛选

```python
# 筛选出 1-20 中的偶数
# 语法：[表达式 for 变量 in 可迭代对象 if 条件]
even_numbers = [x for x in range(1, 21) if x % 2 == 0]
print(even_numbers)  # 输出: [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

# 筛选并转换：提取长度大于 3 的单词，并转为大写
words = ["apple", "hi", "banana", "ok", "cherry"]
long_words = [word.upper() for word in words if len(word) > 3]
print(long_words)  # 输出: ['APPLE', 'BANANA', 'CHERRY']
```

### 示例 3：实际应用 - 处理数据

```python
# 场景：从嵌套列表中提取所有学生的成绩
# 数据：每个班级的成绩列表
all_classes = [
    ["张三", 85, 90, 78],
    ["李四", 92, 88, 95],
    ["王五", 78, 85, 80]
]

# 提取所有成绩（跳过姓名）
# 使用双重循环：外层遍历班级，内层遍历成绩
all_scores = [score for student in all_classes for score in student[1:]]
print(f"所有成绩: {all_scores}")
# 输出: [85, 90, 78, 92, 88, 95, 78, 85, 80]

# 计算平均分
average = sum(all_scores) / len(all_scores)
print(f"平均分: {average:.2f}")  # 输出: 平均分: 85.67

# 找出所有及格的成绩（>=60）
passing_scores = [score for score in all_scores if score >= 60]
print(f"及格成绩数: {len(passing_scores)}")  # 输出: 及格成绩数: 9
```

---

### 示例 2：代码纠错与优化

**用户输入**：
```
@python-learning-assistant /review

请分析以下 Python 代码：
```python
def find_max(numbers):
    max = 0
    for i in numbers:
        if i > max:
            max = i
    return max

print(find_max([-5, -2, -10]))
```
```

**预期输出**：

---

## 🔍 问题诊断

### 1. 逻辑错误（严重）
- **问题**：`max` 初始值设为 `0`，当列表全是负数时会返回错误的最大值 `0`
- **影响**：`find_max([-5, -2, -10])` 错误返回 `0` 而非 `-2`

### 2. 代码风格问题
- **问题**：使用 `max` 作为变量名，覆盖了 Python 内置函数 `max()`
- **影响**：后续代码无法使用内置 `max()` 函数

### 3. 代码可读性
- **变量名**：`i` 作为迭代变量名不够清晰，建议用 `num` 或 `n`

---

## 🐛 错误修正

```python
def find_max(numbers):
    """
    找出列表中的最大值
    参数: numbers - 数字列表
    返回: 列表中的最大值
    """
    # 边界情况：空列表
    if not numbers:
        return None
    
    # 初始化最大值为列表第一个元素，避免负数问题
    max_val = numbers[0]
    
    # 遍历列表找出最大值
    for num in numbers:
        if num > max_val:
            max_val = num
    
    return max_val

# 测试用例
print(find_max([-5, -2, -10]))  # 输出: -2
print(find_max([3, 1, 4, 1, 5]))  # 输出: 5
print(find_max([]))  # 输出: None
```

---

## ⚡ 优化建议

### 1. 使用内置函数（推荐）

```python
def find_max(numbers):
    """使用内置 max 函数，简洁且高效"""
    if not numbers:
        return None
    return max(numbers)

# 或更简洁的写法（但需注意可读性）
def find_max(numbers):
    return max(numbers) if numbers else None
```

### 2. 处理异常情况

```python
def find_max(numbers):
    """
    增强版：处理更多边界情况
    """
    # 检查输入类型
    if not isinstance(numbers, (list, tuple)):
        raise TypeError("输入必须是列表或元组")
    
    # 检查是否为空
    if len(numbers) == 0:
        return None
    
    # 检查元素是否都是数字
    for num in numbers:
        if not isinstance(num, (int, float)):
            raise ValueError(f"列表中包含非数字元素: {num}")
    
    return max(numbers)
```

---

## 📝 代码审查清单

- [x] 处理了空列表的边界情况
- [x] 修正了变量命名冲突（避免覆盖内置函数）
- [x] 添加了函数文档字符串
- [x] 变量命名清晰（`num` 替代 `i`）
- [x] 提供了测试用例验证正确性

---

### 示例 3：生成学习路径

**用户输入**：
```
@python-learning-assistant /roadmap

我的情况：
- 编程经验：零基础
- 学习目标：想从事数据分析工作
- 每周可用时间：10 小时
```

**预期输出**：

---

# 🐍 Python 基础学习路径（6 周计划）

## 个人情况适配

| 项目 | 内容 |
|------|------|
| 学习背景 | 零基础 |
| 学习目标 | 数据分析 |
| 每周投入 | 10 小时 |
| 预计时长 | 6 周（60 小时） |

---

## 📅 第一阶段：Python 入门（第 1-2 周）

### 学习目标
- 搭建 Python 环境
- 掌握基本语法和数据类型
- 理解程序的基本结构

### 学习内容

| 周次 | 主题 | 具体内容 |
|------|------|----------|
| 第 1 周 | 环境 & 基础 | 安装 Python、变量、数据类型、输入输出 |
| 第 2 周 | 流程控制 | 条件语句（if/else）、循环（for/while）、逻辑运算 |

### 推荐资源
- 📺 视频：B站《Python入门教程》（小甲鱼）
- 📖 文档：[Python官方教程](https://docs.python.org/zh-cn/3/tutorial/)
- 📚 书籍：《Python编程：从入门到实践》第 1-6 章

### 自测标准
- [ ] 能独立编写计算器程序（加减乘除）
- [ ] 能理解并调试简单的错误信息
- [ ] 能用循环打印九九乘法表

---

## 📅 第二阶段：数据结构（第 3 周）

### 学习目标
- 掌握 Python 核心数据结构
- 理解可变与不可变类型的区别

### 学习内容

| 天数 | 主题 |
|------|------|
| 1-2 | 字符串操作：索引、切片、常用方法 |
| 3-4 | 列表：增删改查、排序、列表推导式 |
| 5-6 | 字典和集合：键值对操作、去重 |
| 7 | 元组：不可变序列的应用场景 |

### 推荐资源
- 📖 文档：[Python数据结构](https://docs.python.org/zh-cn/3/tutorial/datastructures.html)
- 🎮 练习：[LeetCode 简单题 - 数组相关](https://leetcode.cn/)

### 自测标准
- [ ] 能用列表推导式处理数据
- [ ] 能用字典统计词频
- [ ] 能选择合适的数据结构存储不同类型的数据

---

## 📅 第三阶段：函数与模块（第 4 周）

### 学习目标
- 掌握函数的定义和调用
- 理解参数传递和作用域
- 学会使用第三方模块

### 学习内容

| 天数 | 主题 |
|------|------|
| 1-2 | 函数基础：定义、参数、返回值 |
| 3 | 高级特性：默认参数、*args、**kwargs |
| 4-5 | 模块和包：import、pip 安装 |
| 6-7 | 文件操作：读写 txt/csv 文件 |

### 推荐资源
- 📖 文档：[Python模块](https://docs.python.org/zh-cn/3/tutorial/modules.html)
- 📚 书籍：《Python编程：从入门到实践》第 8-10 章

### 自测标准
- [ ] 能编写含多个函数的模块化程序
- [ ] 能使用 pip 安装 pandas/numpy
- [ ] 能读写 CSV 文件并处理数据

---

## 📅 第四阶段：面向对象基础（第 5 周）

### 学习目标
- 理解面向对象编程思想
- 掌握类和对象的基本使用

### 学习内容

| 天数 | 主题 |
|------|------|
| 1-2 | 类与对象：定义、实例化、属性 |
| 3-4 | 方法：实例方法、类方法、静态方法 |
| 5-6 | 继承与多态 |
| 7 | 魔术方法：__str__, __repr__ |

### 推荐资源
- 📖 文档：[Python类](https://docs.python.org/zh-cn/3/tutorial/classes.html)

### 自测标准
- [ ] 能设计简单的类（如：学生类、书籍类）
- [ ] 能理解 self 的含义

---

## 📅 第五阶段：数据分析入门（第 6 周）

### 学习目标
- 了解数据分析工作流程
- 掌握 Pandas 基础操作

### 学习内容

| 天数 | 主题 |
|------|------|
| 1-2 | NumPy 基础：数组操作 |
| 3-5 | Pandas：DataFrame、数据筛选、分组聚合 |
| 6-7 | 项目实践：分析一份真实数据集 |

### 推荐资源
- 📖 文档：[Pandas官方文档](https://pandas.pydata.org/docs/)
- 📚 书籍：《利用Python进行数据分析》

### 自测标准
- [ ] 能用 Pandas 读取 CSV/Excel
- [ ] 能进行数据清洗（处理缺失值、重复值）
- [ ] 能生成简单的数据统计报告

---

## 🗺️ 知识点学习顺序图

```
第 1-2 周        第 3 周         第 4 周         第 5 周         第 6 周
┌────────┐    ┌────────┐    ┌────────┐    ┌────────┐    ┌────────┐
│ 基础语法 │ → │ 数据结构 │ → │ 函数模块 │ → │ 面向对象 │ → │ 数据分析 │
│ 变量类型 │    │ 列表字典 │    │ 文件操作 │    │ 类与对象 │    │ Pandas │
│ 流程控制 │    │ 字符串  │    │ pip使用  │    │ 继承    │    │ NumPy  │
└────────┘    └────────┘    └────────┘    └────────┘    └────────┘
```

---

## 💡 学习建议

1. **每天编码**：即使只有 30 分钟，也要动手写代码
2. **做笔记**：记录遇到的问题和解决方案
3. **参与社区**：遇到问题去 CSDN、StackOverflow 搜索
4. **小项目驱动**：每学完一个阶段，尝试做一个小项目

---

### 示例 4：生成练习题

**用户输入**：
```
@python-learning-assistant /practice 字典操作
```

**预期输出**：

---

# 📝 Python 字典操作练习题

---

## 一、选择题（基础 40%）

### 题目 1
以下哪个语句可以正确创建一个空字典？

A. `d = []`
B. `d = ()`
C. `d = {}`
D. `d = ""`

<details>
<summary>点击查看答案</summary>

**答案：C**

**解析：**
- A 创建的是空列表
- B 创建的是空元组
- C 创建的是空字典 ✅
- D 创建的是空字符串

</details>

### 题目 2
执行以下代码后，`d` 的值是什么？

```python
d = {"a": 1, "b": 2}
d["c"] = d.get("c", 0) + 3
```

A. `{"a": 1, "b": 2}`
B. `{"a": 1, "b": 2, "c": 3}`
C. `{"a": 1, "b": 2, "c": 0}`
D. 抛出 KeyError

<details>
<summary>点击查看答案</summary>

**答案：B**

**解析：**
- `d.get("c", 0)` 获取键 "c" 的值，不存在时返回默认值 0
- 所以 `d["c"] = 0 + 3 = 3`
- 最终字典为 `{"a": 1, "b": 2, "c": 3}`

</details>

---

## 二、填空题（中等 40%）

### 题目 3
补全代码，统计字符串中每个字符出现的次数：

```python
text = "hello python"
count = {}
for char in text:
    count[char] = _________________
print(count)
```

<details>
<summary>点击查看答案</summary>

**答案：**
```python
count[char] = count.get(char, 0) + 1
```

**解析：**
- `count.get(char, 0)` 安全获取当前字符的计数，不存在返回 0
- 加 1 后更新计数

**输出：**
```python
{'h': 2, 'e': 1, 'l': 2, 'o': 2, ' ': 1, 'p': 1, 'y': 1, 't': 1, 'n': 1}
```

</details>

### 题目 4
将两个列表合并为一个字典：

```python
keys = ["name", "age", "city"]
values = ["Alice", 25, "Beijing"]

# 使用 zip 和 dict 函数
info = _________________
print(info)
```

<details>
<summary>点击查看答案</summary>

**答案：**
```python
info = dict(zip(keys, values))
```

**解析：**
- `zip(keys, values)` 将两个列表配对成元组序列
- `dict()` 将元组序列转换为字典

**输出：**
```python
{'name': 'Alice', 'age': 25, 'city': 'Beijing'}
```

</details>

---

## 三、编程题（困难 20%）

### 题目 5：学生成绩管理系统 ⭐⭐⭐

**题目描述：**

编写一个函数 `analyze_scores(scores)`，分析班级学生成绩。

**输入：**
```python
scores = {
    "张三": {"语文": 85, "数学": 90, "英语": 78},
    "李四": {"语文": 92, "数学": 88, "英语": 95},
    "王五": {"语文": 78, "数学": 85, "英语": 80}
}
```

**要求：**
1. 计算每个学生的平均分
2. 计算每门课程的平均分
3. 找出总分最高的学生
4. 返回格式化的统计结果

**输出示例：**
```python
{
    "学生平均分": {"张三": 84.33, "李四": 91.67, "王五": 81.00},
    "课程平均分": {"语文": 85.00, "数学": 87.67, "英语": 84.33},
    "最高分学生": "李四"
}
```

<details>
<summary>💡 提示（先尝试自己写）</summary>

1. 使用嵌套字典遍历 `for student, subjects in scores.items()`
2. 计算学生平均分：`sum(subjects.values()) / len(subjects)`
3. 计算课程平均分需要遍历所有学生的同一门课
4. 比较总分时可以用 `sum()` 计算每个学生的总分

</details>

<details>
<summary>点击查看参考答案</summary>

```python
def analyze_scores(scores):
    """
    分析学生成绩
    参数: scores - 嵌套字典，{学生名: {科目: 成绩}}
    返回: 统计结果字典
    """
    result = {
        "学生平均分": {},
        "课程平均分": {},
        "最高分学生": ""
    }
    
    # 1. 计算每个学生的平均分
    max_total = 0  # 记录最高分
    top_student = ""  # 记录最高分学生
    
    for student, subjects in scores.items():
        # 计算该学生所有科目的平均分
        avg = sum(subjects.values()) / len(subjects)
        result["学生平均分"][student] = round(avg, 2)
        
        # 记录总分最高的学生
        total = sum(subjects.values())
        if total > max_total:
            max_total = total
            top_student = student
    
    result["最高分学生"] = top_student
    
    # 2. 计算每门课程的平均分
    # 先获取所有科目名
    subjects = list(scores.values())[0].keys()
    
    for subject in subjects:
        # 收集所有学生该科目的成绩
        subject_scores = [scores[student][subject] for student in scores]
        avg = sum(subject_scores) / len(subject_scores)
        result["课程平均分"][subject] = round(avg, 2)
    
    return result


# 测试数据
scores = {
    "张三": {"语文": 85, "数学": 90, "英语": 78},
    "李四": {"语文": 92, "数学": 88, "英语": 95},
    "王五": {"语文": 78, "数学": 85, "英语": 80}
}

# 运行并打印结果
import pprint
pprint.pprint(analyze_scores(scores))

# 输出:
# {'学生平均分': {'张三': 84.33, '李四': 91.67, '王五': 81.0},
#  '课程平均分': {'语文': 85.0, '数学': 87.67, '英语': 84.33},
#  '最高分学生': '李四'}
```

**关键点解析：**

1. **字典遍历**：使用 `.items()` 同时获取键和值
2. **嵌套访问**：`scores[student][subject]` 访问嵌套字典
3. **列表推导式**：`[scores[student][subject] for student in scores]` 优雅地收集数据
4. **四舍五入**：`round(avg, 2)` 保留两位小数

</details>

---

## 📊 难度分布总结

| 难度 | 题目数 | 占比 | 目标 |
|------|--------|------|------|
| 基础 | 2 | 40% | 巩固基础语法 |
| 中等 | 2 | 40% | 提升应用能力 |
| 困难 | 1 | 20% | 挑战综合编程 |

---

## 🎯 自我评估

完成练习后，检查以下技能点：

- [ ] 掌握字典的创建和基本操作（增删改查）
- [ ] 理解 `get()` 方法的使用场景
- [ ] 能使用 `zip()` 合并数据为字典
- [ ] 能处理嵌套字典的遍历
- [ ] 能综合运用字典解决实际问题

如果某些点不熟悉，建议回顾相关知识点！

---

## 目录结构

```
python-learning-assistant/
├── SKILL.md          # 本文件，包含完整的使用说明
└── examples/         # 可选：示例文件目录
    ├── explain_example.md
    ├── review_example.md
    ├── roadmap_example.md
    └── practice_example.md
```

---

## 版本信息

- **版本**：v1.0.0
- **更新日期**：2026-04-08
- **适用 Python 版本**：3.8+
- **作者**：Kimi Code Skill
