# 财务分析工作流

## 流程概述
用户输入财务数据 → 数据识别与验证 → 路由到对应分析模块 → 执行分析 → 生成报告 → 输出

## 详细步骤

### Step 1: 数据输入
- 用户提供 `finance_data`（财务数据文本）
- 用户指定 `data_type`：report/expense/budget
- 可选：`period`、`industry`、`compare_data`

### Step 2: 数据识别与验证
- 检查数据是否为空
- 识别数据类型格式
- 提取关键数值字段
- 验证数值格式是否正确
- 如数据格式有问题，引导用户提供正确格式

### Step 3: 路由选择
- data_type = "report" → 调用 financial-report prompt
- data_type = "expense" → 调用 expense-analysis prompt
- data_type = "budget" → 调用 budget-comparison prompt
- 未识别 → 自动检测数据类型

### Step 4: 分析执行
- 加载对应分析框架
- 计算关键指标
- 执行异常检测
- 生成分析结论
- 准备改善建议

### Step 5: 报告生成
- 按结构化格式组织分析结果
- 添加趋势标记（↑/↓/→）
- 标注风险点（⚠️）
- 格式化数值和百分比

### Step 6: 输出
- 返回结构化文本报告
- 如果数据量过大，先给摘要再提供详细分析
- 在最后提供数据改进建议（如补充哪些数据可以分析更准确）
