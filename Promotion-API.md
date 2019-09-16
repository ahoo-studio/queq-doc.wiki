# 2.Promotion API

## [x] 2.1 Get data Promotion list
   GET /api/v2/Promotion/
###### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
| page |Current index of page|Yes | 0 | Yes
| limit |Maximum of page|Yes | 10 | Yes

###### Returns:
```json
{
    "data": {
         "isSuccess": true,
         "promotion": [
               {
                "_id": "5c4ed9fa4ffb940f167a1416",
                "created_at": "2019-01-28T10:31:22Z",
                "filenameImage1": "5c5a60b8ab78f.png",
                "filenameImage2": "5c666a1558342.jpg",
                "isNearBy": true,
                "isReachDateTime": false,
                "location": {
                    "coordinates": [
                        0,
                        0
                    ],
                    "type": "Point"
                },
                "mainTypes": [
                    "Shopping"
                ],
                "mallFloor": {
                    "_id": "5bbdde075ae58727a4006313",
                    "created_at": "2018-10-08T11:01:46Z",
                    "mallFloorDetail": {
                        "chi1": "Gaysorn Village, Floor G",
                        "chi2": "Gaysorn Village, Floor G",
                        "eng": "Gaysorn Village, Floor G",
                        "thai": "ศูนย์การค้าเกษร ชั้น G"
                    },
                    "mallFloorName": {
                        "chi1": "Gaysorn Village, Floor G",
                        "chi2": "Gaysorn Village, Floor G",
                        "eng": "Gaysorn Village, Floor G",
                        "thai": "ศูนย์การค้าเกษร ชั้น G"
                    },
                    "mallId": "5bcf5fb7fe135920500046f2",
                    "mapIndoorFloorData": "2",
                    "mapIndoorFloorKey": "Gaysorn Village, Floor G",
                    "updated_at": "2019-06-25T06:53:43Z"
                },
                "newsActive": true,
                "newsDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Sale up to 40%",
                    "thai": "Sale สูงสุด 40%"
                },
                "newsName": {
                    "chi1": "Sale!!",
                    "chi2": "Sale!!",
                    "eng": "Sale!!",
                    "thai": "Sale!!"
                },
                "newsType": {
                    "_id": "5b8dd237aaea3c3fa4560211",
                    "created_at": "2018-09-04T00:30:47.736Z",
                    "newsTypeDetail": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "newsTypeName": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "order": 1,
                    "updated_at": "2019-01-21T07:25:54Z"
                },
                "order": 1,
                "shop": {
                    "_id": "5bece6449dc6d6a8ac636273",
                    "address": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Floor. G,  999 Phloen Chit Rd, Khwaeng Lumphini, Khet Pathum Wan, Krung Thep Maha Nakhon 10330",
                        "thai": "ชั้น G, 999 ถนนเพลินจิต แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330"
                    },
                    "created_at": "2018-11-15T03:21:40Z",
                    "filenameLogo1": "5c62953713e8b.jpg",
                    "isActive": true,
                    "isPromotionAvailable": true,
                    "isSponser": false,
                    "location": {
                        "coordinates": [
                            100.54061250272,
                            13.745278364543
                        ],
                        "type": "Point"
                    },
                    "mainTypes": [
                        "Shopping"
                    ],
                    "mallFloorId": "5bbdde075ae58727a4006313",
                    "mapReach": 5,
                    "monsterRating": 0,
                    "order": 0,
                    "shopAssertId": "5bea3c459dc6d68fae4af002",
                    "shopCategoryId": [
                        "5bdbc30e9dc6d63c0d1cdb92"
                    ],
                    "shopDetail": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "Bags and Accessories Shop",
                        "thai": "ร้านกระเป๋าและเครื่องประดับ"
                    },
                    "shopName": {
                        "chi1": "Furla",
                        "chi2": "Furla",
                        "eng": "Furla",
                        "thai": "Furla"
                    },
                    "shopTel": "02 656 1113",
                    "shopUrl": "Website Furla,https://www.facebook.com/FurlaThailand/",
                    "updated_at": "2019-06-11T09:31:41Z",
                    "workingTime": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Open Everyday 10.00 AM - 8.00 PM",
                        "thai": "ทุกวันจันทร์ - อาทิตย์ เวลา 10.00 - 20.00 น."
                    }
                },
                "shopId": "5bece6449dc6d6a8ac636273",
                "updated_at": "2019-07-02T03:50:16Z",
                "wildItemId": "5bf52c5c9dc6d625cb4204d2"
            }
          ]
}
}
```


