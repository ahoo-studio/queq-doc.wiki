# 8. MailBox
## [X] 8.1 Get Delete MailBox
    GET /api/v2/mailBox/deleteList
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
| linkListName |linkListName|Yes|---|
| field|field in Table setting |Yes|---|

### Returns:
```javascript
{
    "data": {
        "message": "success delete MailBox"
    },
    "isSuccess": true
}
```