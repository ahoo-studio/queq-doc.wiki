# 5. Items
## [X] 5.1 Get default item
    GET /api/v1/itemDefault/list
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|page|page|Yes|0|
|limit|limit|Yes|10|
### Returns:
```javascript
{
    "data": {
        "items": [
            {
                "_id": "5bf51b1c9dc6d624f7398182",
                "coin": 200,
                "created_at": "2018-11-21T08:45:16Z",
                "diamond": 0,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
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
                "subTab": [
                    "Hunger"
                ],
                "updated_at": "2019-06-26T07:36:30Z"
            },
            ...
            ,
            {
                "itemName": {
                    "chi1": "5325 Diamond",
                    "chi2": "5325 Diamond",
                    "eng": "5325 Diamond",
                    "thai": "5325 เพชร"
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
                    "Topup"
                ],
                "nameReport": "5325 Diamond",
                "shopId": [],
                "subTab": [
                    "Diamond"
                ],
                "updated_at": "2019-07-05T11:35:52Z"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 10,
        "pages": 6,
        "paging": {
            "next": "/api/v2/item/list?page=1&limit=10",
            "previous": ""
        }
    },
    "isSuccess": true
}
```


## [X] 5.2 Get default item Detail
    GET /api/v1/itemDefault/{itemId:string}
### Returns:
```javascript
{
    "data": {
        "_id": "5bf51b1c9dc6d624f7398182",
        "coin": 200,
        "created_at": "2018-11-21T08:45:16Z",
        "diamond": 0,
        "expireDate": "2019-04-20T00:00:00Z",
        "isActive": true,
        "isStore": false,
        "itemAssertImageSlot1": "5c5d4117529e6.png",
        "itemAssertImageSlot2": "",
        "itemAssertVersion": 1,
        "itemCategory": {
            "_id": "5bf51a089dc6d625002f4ce2",
            "created_at": "2018-11-21T08:40:40Z",
            "itemCategoryName": "Food",
            "itemCategoryOrder": 0,
            "updated_at": "2018-12-26T07:34:51Z"
        },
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
        "subTab": [
            "Hunger"
        ],
        "updated_at": "2019-06-26T07:36:30Z"
    },
    "isSuccess": true
}
```