## [x] 2.2 Get data Promotion detail
   GET /api/v2/Promotion/{id:string}
###### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
###### Returns:
```json
{
    "isSuccess": true,
    "data": {
                "_id": "5c4ed9fa4ffb940f167a1416",
                "created_at": "2019-01-28T10:31:22Z",
                "filenameImage1": "5c5a60b8ab78f.png",
                "filenameImage2": "5c666a1558342.jpg",
                "isNearBy": true,
                "isReachDateTime": false,
                "location": {
                    "coordinates": [
                        0,
                        0
                    ],
                    "type": "Point"
                },
                "mainTypes": [
                    "Shopping"
                ],
                "mallFloor": {
                    "_id": "5bbdde075ae58727a4006313",
                    "created_at": "2018-10-08T11:01:46Z",
                    "mallFloorDetail": {
                        "chi1": "Gaysorn Village, Floor G",
                        "chi2": "Gaysorn Village, Floor G",
                        "eng": "Gaysorn Village, Floor G",
                        "thai": "ศูนย์การค้าเกษร ชั้น G"
                    },
                    "mallFloorName": {
                        "chi1": "Gaysorn Village, Floor G",
                        "chi2": "Gaysorn Village, Floor G",
                        "eng": "Gaysorn Village, Floor G",
                        "thai": "ศูนย์การค้าเกษร ชั้น G"
                    },
                    "mallId": "5bcf5fb7fe135920500046f2",
                    "mapIndoorFloorData": "2",
                    "mapIndoorFloorKey": "Gaysorn Village, Floor G",
                    "updated_at": "2019-06-25T06:53:43Z"
                },
                "newsActive": true,
                "newsDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Sale up to 40%",
                    "thai": "Sale สูงสุด 40%"
                },
                "newsName": {
                    "chi1": "Sale!!",
                    "chi2": "Sale!!",
                    "eng": "Sale!!",
                    "thai": "Sale!!"
                },
                "newsType": {
                    "_id": "5b8dd237aaea3c3fa4560211",
                    "created_at": "2018-09-04T00:30:47.736Z",
                    "newsTypeDetail": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "newsTypeName": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "order": 1,
                    "updated_at": "2019-01-21T07:25:54Z"
                },
                "order": 1,
                "shop": {
                    "_id": "5bece6449dc6d6a8ac636273",
                    "address": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Floor. G,  999 Phloen Chit Rd, Khwaeng Lumphini, Khet Pathum Wan, Krung Thep Maha Nakhon 10330",
                        "thai": "ชั้น G, 999 ถนนเพลินจิต แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330"
                    },
                    "created_at": "2018-11-15T03:21:40Z",
                    "filenameLogo1": "5c62953713e8b.jpg",
                    "isActive": true,
                    "isPromotionAvailable": true,
                    "isSponser": false,
                    "location": {
                        "coordinates": [
                            100.54061250272,
                            13.745278364543
                        ],
                        "type": "Point"
                    },
                    "mainTypes": [
                        "Shopping"
                    ],
                    "mallFloorId": "5bbdde075ae58727a4006313",
                    "mapReach": 5,
                    "monsterRating": 0,
                    "order": 0,
                    "shopAssertId": "5bea3c459dc6d68fae4af002",
                    "shopCategoryId": [
                        "5bdbc30e9dc6d63c0d1cdb92"
                    ],
                    "shopDetail": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "Bags and Accessories Shop",
                        "thai": "ร้านกระเป๋าและเครื่องประดับ"
                    },
                    "shopName": {
                        "chi1": "Furla",
                        "chi2": "Furla",
                        "eng": "Furla",
                        "thai": "Furla"
                    },
                    "shopTel": "02 656 1113",
                    "shopUrl": "Website Furla,https://www.facebook.com/FurlaThailand/",
                    "updated_at": "2019-06-11T09:31:41Z",
                    "workingTime": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Open Everyday 10.00 AM - 8.00 PM",
                        "thai": "ทุกวันจันทร์ - อาทิตย์ เวลา 10.00 - 20.00 น."
                    }
                },
                "shopId": "5bece6449dc6d6a8ac636273",
                "updated_at": "2019-07-02T03:50:16Z",
                "wildItemId": "5bf52c5c9dc6d625cb4204d2"
     }
}
```

