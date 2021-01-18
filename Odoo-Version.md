## Description
Get Odoo Version Data. This request is ideal for testing the connection to the server.

## Endpoint

```POST /odoo-api/common/version```

## Parameters

None

## Examples

### Python
```python
import requests
import json

url = 'http://localhost:8069/odoo-api/common/version'
data = {'params': {}}
headers = {'Content-type': 'application/json'}

r = requests.post(url, data=json.dumps(data), headers=headers)

print(r.text)
```

### Angular
```typescript
this.http.post<any>('http://localhost:8069/odoo-api/common/version',
{params: {}}).subscribe(data => {
    console.log(data.result);
});
```