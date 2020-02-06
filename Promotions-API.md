# 2.Promotion API

## [x] 2.1 Get data Promotion list
   GET /api/v2/promotion/list
### Description:
    ดึงข้อมูลรายการโปรโมชั่น
###### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
| page |Current index of page|Yes | 0 | Yes
| limit |Maximum of page|Yes | 10 | Yes

###### Returns:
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
          ]
}
}
```
### Data Dictionary Promotion:
| Field| Type | Description | Default| 
| --- | --- | -------------|-------|
| _id | ObjectId |id ของรายการห้างนั้น|Auto|
| created_at | Datetime |วันที่บันทึกข้อมูล|Auto|
| filenameImage1| String |รูปภาพของโปรโมชั่นรูปที่ 1 จากการอัพโหลด ||
| filenameImage2| String |รูปภาพของโปรโมชั่นรูปที่ 2 จากการอัพโหลด ||
| isNearBy| Boolean |ค่า isNearBy ||
| location| Location |ข้อมูลพิกัดที่ตั้งของโปรโมชั่น|false|
| mainType| Array String |ค่า mainType|[]|
| mallFloor| Object |ชั้นที่ห้างนั้นจัดโปรโมชั่น||
| newsActive| Boolean |สถานะการแสดงข้อมูล|false|
| newsDetail| Object |รายละเอียดของโปรโมชั่น แบ่งเป็น 4 ภาษา|"newsDetail": {"eng":"","thai":"","chi1":"","chi2":""}|
| newsName| Object |ชื่อของโปรโมชั่น แบ่งเป็น 4 ภาษา|"newsName": {"eng":"","thai":"","chi1":"","chi2":""}|
| newsType| Object |ชนิดของข่าว||
| order| Int |ลำดับของข่าว|0|
| shop| Object |ข้อมูลของร้านที่จัดโปรโมชั่น||
| shopId| ObjectId |ไอดีของร้านที่จัดโปรโมชั่น||
| updated_at | Datetime |วันที่แก้ไขข้อมูล|Auto Update|
| wildItemId| ObjectId |ไอดีของ wildItem||


### Data Dictionary Mall Floor:
| Field| Type | Description | Default| 
| --- | --- | -------------|-------|
| _id | ObjectId |id ของรายการชั้นในห้างนั้น|Auto|
| created_at | Datetime |วันที่บันทึกข้อมูล|Auto|
| mallFloorDetail| รายละเอียด แบ่งเป็น 4 ภาษา |"mallFloorDetail": {"eng":"","thai":"","chi1":"","chi2":""}||
| mallFloorName| ชื่อชั้นของห้าง แบ่งเป็น 4 ภาษา |"mallFloorName": {"eng":"","thai":"","chi1":"","chi2":""}||
| mallId| ไอดีของห้างที่ชั้นนั้นอยู่ ||
| mapIndoorFloorData| ค่า mapIndoorFloorData ||
| mapIndoorFloorKey| ค่า mapIndoorFloorKey ||
| updated_at | Datetime |วันที่แก้ไขข้อมูล|Auto Update|

### Data Dictionary Shop:
| Field| Type | Description | Default| 
| --- | --- | -------------|-------|
| _id | ObjectId |id ของรายการห้างนั้น|Auto|
| address | Object String |ที่อยู่ของร้าน||
| created_at | Datetime |วันที่บันทึกข้อมูล|Auto|
| filenamelogo1| String |รูปภาพของร้านรูปที่ 1 จากการอัพโหลด ||
| filenamelogo2| String |รูปภาพของร้านรูปที่ 2 จากการอัพโหลด ||
| isActive| Boolean |สถานะการใช้งาน||
| isPromotionAvailable |Boolean |ร้านไหนไม่มีข่าวมีสถานะเป็นเท็จ||
| isSponser|Boolean |ค่า isSponser||
| location| Location |ข้อมูลพิกัดที่ตั้งของร้าน|false|
| mainTypes| Array String |ค่า mainTypes||
| mallFloorId| ค่า id ของชั้น |ค่า mallFloorId||
| mapReach |Int| ค่า mapReach ||
| monsterRating|Int| ค่า monsterRating ||
| order|Int|ลำดับ ||
| shopAssertId|ObjectId| ค่าของ shopAssertId ||
| shopCategoryId| ค่าของ shopCategoryId ||
| shopDetail|Object| รายละเอียดของร้าน | "shopDetail" : {"eng":"","thai":"","chi1":"","chi2":""}|
| shopName|Object| ชื่อร้าน | "shopName" : {"eng":"","thai":"","chi1":"","chi2":""}|
| shopTel|String| เบอร์ร้าน ||
| shopUrl|Object| เว็บไซต์ร้าน ||
| workingTime|Object| เวลาเปิดทำการ ||
| updated_at | Datetime |วันที่แก้ไขข้อมูล|Auto Update|


## [x] 2.2 Get data Promotion detail
   GET /api/v2/promotion/{id:string}
### Description:
    ดึงข้อมูลรายการโปรโมชั่นโดยใช้ id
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
### Data Dictionary Promotion:
      รายละเอียดเหมือนข้อ 2.1
## 2.3 Promotion by location
GET /api/v2/promotion/byLocation?lat={lat}&long={long}
### Description:
    ดึงข้อมูลรายการโปรโมชั่นโดยใช้ ละติจูด ลองจิจูด
### Url parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Malls list|Yes | 0 | Yes
| limit |Maximum page of Malls list|Yes | 10 | Yes
|lat|latiude|No|No||
|long|longitude|No|No|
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

### Data Dictionary Promotion:
      รายละเอียดเหมือนข้อ 2.1
