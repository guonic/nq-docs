# CorrelationOptimizer 调试指南

当 `CorrelationOptimizer` 返回 `total_count=0` 或没有结果时，按以下步骤排查：

## 1. 检查日志中的关键信息

### 1.1 日期匹配检查
查看日志中是否有以下信息：
```
Date overlap: X dates overlap between daily_ranks, correlation_matrices, and return_matrix. Return matrix has Y unique symbols
```

**如果日期不匹配：**
- 检查 `daily_ranks` 的日期范围
- 检查 `return_matrix` 的日期范围
- 检查 `correlation_matrices` 的日期范围
- 确保三个数据源的日期有重叠

### 1.2 Symbol 匹配检查
查看日志中是否有以下信息：
```
Sample daily_ranks symbols (first 3 dates, top_k=20): [...], Sample return_matrix symbols: [...]
```

**如果 symbol 不匹配：**
- 检查 `daily_ranks` 中的 symbol 格式（例如：`000001.SZ` vs `000001_SZ`）
- 检查 `return_matrix` 中的 symbol 格式
- 检查 `instruments` 列表是否过滤掉了某些 symbol

### 1.3 Symbol 过滤统计
查看日志中是否有以下信息：
```
Symbol filtering: X out of Y symbols filtered out (not in return_matrix) for date ...
```

**如果所有 symbol 都被过滤：**
- 说明 `daily_ranks` 中的 symbol 都不在 `return_matrix` 中
- 需要检查 `ReturnMatrixGenerator.generate()` 中的 `instruments` 参数

## 2. 检查数据源

### 2.1 检查 return_matrix.csv
```python
import pandas as pd

# 加载 return_matrix
return_matrix = pd.read_csv('outputs/return_matrix.csv', index_col=[0, 1])

# 检查日期
print("Return matrix dates:", sorted(set(return_matrix.index.get_level_values(0))))

# 检查 symbols
print("Return matrix symbols:", sorted(set(return_matrix.index.get_level_values(1))))

# 检查数据量
print("Return matrix shape:", return_matrix.shape)
```

### 2.2 检查 daily_ranks
```python
# 在 test_correlation_optimization.py 中添加调试代码
for date, ranks_df in sorted(daily_ranks.items())[:3]:
    print(f"Date: {date}")
    print(f"Top K symbols: {ranks_df.head(20)['symbol'].tolist()}")
    print(f"Symbols in return_matrix: {[s for s in ranks_df.head(20)['symbol'].tolist() if s in return_matrix.index.get_level_values(1)]}")
```

### 2.3 检查 instruments 列表
```python
# 检查 instruments 列表
print(f"Total instruments: {len(instruments)}")
print(f"Sample instruments: {instruments[:10]}")

# 检查 daily_ranks 中的 symbol 是否在 instruments 中
all_daily_ranks_symbols = set()
for date, ranks_df in daily_ranks.items():
    all_daily_ranks_symbols.update(ranks_df.head(20)['symbol'].tolist())

missing_in_instruments = all_daily_ranks_symbols - set(instruments)
if missing_in_instruments:
    print(f"Symbols in daily_ranks but not in instruments: {missing_in_instruments}")
```

## 3. 常见问题及解决方案

### 问题 1: Symbol 格式不一致

**症状：**
- 日期匹配，但 `total_count=0`
- 日志显示 symbol 列表不同

**解决方案：**
```python
# 在 ReturnMatrixGenerator.generate() 中，确保 symbol 格式一致
# 检查 instruments 列表中的 symbol 格式
# 确保 daily_ranks 和 return_matrix 使用相同的 symbol 格式
```

### 问题 2: instruments 列表过滤掉了所有 symbol

**症状：**
- `return_matrix` 为空或只有很少的 symbol
- 日志显示所有 symbol 都被过滤

**解决方案：**
```python
# 在 test_correlation_optimization.py 中，确保 instruments 列表包含所有需要的 symbol
# 或者修改 ReturnMatrixGenerator.generate()，不进行 symbol 过滤
```

### 问题 3: return_matrix 生成时数据不足

**症状：**
- `return_matrix` 中某些日期的数据缺失
- forward return 计算失败

**解决方案：**
```python
# 检查价格数据是否足够
# 确保加载的价格数据包含足够的历史数据用于计算 forward returns
# 检查 _calculate_forward_return() 方法是否正确处理了数据不足的情况
```

## 4. 添加调试代码

在 `correlation_optimizer.py` 的 `_evaluate_filtering` 方法中添加更详细的调试信息：

