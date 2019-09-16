# 3.PrivilegeShops
## [x] 3.1 PrivilegeShops List
GET /api/v2/privilegeShops/list

### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
| page |Current page of shops on this floor|Yes | 0 | Yes
| limit |Maximum page of shops on this floor|Yes | 10 | Yes
### Returns:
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