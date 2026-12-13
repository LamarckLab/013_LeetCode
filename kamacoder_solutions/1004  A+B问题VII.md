# 1004. A+B问题VII

> 模拟 · 基础 · 输出格式

[原题链接](https://kamacoder.com/problempage.php?pid=1004) &nbsp;|&nbsp; [← 返回题目索引](../README.md)

---

*01 输入输出 · 读到 EOF + 每行后接空行 O(N)*
```python
import sys

def main():
    data = sys.stdin.read().split()
    for i in range(0, len(data), 2):       # 步长 2，i 落在每一对的第一个数上
        print(int(data[i]) + int(data[i+1]))
        print()                            # 一个空行 = 一个单独的 \n

main()
```
