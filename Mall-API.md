# 1. Mall

## [x] 1.1 Get malls list
    GET /api/v2/mall/list?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Malls list|Yes | 0 | Yes
| limit |Maximum page of Malls list|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "malls": [
             {
                "_id": "5bcfe5c5f9cec52a70002e32",
                "created_at": "2018-10-23T17:51:51Z",
                "filenameLogo1": "5c25dab007cad.png",
                "filenameLogo2": "5c25dab0080a1.png",
                "indoorDistanceFromInterest": 200,
                "indoorStartFloor": 0,
                "isActive": true,
                "isFixedBugFloor": false,
                "isSponser": true,
                "location": {
                    "coordinates": [
                        100.54096072912,
                        13.74595205755
                    ],
                    "type": "Point"
                },
                "mallAddress": {
                    "chi1": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331",
                    "chi2": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331",
                    "eng": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331",
                    "thai": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331"
                },
                "mallDetail": {
                    "chi1": "Gaysorn Village",
                    "chi2": "Gaysorn Village",
                    "eng": "",
                    "thai": "เกษรทาวเวอร์"
                },
                "mallName": {
                    "chi1": "Gaysorn Tower",
                    "chi2": "Gaysorn Tower",
                    "eng": "Gaysorn Tower",
                    "thai": "เกษรทาวเวอร์"
                },
                "mapIndoorId": "EIM-5d42586c-fa4a-41f2-9fee-5b8964a75462",
                "mapOutdoorId": "GaysornTower",
                "order": 0,
                "updated_at": "2019-05-29T05:15:26Z"
            },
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
## [x] 1.2 Get mall Detail
    GET /api/v2/mall/{mallId : string}
### Url parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| mallId |ID of this mall|No | 0 | Yes

### Returns:
```json
{
    "data": {
                "_id": "5bcfe5c5f9cec52a70002e32",
                "created_at": "2018-10-23T17:51:51Z",
                "filenameLogo1": "5c25dab007cad.png",
                "filenameLogo2": "5c25dab0080a1.png",
                "indoorDistanceFromInterest": 200,
                "indoorStartFloor": 0,
                "isActive": true,
                "isFixedBugFloor": false,
                "isSponser": true,
                "location": {
                    "coordinates": [
                        100.54096072912,
                        13.74595205755
                    ],
                    "type": "Point"
                },
                "mallAddress": {
                    "chi1": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331",
                    "chi2": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331",
                    "eng": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331",
                    "thai": "เกษรทาวเวอร์ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10331"
                },
                "mallDetail": {
                    "chi1": "Gaysorn Village",
                    "chi2": "Gaysorn Village",
                    "eng": "",
                    "thai": "เกษรทาวเวอร์"
                },
                "mallName": {
                    "chi1": "Gaysorn Tower",
                    "chi2": "Gaysorn Tower",
                    "eng": "Gaysorn Tower",
                    "thai": "เกษรทาวเวอร์"
                },
                "mapIndoorId": "EIM-5d42586c-fa4a-41f2-9fee-5b8964a75462",
                "mapOutdoorId": "GaysornTower",
                "order": 0,
                "updated_at": "2019-05-29T05:15:26Z"
    },
    "isSuccess": true
}
```
