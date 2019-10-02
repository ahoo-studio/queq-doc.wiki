# 4. Items
## [X] 4.1 Get default item
    GET /api/v2/itemDefault/list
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
            {
                "_id": "5bf51b569dc6d624fe2151d2",
                "coin": 300,
                "created_at": "2018-11-21T08:46:14Z",
                "diamond": 0,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c5d414d0b76c.png",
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
                    "chi1": "french fries&Burger",
                    "chi2": "french fries&Burger",
                    "eng": "french fries&Burger",
                    "thai": "เฟรนช์ฟรายส์ และ เบอร์เกอร์"
                },
                "itemName": {
                    "chi1": "M Set Burger",
                    "chi2": "M Set Burger",
                    "eng": "M Set Burger",
                    "thai": "ชุดเบอร์เกอร์เซต M"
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
                "nameReport": "M Set Burger",
                "subTab": [
                    "Hunger"
                ],
                "updated_at": "2019-06-26T07:43:03Z"
            },
            {
                "_id": "5bf51b849dc6d6255345d352",
                "coin": 500,
                "created_at": "2018-11-21T08:47:00Z",
                "diamond": 0,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c5d41646331f.png",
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
                    "chi1": "Big set Burger",
                    "chi2": "Big set Burger",
                    "eng": "Big set Burger",
                    "thai": "ชุดเบอร์เกอร์เซตใหญ่"
                },
                "itemName": {
                    "chi1": "L Set Burger",
                    "chi2": "L Set Burger",
                    "eng": "L Set Burger",
                    "thai": "ชุดเบอร์เกอร์เซต L"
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
                "nameReport": "L Set Burger",
                "subTab": [
                    "Hunger"
                ],
                "updated_at": "2019-06-26T07:42:45Z"
            },
            {
                "_id": "5bf51bc49dc6d625543aefe3",
                "coin": 500,
                "created_at": "2018-11-21T08:48:04Z",
                "diamond": 0,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c5d41d20c2b9.png",
                "itemAssertImageSlot2": "",
                "itemAssertVersion": 1,
                "itemCategoryId": "5bf519ef9dc6d6255b3b1fa2",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "Blue happy-boosting",
                    "chi2": "Blue happy-boosting",
                    "eng": "Blue happy-boosting",
                    "thai": "ขวดแก้วสีฟ้าเพิ่มความสุข"
                },
                "itemName": {
                    "chi1": "Blue boost",
                    "chi2": "Blue boost",
                    "eng": "Blue boost",
                    "thai": "ขวดแก้วสีฟ้า"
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
                "nameReport": "Blue boost",
                "subTab": [
                    "Happiness"
                ],
                "updated_at": "2019-06-26T07:33:58Z"
            },
            {
                "_id": "5bf51bf99dc6d6255345d353",
                "coin": 0,
                "created_at": "2018-11-21T08:48:57Z",
                "diamond": 200,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c5d41e0baedc.png",
                "itemAssertImageSlot2": "",
                "itemAssertVersion": 1,
                "itemCategoryId": "5bf519ef9dc6d6255b3b1fa2",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "Green happy-boosting",
                    "chi2": "Green happy-boosting",
                    "eng": "Green happy-boosting",
                    "thai": "ขวดแก้วสีเขียวเพิ่มความสุข"
                },
                "itemName": {
                    "chi1": "Green boost",
                    "chi2": "Green boost",
                    "eng": "Green boost",
                    "thai": "ขวดแก้วสีเขียว"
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
                    "Diamond"
                ],
                "nameReport": "Green boost",
                "subTab": [
                    "Happiness"
                ],
                "updated_at": "2019-06-26T07:41:44Z"
            },
            {
                "_id": "5bf51c339dc6d625543aefe4",
                "coin": 0,
                "created_at": "2018-11-21T08:49:55Z",
                "diamond": 500,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c5d41f43a50f.png",
                "itemAssertImageSlot2": "",
                "itemAssertVersion": 1,
                "itemCategoryId": "5bf519ef9dc6d6255b3b1fa2",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "Red happy-boosting",
                    "chi2": "Red happy-boosting",
                    "eng": "Red happy-boosting",
                    "thai": "ขวดแก้วสีแดงเพิ่มความสุข"
                },
                "itemName": {
                    "chi1": "Red boost",
                    "chi2": "Red boost",
                    "eng": "Red boost",
                    "thai": "ขวดแก้วสีแดง"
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
                    "Diamond"
                ],
                "nameReport": "Red boost",
                "subTab": [
                    "Happiness"
                ],
                "updated_at": "2019-06-26T07:45:14Z"
            },
            {
                "_id": "5bf51c8c9dc6d6254f394c32",
                "coin": 2000,
                "created_at": "2018-11-21T08:51:24Z",
                "diamond": 0,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c5d45ffa5ba3.png",
                "itemAssertImageSlot2": "",
                "itemAssertVersion": 1,
                "itemCategoryId": "5bf519e09dc6d625543aefe2",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "Magic pill",
                    "chi2": "Magic pill",
                    "eng": "Magic pill",
                    "thai": "ยาวิเศษ"
                },
                "itemName": {
                    "chi1": "Magic pill",
                    "chi2": "Magic pill",
                    "eng": "Magic pill",
                    "thai": "ยาวิเศษ"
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
                "nameReport": "Magic pill",
                "subTab": [
                    "Health"
                ],
                "updated_at": "2019-06-26T07:43:23Z"
            },
            {
                "_id": "5bf51d119dc6d625543aefe5",
                "coin": 0,
                "created_at": "2018-11-21T08:53:37Z",
                "diamond": 1500,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c5d436f82cce.png",
                "itemAssertImageSlot2": "",
                "itemAssertVersion": 1,
                "itemCategoryId": "5bf519e09dc6d625543aefe2",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "Magic syringe",
                    "chi2": "Magic syringe",
                    "eng": "Magic syringe",
                    "thai": "กระบอกฉีดยาวิเศษ"
                },
                "itemName": {
                    "chi1": "Magic syringe",
                    "chi2": "Magic syringe",
                    "eng": "Magic syringe",
                    "thai": "กระบอกฉีดยาวิเศษ"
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
                    "Diamond"
                ],
                "nameReport": "Magic syringe",
                "subTab": [
                    "Health"
                ],
                "updated_at": "2019-06-26T07:43:54Z"
            },
            {
                "_id": "5bf51e069dc6d62555447b22",
                "coin": 0,
                "created_at": "2018-11-21T08:57:42Z",
                "diamond": 0,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c6ba1d1b7009.png",
                "itemAssertImageSlot2": "",
                "itemAssertVersion": 1,
                "itemCategoryId": "5c232f8e9dc6d63a45772f22",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "1150 Coin",
                    "chi2": "1150 Coin",
                    "eng": "1150 Coin",
                    "thai": "คุณได้รับ 1150 เหรียญ"
                },
                "itemDetailEffect": "{   \r\n\"INAPP_ID_IOS\": \"inmallgame.coin1150.ios\",   \r\n\"INAPP_ID_ANDROID\": \"inmallgame.coin1150\",   \r\n\"INAPP_COSTLABEL\": \"\",   \r\n\"ADD_COIN\": 1150 \r\n}",
                "itemName": {
                    "chi1": "1150 Coin",
                    "chi2": "1150 Coin",
                    "eng": "1150 Coin",
                    "thai": "1150 เหรียญ"
                },
                "itemOrder": 1,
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
                "nameReport": "1150 Coin",
                "shopId": [],
                "subTab": [
                    "Coin"
                ],
                "updated_at": "2019-07-05T18:15:56Z"
            },
            {
                "_id": "5bf51e459dc6d62551741ac2",
                "coin": 0,
                "created_at": "2018-11-21T08:58:45Z",
                "diamond": 0,
                "expireDate": "2019-04-20T00:00:00Z",
                "isActive": true,
                "isStore": false,
                "itemAssertImageSlot1": "5c6ba5bb24cab.png",
                "itemAssertImageSlot2": "",
                "itemAssertVersion": 1,
                "itemCategoryId": "5c232f8e9dc6d63a45772f22",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "5325 Diamond",
                    "chi2": "5325 Diamond",
                    "eng": "5325 Diamond",
                    "thai": "คุณได้รับ 5325 เพชร"
                },
                "itemDetailEffect": "{   \r\n\"ADD_DIAMOND\": 5325,   \r\n\"INAPP_ID_IOS\": \"inmallgame.diamond5325.ios\",  \r\n\"INAPP_ID_ANDROID\": \"inmallgame.diamond5325\",  \r\n\"INAPP_COSTLABEL\": \"\" \r\n}",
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