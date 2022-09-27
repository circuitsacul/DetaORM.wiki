Before you can use your Bases, you have to create a client:
```py
from detaorm import Client, ...

...


client = Client("<project key>", bases=[MyBase1, MyBase2])
await client.open()
```

If you don't list the bases when creating the client, DetaORM won't work right.