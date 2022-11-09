## Description
Get Report on PDF base64.

## Endpoint

```POST /odoo-api/object/report```

## Parameters

Attribute | Type | Required | Description
--- | --- | --- | ---
`model` | string | yes | Odoo model
`id` | number | yes | Odoo ID of record
`report_name` | string | yes | Odoo ID of template for report
`db` | string | yes | Odoo server DB name
`login` | string | yes | Odoo User
`password` | string | yes | Odoo User Password