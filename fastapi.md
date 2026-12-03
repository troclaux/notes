
# FastAPI

> modern, fast, web framework for building APIs with Python 3.7+ based on standard Python type hints

- type hints: use Python type hints to define request and response data models, enabling automatic validation and serialization

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    is_offer: bool = None
```
