# Python 实用小技巧 🐍

## 1. 列表推导式

```python
# 传统写法
squares = []
for i in range(10):
    squares.append(i ** 2)

# 推导式（一行搞定）
squares = [i ** 2 for i in range(10)]
```

## 2. 字典的 get() 方法

```python
# 避免 KeyError
data = {"name": "Alice"}
print(data.get("age", "未知"))  # 输出：未知
```

## 3. f-string 格式化

```python
name = "World"
print(f"Hello, {name}!")  # Hello, World!
```

## 4. 用 zip 同时遍历多个列表

```python
names = ["Alice", "Bob", "Charlie"]
scores = [85, 92, 78]
for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

> 📝 持续更新中……