```python
# 在循环开始前添加
logger.info(f"Processing {len(overlap_dates)} overlapping dates")
logger.info(f"Return matrix symbols: {list(sorted(return_matrix_symbols))[:20]}")

# 在循环中添加
for date in sorted(overlap_dates):
    ranks_df = daily_ranks[date]
    top_k_stocks = ranks_df.head(self.top_k)['symbol'].tolist()
    
    # 添加调试信息
    logger.debug(f"Date {date}: Top K symbols: {top_k_stocks}")
    
    # 过滤 symbol
    original_count = len(top_k_stocks)
    top_k_stocks = [s for s in top_k_stocks if s in return_matrix_symbols]
    
    if len(top_k_stocks) == 0:
        logger.warning(
            f"Date {date}: All {original_count} symbols filtered out. "
            f"Original: {ranks_df.head(self.top_k)['symbol'].tolist()}"
        )
        continue
    
    logger.debug(f"Date {date}: After filtering: {len(top_k_stocks)} symbols: {top_k_stocks}")
    
    # 继续处理...
    for symbol in top_k_stocks:
        if (date, symbol) not in return_matrix.index:
            logger.warning(f"Date {date}, Symbol {symbol}: Not in return_matrix index")
            continue
```

## 5. 验证数据一致性

创建一个验证脚本：

```python
#!/usr/bin/env python3
"""验证数据一致性脚本"""

import pandas as pd
from pathlib import Path

# 加载 return_matrix
return_matrix_path = Path("outputs/return_matrix.csv")
if return_matrix_path.exists():
    return_matrix = pd.read_csv(return_matrix_path, index_col=[0, 1])
    
    print("=" * 80)
    print("Return Matrix Analysis")
    print("=" * 80)
    print(f"Shape: {return_matrix.shape}")
    print(f"Dates: {len(set(return_matrix.index.get_level_values(0)))} unique dates")
    print(f"Symbols: {len(set(return_matrix.index.get_level_values(1)))} unique symbols")
    print(f"\nSample dates: {sorted(set(return_matrix.index.get_level_values(0)))[:5]}")
    print(f"Sample symbols: {sorted(set(return_matrix.index.get_level_values(1)))[:10]}")
    
    # 检查每个日期的 symbol 数量
    date_symbol_counts = return_matrix.groupby(level=0).size()
    print(f"\nSymbols per date:")
    print(date_symbol_counts.head(10))
    
    # 检查是否有缺失值
    print(f"\nMissing values per column:")
    print(return_matrix.isna().sum())
else:
    print("Return matrix file not found!")
```

## 6. 检查关键代码位置

### 6.1 ReturnMatrixGenerator.generate()
**位置：** `python/nq/analysis/correlation/return_matrix_generator.py`

**检查点：**
- 第 117 行：`if symbol not in instruments: continue` - 这里会过滤 symbol
- 确保 `instruments` 参数包含所有需要的 symbol

### 6.2 CorrelationOptimizer._evaluate_filtering()
**位置：** `python/nq/analysis/correlation/correlation_optimizer.py`

**检查点：**
- 第 378 行：`return_matrix_symbols = set(return_matrix.index.get_level_values(1))` - 提取 symbol 集合
- 第 429 行：`top_k_stocks = [s for s in top_k_stocks if s in return_matrix_symbols]` - 过滤 symbol
- 第 454 行：`if (date, symbol) not in return_matrix.index:` - 检查 (date, symbol) 组合

## 7. 运行单元测试

运行单元测试来验证逻辑：

```bash
cd python
python -m unittest tests.unit.test_correlation_optimizer -v
```

如果测试失败，查看测试输出中的详细信息。

## 8. 快速诊断命令

```bash
# 检查 return_matrix 的内容
python -c "
import pandas as pd
df = pd.read_csv('outputs/return_matrix.csv', index_col=[0, 1])
print('Dates:', sorted(set(df.index.get_level_values(0)))[:5])
print('Symbols:', sorted(set(df.index.get_level_values(1)))[:10])
print('Shape:', df.shape)
"

# 检查日志中的关键信息
grep -E "Date overlap|Symbol filtering|Sample.*symbols|total_count" logs/r2.log | head -20
```

## 9. 如果仍然失败

如果按照以上步骤仍然无法解决问题，请收集以下信息：

1. **完整的日志文件**（至少包含优化阶段的日志）
2. **return_matrix.csv** 文件
3. **instruments 列表**（在 test_correlation_optimization.py 中打印）
4. **daily_ranks 的样本数据**（前3个日期的 top_k symbols）
5. **运行环境信息**（Python 版本、依赖包版本等）

然后检查：
- `return_matrix` 的索引结构是否正确（MultiIndex with date and symbol）
- `daily_ranks` 中的 symbol 格式是否与 `return_matrix` 一致
- `instruments` 列表是否包含了所有需要的 symbol
