# 3.PrivilegeShops
## [x] 3.1 PrivilegeShops List
GET /api/v1/privilegeShops/list
### Description:
    ดึงข้อมูลรายการ privilegeShops
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
| page |Current page of shops on this floor|Yes | 0 | Yes
| limit |Maximum page of shops on this floor|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        },
        "privilegeShops": [
                    {
                        "_id": "5bd09f386a10e0dca48f3a12",
                        "created_at": "2018-10-23T08:56:39Z",
                        "expiredDateTime": "2018-01-05T00:00:00Z",
                        "filenameLogo1": "GS1_LG_012.png",
                        "filenameLogo2": "GS2_LG_012.png",
                        "isActive": true,
                        "isGoldenMinutes": true,
                        "isReachDateTime": true,
                        "order": 0,
                        "privilegeDefaultId": "5bd09e296a10e0dca48f3689",
                        "privilegeShopDetails": {
                            "chi1": "",
                            "chi2": "",
                            "eng": "10% discount on of 400 Bath / Sales slip for food and drink.",
                            "thai": "ลด 10% เมื่อทานครบ 400 บาทขึ้นไป/เซลล์สลิป สำหรับค่าอาหารและเครื่องดื่ม"
                        },
                        "privilegeShopTitles": {
                            "chi1": "THE WISDOM Credit Card Privilege for Jeffer Steak & Seafood.",
                            "chi2": "THE WISDOM Credit Card Privilege for Jeffer Steak & Seafood.",
                            "eng": "THE WISDOM Credit Card Privilege for Jeffer Steak & Seafood.",
                            "thai": "สิทธิพิเศษสำหรับลูกค้าบัตรเดอะวิสดอมกสิกรไทย [วิซ่า อินฟินิท]ในร้านเจฟเฟอร์ สเต็ก แอนด์ ซีฟู้ด"
                        },
                        "shopId": "5bc5743f6a10e0dca45564c8",
                        "startDateTime": "2018-01-01T00:00:00Z",
                        "updated_at": "2018-10-23T08:56:39Z"
                    }
                ]
         }
}
```

### Data Dictionary PrivilegeShops:
| Field| Type | Description | Default| 
| --- | --- | -------------|-------|
| _id | ObjectId |id ของรายการห้างนั้น|Auto|
| created_at | Datetime |วันที่บันทึกข้อมูล|Auto|
| expiredDateTime| Datetime |วันหมดอายุ||
| filenameLogo1 | String |รูปภาพของบัตรรูปที่ 1 จากการอัพโหลด||
| filenameLogo2 | String |รูปภาพของบัตรรูปที่ 2 จากการอัพโหลด||
| isActive| Boolean |สถานะการใช้งาน||
| isGoldenMinutes| Boolean |นาทีทอง||
| isReachDateTime| Boolean |ใช้คำณวนวันหมดอายุ ถ้าเป็นจริง ส่วนเป็น False ถือว่าไม่หมดอายุ เมื่อดึงข้อมูล ||
| order| Int |ลำดับ ||
| privilegeDefaultId| ObjectId |ค่าของ privilegeDefault ||
| privilegeShopDetails| Object |รายละเอียดของ privilegeShop ||
| privilegeShopTitle| Object |ชื่อของ privilegeShop ||
| shopId| ObjectId |ค่าของ shopId ||
| startDateTime| Datetime |วันที่เริ่มใช้งาน ||
| updated_at | Datetime |วันที่แก้ไขข้อมูล|Auto Update|



## [x] 3.2 PrivilegeShops detail
GET /api/v1/privilegeShops/{id:string}
### Description:
    ดึงข้อมูล privilegeShops โดยใช้ id
### Returns:
```json
{
  "data":{
           "_id": "5bd09f386a10e0dca48f3a12",
           "created_at": "2018-10-23T08:56:39Z",
           "expiredDateTime": "2018-01-05T00:00:00Z",
           "filenameLogo1": "GS1_LG_012.png",
           "filenameLogo2": "GS2_LG_012.png",
           "isActive": true,
           "isGoldenMinutes": true,
           "isReachDateTime": true,
           "order": 0,
           "privilegeDefaultId": "5bd09e296a10e0dca48f3689",
           "privilegeShopDetails": {
               "chi1": "",
               "chi2": "",
               "eng": "10% discount on of 400 Bath / Sales slip for food and drink.",
               "thai": "ลด 10% เมื่อทานครบ 400 บาทขึ้นไป/เซลล์สลิป สำหรับค่าอาหารและเครื่องดื่ม"
             },
            "privilegeShopTitles": {
                "chi1": "THE WISDOM Credit Card Privilege for Jeffer Steak & Seafood.",
                "chi2": "THE WISDOM Credit Card Privilege for Jeffer Steak & Seafood.",
                "eng": "THE WISDOM Credit Card Privilege for Jeffer Steak & Seafood.",
                "thai": "สิทธิพิเศษสำหรับลูกค้าบัตรเดอะวิสดอมกสิกรไทย [วิซ่า อินฟินิท]ในร้านเจฟเฟอร์ สเต็ก แอนด์ ซีฟู้ด"
             },
           "shopId": "5bc5743f6a10e0dca45564c8",
           "startDateTime": "2018-01-01T00:00:00Z",
           "updated_at": "2018-10-23T08:56:39Z"
  }
}
```
### Data Dictionary PrivilegeShops:
    ข้อมูลเหมือนข้อ 3.1

## [x] 3.3 PrivilegeShops by Location
GET /api/v1/privilegeShops/byLocation
### Description:
    ดึงข้อมูล privilegeShops โดย ส่งค่า ละติจูดลองจิจูด
### Url parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
|page |Current page of Malls list|Yes | 0 | Yes
|limit |Maximum page of Malls list|Yes | 10 | Yes
|lat|lattiude|No|No||
|long|longitude|No|No||
### Returns:
```json
{
    "data": {
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        },
       "privilegeShops": [
            {
                "_id": "5d108aa84ffb94f31311b432",
                "created_at": "2019-06-24T08:32:40Z",
                "expiredDateTime": "2019-12-31T00:00:00Z",
                "isActive": true,
                "isGoldenMinutes": false,
                "isReachDateTime": true,
                "order": 1,
                "privilegeDefaultId": "5bee97af9dc6d6b8321d7442",
                "privilegeShopDetails": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "อภิสิทธิ์เฉพาะบัตรเครดิตซิตี้ รับส่วนลด 10% เฉพาะค่าอาหาร",
                    "thai": "อภิสิทธิ์เฉพาะบัตรเครดิตซิตี้ รับส่วนลด 10% เฉพาะค่าอาหาร"
                },
                "privilegeShopTitles": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Greyhound Cafe รับส่วนลด 10% เฉพาะค่าอาหาร",
                    "thai": "Greyhound Cafe รับส่วนลด 10% เฉพาะค่าอาหาร"
                },
                "shopId": "5be8f2949dc6d68c48494b63",
                "startDateTime": "2019-06-24T00:00:00Z",
                "updated_at": "2019-07-02T08:26:06Z"
            }]
         }
}
```


### Data Dictionary PrivilegeShops:
    ข้อมูลเหมือนข้อ 3.1