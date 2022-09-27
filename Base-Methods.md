Each Base has a list of methods that abstract the methods on Client to make usage easier.

## `Base().delete()`
Delete an instance of a Base.
```py
user = await User.get("some key")
await user.delete()
```

## `Base().insert()`
Insert an instance of a Base.
```py
user = await User(name="Bob").insert()
```

## `Base().update()`
Update an instance of a Base.
```py
user = await User.get("some key")
new_user = await user.update(
    User.name.set("John")
)
```

## `Base.get()`
Gets a Base instance from a key.
```py
user = await User.get("some key")
```

## `Base.where()`
Creates a paginator over the Base, given some query parameters.
```py
page = await User.where(User.name == "John", limit=1)
print(page.items)  # prints the one user that was fetched
next_page = await page.next()  # returns None, since that was the last page
```
```py
async for page in User.where(User.score > 50):
    for user in page.items:
        print(user)
```

## `Base.insert_many()`
Inserts up to 25 Bases at once.
```py
await User.insert_many([
    User(name="John"),
    User(name="Bob"),
])
```

## `Base.delete_item()`
Deletes an item by its key.
```py
await User.delete_item("some key")
```

## `Base.insert_item()`
Inserts an item in to the Base.
```py
await User.insert_item(User(name="Bob"))
```

## `Base.update_item()`
Updates an item by its key.
```py
await User.update_item("some key", User.name.set("John"))
```