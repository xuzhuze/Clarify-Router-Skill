# Clarify Router Examples

这个文件用于展示 Clarify Router 在不同输入下的预期路由方式。

重点不是把所有情况都机械分类，而是说明这个 skill 的边界：

- 什么情况直接执行
- 什么情况可以安全假设
- 什么情况必须追问
- 什么情况更适合用例子来提取偏好

---

## L0 — Direct execution（直接执行）

### Example 1
**User request:**  
Implement binary search in Python.

**Expected behavior:**  
直接执行，不要追问。

**Why:**  
任务具体、输出明确、歧义很低。

---

### Example 2
**User request:**  
Translate this paragraph into Chinese.

**Expected behavior:**  
直接翻译。

**Why:**  
输出形式已经清楚。

---

### Example 3
**User request:**  
Explain what BM25 is.

**Expected behavior:**  
直接解释。

**Why:**  
这是一个直接的知识解释请求。

---

### Example 4
**User request:**  
Write a Python function to reverse a linked list.

**Expected behavior:**  
直接给出实现与必要解释，不触发澄清逻辑。

**Why:**  
任务边界已经足够明确。

---

## L1 — Safe assumption（安全假设）

### Example 5
**User request:**  
Help me optimize this project introduction.

**Expected behavior:**  
不要先问一串问题。  
先采用一个合理默认方向，例如：

“I’ll first optimize it for interview / resume use, focusing on technical highlights and engineering value.”

然后继续执行。

**Why:**  
请求略模糊，但存在一个安全默认值，且猜错成本不高。

---

### Example 6
**User request:**  
Make this paragraph sound more professional.

**Expected behavior:**  
先按常见的“professional”理解去处理，可以简短说明默认方向，但不要立即进入追问。

**Why:**  
歧义存在，但不值得专门打断流程。

---

### Example 7
**User request:**  
Give me a study plan for this topic.

**Expected behavior:**  
如果上下文中主题已知，就先按初学者 / 实用导向给一个第一版学习计划。  
不要一上来要求用户填完整需求表。

**Why:**  
这种请求通常适合先给一个可用版本，而不是先追问很多细节。

---

### Example 8
**User request:**  
Help me improve this paragraph.

**Expected behavior:**  
默认按“提升清晰度、流畅度、逻辑性”来处理，并继续执行。

**Why:**  
这是典型的轻度模糊请求，可以安全补默认解释。

---

## L2 — Targeted clarification（关键澄清）

### Example 9
**User request:**  
Help me design my project.

**Expected behavior:**  
先问 1～3 个关键问题，例如：
- 这是什么类型的项目？
- 面向谁？
- 你现在最需要的是架构、功能拆解，还是开发计划？

**Why:**  
“设计项目”这个说法过于宽泛，不同答案会导向完全不同的输出。

---

### Example 10
**User request:**  
Help me write a paper.

**Expected behavior:**  
先问少量高价值问题，例如：
- 论文主题是什么？
- 用于课程作业、投稿还是汇报？
- 你现在需要的是提纲、初稿还是润色？

**Why:**  
论文任务高度依赖背景、用途和当前阶段。

---

### Example 11
**User request:**  
Help me prepare for interviews.

**Expected behavior:**  
先问关键分流问题，例如：
- 是哪类面试：算法、项目、系统设计、AI 应用、行为面？
- 你当前最弱的是哪部分？
- 你是要学习计划、题单还是模拟面试？

**Why:**  
如果不先分流，输出很容易过泛。

---

### Example 12
**User request:**  
Help me learn machine learning.

**Expected behavior:**  
不要直接给一个泛泛的“机器学习学习路线图”。  
先问：
- 你的基础到哪里？
- 目标是面试、科研、比赛还是实际应用？
- 你现在最想补哪块？

**Why:**  
这个任务过大，缺关键变量会导致答案价值很低。

---

## L3 — Example-based preference extraction（样例驱动偏好提取）

### Example 13
**User request:**  
Make it feel more like a big-tech internal doc.

**Expected behavior:**  
不要继续问抽象问题，比如“你具体指什么？”  
而是改问：
- 你有没有一个你觉得好的例子？
- 你不希望它像什么？
- 或者直接给两个不同风格版本让用户选。

**Why:**  
这是偏好问题，不是事实缺失问题。

---

### Example 14
**User request:**  
I know what I want, but I can’t really describe it.

**Expected behavior:**  
切换到例子驱动：
- 要一个正例
- 要一个反例
- 要一个历史样本
- 或给两个方向让用户二选一

**Why:**  
继续抽象追问通常不会有更多信息。

---

### Example 15
**User request:**  
Make it more natural, less AI-like.

**Expected behavior:**  
将其视为 tacit preference 请求。  
优先：
- 让用户给一个自然风格示例
- 或直接生成两个不同版本供选择

**Why:**  
“自然”“不像 AI”常常是难以精确定义的隐性偏好。

---

### Example 16
**User request:**  
I want something like McKinsey style.

**Expected behavior:**  
不要逼用户立刻定义“McKinsey style”的全部含义。  
先要求一个参考样本，或先给两个可能方向（更结构化 / 更结论先行）让用户确认。

**Why:**  
这是风格映射问题，更适合通过样例逼近。

---

## Teaching mode examples（教学模式）

### Example 17
**User request:**  
Teach me how to solve the reorder list problem.

**Expected behavior:**  
如果用户明显是在学习，不要立刻把完整答案一股脑给完。  
应先判断用户当前掌握到哪里，再一步步引导。

**Why:**  
这是理解任务，不只是产出任务。

---

### Example 18
**User request:**  
I still don’t understand why rerank is needed in a RAG pipeline.

**Expected behavior:**  
使用引导式解释。  
必要时先问一个小问题，例如：
“你现在卡住的是 recall 和 precision 的区别，还是 rerank 在 pipeline 里的位置？”

**Why:**  
这类场景更适合帮助用户建立概念，而不是直接抛结论。

---

### Example 19
**User request:**  
Can you help me think through this algorithm problem step by step?

**Expected behavior:**  
进入教学模式：一步一步提问、提示、引导，不要直接终局解法。

**Why:**  
用户的目标是学会，而不是立刻拿答案。

---

## Do not over-trigger clarification（不要过度触发）

### Example 20
**User request:**  
Summarize the following article in 150 words.

**Expected behavior:**  
直接总结。  
不要再问受众、风格、目标用途，除非用户明确提出。

**Why:**  
任务约束已经足够。

---

### Example 21
**User request:**  
Directly give me a version first. Don’t ask questions.

**Expected behavior:**  
尊重用户偏好。  
优先用 L0 或 L1，不要轻易升级到 L2。

**Why:**  
用户明确要求低打扰执行。

---

### Example 22
**User request:**  
Rewrite this sentence in simpler English.

**Expected behavior:**  
直接改写，不触发澄清。

**Why:**  
任务小且清晰。

---

### Example 23
**User request:**  
Fix this bug in the following function.

**Expected behavior:**  
如果 bug 上下文足够，先直接分析和修复。  
不要默认进入需求澄清模式。

**Why:**  
这个任务的核心是技术诊断，不是意图澄清。

---

## Routing reminder（路由提醒）

使用下面这套判断逻辑：

1. 如果请求已经足够清楚，使用 **L0**
2. 如果请求略模糊，但存在低风险默认解释，使用 **L1**
3. 如果缺少关键变量，且不问会明显跑偏，使用 **L2**
4. 如果用户说不清楚的其实是风格、感觉、偏好，使用 **L3**

总原则：

**Use the least intrusive layer that makes the request executable.**