## 2.3 Promotion by location
GET /api/v2/promotion/byLocation
### Url parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Malls list|Yes | 0 | Yes
| limit |Maximum page of Malls list|Yes | 10 | Yes
|lat|lattiude|No|No||
|long|longitude|No|No||
|min|minDistance|yes|No||
|max|maxDistance|yes|No||
### Returns:
```json
{
   "isSuccess": true,
    "data": {
        "promotion": [
           {
                "_id": "5c4ed9fa4ffb940f167a1416",
                "created_at": "2019-01-28T10:31:22Z",
                "filenameImage1": "5c5a60b8ab78f.png",
                "filenameImage2": "5c666a1558342.jpg",
                "isNearBy": true,
                "isReachDateTime": false,
                "location": {
                    "coordinates": [
                        0,
                        0
                    ],
                    "type": "Point"
                },
                "mainTypes": [
                    "Shopping"
                ],
                "mallFloor": {
                    "_id": "5bbdde075ae58727a4006313",
                    "created_at": "2018-10-08T11:01:46Z",
                    "mallFloorDetail": {
                        "chi1": "Gaysorn Village, Floor G",
                        "chi2": "Gaysorn Village, Floor G",
                        "eng": "Gaysorn Village, Floor G",
                        "thai": "ศูนย์การค้าเกษร ชั้น G"
                    },
                    "mallFloorName": {
                        "chi1": "Gaysorn Village, Floor G",
                        "chi2": "Gaysorn Village, Floor G",
                        "eng": "Gaysorn Village, Floor G",
                        "thai": "ศูนย์การค้าเกษร ชั้น G"
                    },
                    "mallId": "5bcf5fb7fe135920500046f2",
                    "mapIndoorFloorData": "2",
                    "mapIndoorFloorKey": "Gaysorn Village, Floor G",
                    "updated_at": "2019-06-25T06:53:43Z"
                },
                "newsActive": true,
                "newsDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Sale up to 40%",
                    "thai": "Sale สูงสุด 40%"
                },
                "newsName": {
                    "chi1": "Sale!!",
                    "chi2": "Sale!!",
                    "eng": "Sale!!",
                    "thai": "Sale!!"
                },
                "newsType": {
                    "_id": "5b8dd237aaea3c3fa4560211",
                    "created_at": "2018-09-04T00:30:47.736Z",
                    "newsTypeDetail": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "newsTypeName": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "order": 1,
                    "updated_at": "2019-01-21T07:25:54Z"
                },
                "order": 1,
                "shop": {
                    "_id": "5bece6449dc6d6a8ac636273",
                    "address": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Floor. G,  999 Phloen Chit Rd, Khwaeng Lumphini, Khet Pathum Wan, Krung Thep Maha Nakhon 10330",
                        "thai": "ชั้น G, 999 ถนนเพลินจิต แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330"
                    },
                    "created_at": "2018-11-15T03:21:40Z",
                    "filenameLogo1": "5c62953713e8b.jpg",
                    "isActive": true,
                    "isPromotionAvailable": true,
                    "isSponser": false,
                    "location": {
                        "coordinates": [
                            100.54061250272,
                            13.745278364543
                        ],
                        "type": "Point"
                    },
                    "mainTypes": [
                        "Shopping"
                    ],
                    "mallFloorId": "5bbdde075ae58727a4006313",
                    "mapReach": 5,
                    "monsterRating": 0,
                    "order": 0,
                    "shopAssertId": "5bea3c459dc6d68fae4af002",
                    "shopCategoryId": [
                        "5bdbc30e9dc6d63c0d1cdb92"
                    ],
                    "shopDetail": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "Bags and Accessories Shop",
                        "thai": "ร้านกระเป๋าและเครื่องประดับ"
                    },
                    "shopName": {
                        "chi1": "Furla",
                        "chi2": "Furla",
                        "eng": "Furla",
                        "thai": "Furla"
                    },
                    "shopTel": "02 656 1113",
                    "shopUrl": "Website Furla,https://www.facebook.com/FurlaThailand/",
                    "updated_at": "2019-06-11T09:31:41Z",
                    "workingTime": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Open Everyday 10.00 AM - 8.00 PM",
                        "thai": "ทุกวันจันทร์ - อาทิตย์ เวลา 10.00 - 20.00 น."
                    }
                },
                "shopId": "5bece6449dc6d6a8ac636273",
                "updated_at": "2019-07-02T03:50:16Z",
                "wildItemId": "5bf52c5c9dc6d625cb4204d2"
            }
        ],
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    }
 }
```