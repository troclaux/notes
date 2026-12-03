[python](./python.md)

# FastAPI

> modern, fast web framework for building APIs with Python based on standard Python type hints

- built on top of
  - Starlette: handles the web parts (routing, requests, responses)
  - Pydantic: handles data validation and serialization
- type hints: define request and response data models, enabling automatic validation and serialization
- automatic interactive docs generated from the code (OpenAPI)
  - `/docs`: Swagger UI
  - `/redoc`: ReDoc
- supports both `def` and `async def` endpoints

## setup

```bash
pip install "fastapi[standard]"

# development server with auto reload
fastapi dev main.py

# production server
fastapi run main.py
```

## minimal app

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "hello world"}
```

- the decorator defines the HTTP method and path: `@app.get`, `@app.post`, `@app.put`, `@app.patch`, `@app.delete`
- returned dicts, lists and Pydantic models are converted to JSON automatically

## path and query parameters

```python
@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}
```

- path parameter: variable declared in the path (`{item_id}`)
- query parameter: function parameter that is not in the path (`/items/5?q=abc`)
  - parameter with a default value is optional, without a default it's required
- values are converted to the declared type
  - `/items/abc` returns a `422` error because `abc` isn't an `int`

## request body

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    is_offer: bool | None = None

@app.post("/items")
def create_item(item: Item):
    return item
```

- parameter typed as a Pydantic model is read from the JSON request body
- invalid body returns a `422` error with details about which fields failed

## response model and status codes

```python
from fastapi import HTTPException

class ItemOut(BaseModel):
    name: str
    price: float

items = {1: {"name": "pen", "price": 1.5, "secret": "hidden"}}

@app.get("/items/{item_id}", response_model=ItemOut)
def get_item(item_id: int):
    if item_id not in items:
        raise HTTPException(status_code=404, detail="item not found")
    return items[item_id]

@app.post("/items", status_code=201)
def create_item(item: Item):
    return item
```

- `response_model`: validates and filters the output (e.g. `secret` isn't returned)
- `status_code`: default status code of the response
- `HTTPException`: interrupts the request and returns an error response

## dependency injection

> declare things an endpoint needs (db session, current user, settings) and FastAPI provides them

```python
from typing import Annotated
from fastapi import Depends

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/users")
def list_users(db: Annotated[Session, Depends(get_db)]):
    return db.query(User).all()
```

- `Depends`: tells FastAPI to call the function and pass its result to the endpoint
- dependencies with `yield` run cleanup code after the response is sent
- `Annotated` is the recommended way to declare dependencies and parameter metadata (see [metadata annotations](./python.md#metadata-annotations))

## routers

> split the app into multiple files

```python
# routers/items.py
from fastapi import APIRouter

router = APIRouter(prefix="/items", tags=["items"])

@router.get("/")
def list_items():
    return []
```

```python
# main.py
from routers import items

app.include_router(items.router)
```
