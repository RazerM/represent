<p>
  <a href="https://pypi.org/project/represent/"><img src="https://img.shields.io/pypi/v/represent.svg" alt="PyPI" /></a>
  <a href="https://represent.readthedocs.io/en/stable/"><img src="https://img.shields.io/badge/docs-read%20now-blue.svg" alt="Documentation" /></a>
  <a href="https://codecov.io/gh/RazerM/represent"><img src="https://codecov.io/gh/RazerM/represent/graph/badge.svg" alt="Test coverage" /></a>
  <a href="https://raw.githubusercontent.com/RazerM/represent/main/LICENSE"><img src="https://img.shields.io/pypi/l/represent.svg" alt="MIT License" /></a>
</p>

## Represent

### Installation

```bash
$ pip install represent
```

### Automatic Generation

```python
from represent import autorepr


@autorepr
class Rectangle:
    def __init__(self, name, color, width, height):
        self.name = name
        self.color = color
        self.width = width
        self.height = height


rect = Rectangle("Timothy", "red", 15, 4.5)
print(rect)
```

```
Rectangle(name='Timothy', color='red', width=15, height=4.5)
```

### Declarative Generation

```python
from represent import ReprHelperMixin


class ContrivedExample(ReprHelperMixin, object):
    def __init__(self, description, radians, shape, color, miles):
        self.description = description
        self.degrees = radians * 180 / 3.141592654
        self.shape = shape
        self._color = color
        self.km = 1.60934 * miles

    def _repr_helper_(self, r):
        r.positional_from_attr("description")
        r.positional_with_value(self.degrees * 3.141592654 / 180)
        r.keyword_from_attr("shape")
        r.keyword_from_attr("color", "_color")
        r.keyword_with_value("miles", self.km / 1.60934)


ce = ContrivedExample("does something", 0.345, "square", "red", 22)

print(ce)
from IPython.lib.pretty import pprint

pprint(ce)
```

```
ContrivedExample('does something', 0.345, shape='square', color='red', miles=22.0)
ContrivedExample('does something',
                 0.345,
                 shape='square',
                 color='red',
                 miles=22.0)
```
