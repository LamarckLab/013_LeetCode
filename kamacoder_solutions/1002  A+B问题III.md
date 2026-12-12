# 1002. A+B问题III

> 模拟 · 基础 · 输入输出练习

[原题链接](https://kamacoder.com/problempage.php?pid=1002) &nbsp;|&nbsp; [← 返回题目索引](../README.md)

---

*01 输入输出 · 哨兵终止 O(N)*
```python
import sys

def main():
    data = sys.stdin.read().split()
    p = 0                              # 游标：下一个要读的 token 下标
    while p < len(data):               # 兜底：数据读完也会自然退出
        a = int(data[p])
        p += 1
        b = int(data[p])
        p += 1
        if a == 0 and b == 0:          # 两个都是 0 才是哨兵，0 5 是合法数据
            return                     # 哨兵这一对不输出，直接结束
        print(a + b)

main()
```
