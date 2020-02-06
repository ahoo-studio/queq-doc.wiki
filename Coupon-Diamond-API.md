# 7. Coupon Diamond
## [X] 7.1 Check Coupon Diamond
    POST /api/v1/couponDiamond/check
### Description:
    ใช้เช็คข้อมูลว่า player มี Item นั้นหรือยัง
### Form data:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|playerId|playerId|No||
|itemId|itemId|No||
### Returns:
```javascript
{
    "data": {
        "isExists": false
    },
    "isSuccess": true
}
```
## [X] 7.2 Check Coupon Diamond
    POST /api/v1/couponDiamond/add
### Form data:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|playerId|playerId|No||
|itemId|itemId|No||
### Returns:
```javascript
{
    "data": {
        "diamondInclude": 1
    },
    "isSuccess": true
}
```
