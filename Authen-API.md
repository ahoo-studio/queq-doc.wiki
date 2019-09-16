# 0. Authentication API.

## [x] 0.1 Register or login Ip
    POST T /api/v2/auth/registerOrLogin/ip
### Form data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| email |- |No|
```
### Returns:
```json
{
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5hdHRhcG9uLnJAbGl2ZS5jb20iLCJpZCI6IjViMmNhODgxYmRmZGQ4NGYxZmE1ZmU0MCIsImV4cCI6MTUyOTc0MDA1NSwiaWF0IjoxNTI5NjUzNjU1LCJpc3MiOiJhaG9vLXN0dWRpby5jby50aCJ9.NXuT7_IH8ScQI9riJpkO0fHZ_3OjUFyS80Ua_vHS0q4",
    "isSuccess": true
}
```
