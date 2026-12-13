# 1005. A+B问题VIII

> 模拟 · 基础 · 循环

[原题链接](https://kamacoder.com/problempage.php?pid=1005) &nbsp;|&nbsp; [← 返回题目索引](../README.md)

---

*01 输入输出 · 三层嵌套 + 块内空行分隔 O(N)*
```python
import sys

def main():
    data = sys.stdin.read().split()
    p = 0
    while p < len(data):                   # 测试数据有多个 N 块
        N = int(data[p])                   # 这个块里有几行
        p += 1
        for i in range(N):
            M = int(data[p])               # 这一行有几个数
            p += 1
            total = 0
            for _ in range(M):
                total += int(data[p])
                p += 1
            print(total)
            if i < N - 1:                  # 空行是分隔符不是后缀，块内最后一行不加
                print()

main()
```
