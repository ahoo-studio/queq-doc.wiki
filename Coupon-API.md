# 6. Coupon
## [X] 6.1 Get coupon
    GET /api/v2/coupon/list
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|lat |latitude|Yes|true|
|long |longitude|Yes|true|
|distance|distance|Yes|true|
|indoorKey|mapIndoorFloorKey|Yes||
|mallId|mall Id|Yes||
|partnerType|Partner Type|Yes||
|isHighlight |isHighlight|Yes|true|
|page|page|Yes|0|
|limit|limit|Yes|10|
### Returns:
```javascript
{
    "data": {
        "coupon": [
            {
                "_id": "5bf51b1c9dc6d624f7398182",
                "itemName": {
                    "chi1": "French fries",
                    "chi2": "French fries",
                    "eng": "French fries",
                    "thai": "เฟรนช์ฟรายส์"
                },
                "itemDetail": {
                    "chi1": "french fries",
                    "chi2": "french fries",
                    "eng": "french fries",
                    "thai": "เฟรนช์ฟรายส์"
                },
                "itemStoreDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemAssertImageSlot1": "5c5d4117529e6.png",
                "itemAssertImageSlot2": "",
            
                "nameReport": "French fries",
                "subTab": [
                    "Hunger"
                ],
                "expireDate": "2019-06-26T07:36:30Z"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 10,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## [X] 6.2 Get coupon detail
    GET /api/v2/coupon/detail
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|id |Id Item|No||
|uniqueId|uniqueId|Yes||
### Returns:
```javascript
{
    "data": {
        "coupon":{
               "_id": "5bf51b1c9dc6d624f7398182",
            "coin": 200,
            "couponCodeCount": 0,
            "couponCodeCountMax": 0,
            "created_at": "2018-11-21T08:45:16Z",
            "diamond": 0,
            "expireDate": "2019-04-20T00:00:00Z",
            "isActive": true,
            "isOutOfStock": true,
            "isReachDateTime": false,
            "isStore": false,
            "itemAssertImageSlot1": "5c5d4117529e6.png",
            "itemAssertImageSlot2": "",
            "itemAssertVersion": 1,
            "itemCategoryId": "5bf51a089dc6d625002f4ce2",
            "itemCondition": {
                "chi1": "",
                "chi2": "",
                "eng": "",
                "thai": ""
            },
            "itemDetail": {
                "chi1": "french fries",
                "chi2": "french fries",
                "eng": "french fries",
                "thai": "เฟรนช์ฟรายส์"
            },
            "itemName": {
                "chi1": "French fries",
                "chi2": "French fries",
                "eng": "French fries",
                "thai": "เฟรนช์ฟรายส์"
            },
            "itemOrder": 0,
            "itemStoreDetail": {
                "chi1": "",
                "chi2": "",
                "eng": "",
                "thai": ""
            },
            "itemStoreName": {
                "chi1": "",
                "chi2": "",
                "eng": "",
                "thai": ""
            },
            "mainTab": [
                "Coin"
            ],
            "nameReport": "French fries",
            "partnerTypeId": [
                "5d9c1fa94ffb949fb23319b2"
            ],
            "shop": {},
            "shops": [],
            "subTab": [
                "Hunger"
            ],
            "updated_at": "2019-06-26T07:36:30Z"
         }
         "couponPlayer": {
            "_id": "5daea7a763998b3a70cbc424",
            "couponDatetime1": "2019-10-22T06:54:32.045Z",
            "couponGiftId": "9999",
            "couponPassword": "XOHO",
            "createAt": "2019-10-22T06:54:32.045Z",
            "isActive": true,
            "itemId": "5bf51b1c9dc6d624f7398182",
            "uniqueId": "adcd"
        }
     }
}
```

## [X] 6.3 Get coupon 
    POST api/v2/coupon/getCoupon
### Body parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|id |Id Item|No||
|uniqueId|uniqueId|No||
### Returns:
```javascript
{
    "data": {
        "couponPlayer": {
            "_id": "5daea7a763998b3a70cbc424",
            "couponDatetime1": "2019-10-22T06:54:32.045Z",
            "couponGiftId": "9999",
            "couponPassword": "XOHO",
            "createAt": "2019-10-22T06:54:32.045Z",
            "isActive": true,
            "itemId": "5bebbf8df9cec50850001e54",
            "uniqueId": "adcd"
        }
    },
    "isSuccess": true
}
```



## [X] 6.4 Get coupon 
    POST api/v2/coupon/reedeem
### Body parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|id |Id Item Player|No||
### Returns:
```javascript
{
    "data": {
        "couponPlayer": {
            "_id": "5daea7a763998b3a70cbc424",
            "couponDatetime1": "2019-10-22T06:54:32.045Z",
            "couponDatetime2": "2019-10-22T11:14:42.383Z",
            "couponGiftId": "9999",
            "couponPassword": "XOHO",
            "createAt": "2019-10-22T06:54:32.045Z",
            "isActive": true,
            "itemId": "5bebbf8df9cec50850001e54",
            "uniqueId": "adcd"
        }
    },
    "isSuccess": true
}
```

## [X] 6.5 Get Coupon Player
    GET api/v2/couponPlayer/list
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|uniqueId|uniqueId|Yes||
|page|page|Yes|0|
|limit|limit|Yes|10|
### Returns:
```javascript
{
    "data": {
        "couponPlayer": [
            {
                "_id": "5dae98a263998b0d8c1f794d",
                "couponDatetime1": "2019-10-22T05:50:26.205Z",
                "couponGiftId": "9101112",
                "couponPassword": "BLACKCANYON",
                "createAt": "2019-10-22T05:50:26.205Z",
                "isActive": true,
                "itemId": "5da55a3bf9cec517e4000e3e",
                "uniqueId": "adcd"
            },
            {
                "_id": "5daea35863998b3a70cbc422",
                "couponDatetime1": "2019-10-22T06:36:08.332Z",
                "couponGiftId": "hello",
                "couponPassword": "CafeAmazon",
                "createAt": "2019-10-22T06:36:08.332Z",
                "isActive": true,
                "itemId": "5bebc06ff9cec50850001e56",
                "uniqueId": "adcd"
            }
        ],
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## [X] 6.5 Get Coupon Player
    GET api/v2/couponPlayer/detail
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|id|Coupon Player Id |Yes||
### Returns:
```javascript
{
    "data": {
        "couponPlayer": {
            "_id": "5daea63c63998b3a70cbc423",
            "couponDatetime1": "2019-10-22T06:48:28.886Z",
            "couponGiftId": "9999",
            "couponPassword": "LineVillage",
            "createAt": "2019-10-22T06:48:28.886Z",
            "isActive": true,
            "itemId": "5bd94f59f9cec50730004696",
            "uniqueId": "adcd"
        }
    },
    "isSuccess": true
}
```


## [X] 6.6 Get Coupon Player
    GET api/v2/couponPlayer/delete
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|

### Returns:
```javascript
{
    "data": null,
    "isSuccess": true
}
```