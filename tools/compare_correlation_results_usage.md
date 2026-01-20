# 相关性优化结果对比工具使用指南

## 概述

`compare_correlation_results.py` 是一个用于对比和分析相关性优化结果的工具。它可以帮助你：

1. **算法对比**：比较不同相关性算法的表现
2. **参数对比**：比较不同窗口和阈值组合的效果
3. **周期对比**：比较不同持有期的表现
4. **最佳/最差组合**：找出表现最好和最差的参数组合

## 基本用法

### 1. 完整对比（默认）

```bash
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --output-dir outputs
```

这会生成所有类型的对比报告。

### 2. 指定对比类型

```bash
# 只对比算法
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --compare algorithms

# 只对比参数
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --compare parameters

# 只对比持有期
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --compare periods
```

### 3. 使用不同指标

```bash
# 使用胜率提升（默认）
python python/tools/compare_correlation_results.py \
    --metric win_rate_lift

# 使用过滤后胜率
python python/tools/compare_correlation_results.py \
    --metric filtered_win_rate

# 使用过滤后平均收益
python python/tools/compare_correlation_results.py \
    --metric filtered_avg_return

# 使用盈亏比
python python/tools/compare_correlation_results.py \
    --metric profit_loss_ratio
```

### 4. 调整显示数量

```bash
# 显示前20个最佳组合
python python/tools/compare_correlation_results.py \
    --top-n 20
```

## 输出文件

工具会在指定的输出目录生成以下文件：

1. **`algorithm_comparison.csv`** - 算法对比表
   - 按算法分组，显示各指标的平均值、标准差、最小值、最大值等

2. **`parameter_comparison.csv`** - 参数对比表
   - 按窗口和阈值分组，显示各指标的平均值

3. **`period_comparison.csv`** - 持有期对比表
   - 按持有期分组，显示各指标的平均值

4. **`best_combinations.csv`** - 最佳组合列表
   - 按指定指标排序的前N个最佳组合

5. **`worst_combinations.csv`** - 最差组合列表
   - 按指定指标排序的前N个最差组合

6. **`comparison_summary.txt`** - 文本摘要报告
   - 包含整体统计、最佳/最差组合、算法对比、周期对比等

## 结果解读

### 算法对比

查看 `algorithm_comparison.csv`，重点关注：

- **`win_rate_lift_mean`**: 平均胜率提升（越高越好）
- **`filtered_win_rate_mean`**: 过滤后平均胜率（越高越好）
- **`filtered_avg_return_mean`**: 过滤后平均收益（越高越好）
- **`profit_loss_ratio_mean`**: 平均盈亏比（越高越好）
- **`max_drawdown_mean`**: 平均最大回撤（越低越好）

### 参数对比

查看 `parameter_comparison.csv`，找出：

- 哪些窗口和阈值组合表现最好
- 是否存在参数敏感性问题
- 最优参数范围

### 周期对比

查看 `period_comparison.csv`，了解：

- 不同持有期的表现差异
- 相关性过滤在不同持有期的有效性
- 最优持有期范围

### 最佳组合

查看 `best_combinations.csv`，获取：

- 具体的最佳参数组合
- 对应的性能指标
- 可用于实际交易的配置

## 示例分析流程

### 步骤1：整体概览

```bash
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --output-dir outputs
```

查看 `comparison_summary.txt` 了解整体情况。

### 步骤2：深入分析算法

```bash
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --compare algorithms \
    --output-dir outputs
```

查看 `algorithm_comparison.csv`，找出表现最好的算法。

### 步骤3：优化参数

```bash
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --compare parameters \
    --output-dir outputs
```

查看 `parameter_comparison.csv`，找出最优参数范围。

### 步骤4：选择最佳组合

查看 `best_combinations.csv`，选择适合你交易策略的组合。

## 注意事项

1. **指标选择**：不同指标可能给出不同的排序，建议综合多个指标判断
2. **样本量**：注意 `filtered_count` 和 `total_count`，样本量太小的结果可能不稳定
3. **过拟合风险**：最佳组合可能是在特定数据上过拟合，需要验证
4. **交易成本**：实际应用时需要考虑交易成本对收益的影响

## 高级用法

### 自定义输出目录

```bash
python python/tools/compare_correlation_results.py \
    --results outputs/optimization_results.csv \
    --output-dir results/analysis_20250120
```

### 结合其他工具

可以将对比结果与其他分析工具结合使用，例如：

```bash
# 生成对比报告
python python/tools/compare_correlation_results.py --results outputs/optimization_results.csv

# 使用 Python 进一步分析
python -c "
import pandas as pd
df = pd.read_csv('outputs/best_combinations.csv')
print(df[df['filtered_count'] > 10])  # 只显示样本量大于10的组合
"
```

## 常见问题

**Q: 为什么所有 win_rate_lift 都是负数？**

A: 这可能表示相关性过滤在当前数据上效果不佳，或者阈值设置过高导致过滤掉太多样本。建议：
- 降低阈值
- 检查数据质量
- 尝试不同的算法

**Q: 如何判断结果是否可靠？**

A: 关注以下指标：
- `filtered_count`: 过滤后的样本数量（应该足够大）
- `win_rate_lift_std`: 标准差（越小越稳定）
- 多个持有期的一致性

**Q: 最佳组合可以直接用于交易吗？**

A: 不建议直接使用。应该：
1. 在样本外数据上验证
2. 考虑交易成本
3. 进行风险控制
4. 小仓位测试
