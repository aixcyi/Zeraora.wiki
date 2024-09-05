Zeraora 包含以下几个子模块：

- `binary` 包含二进制相关工具。
- `datetime` 包含日期时间相关工具。
- `django` 包含对 [Django](https://docs.djangoproject.com/) 的扩展和增强。
- `drf` 包含对 [Django REST framework](https://www.django-rest-framework.org/) 的扩展和增强。
- `enum` 包含枚举相关的工具和类型。
- `math` 包含数学相关的工具。
- `requests` 包含对 [requests](https://requests.readthedocs.io/) 的扩展和增强。
- `string` 包含字符串相关工具。

## zeraora.binary

### randbytes

```python
def randbytes(n: int) -> bytes:
```

生成 n 个随机字节。

此函数用于在 Python 3.9 以前提供标准库中 random.randbytes(n) 的等效能力。
