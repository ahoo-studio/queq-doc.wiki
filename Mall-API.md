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


## [x] 1.3 Get malls floor list
     GET /api/v2/mall/floor/list/{mallId : string}
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Malls list|Yes | 0 | Yes
| limit |Maximum page of Malls list|Yes | 10 | Yes

### Returns:
```json
{
"data": [
        {
            "_id": "5bc06b96794a206482e349a5",
            "created_at": "2018-10-08T11:01:46Z",
            "mall": {
                "_id": "5bcf5fb7fe135920500046f2",
                "created_at": "2018-10-23T17:51:51Z",
                "filenameLogo1": "5c25dad371f53.png",
                "filenameLogo2": "5c25dad37236a.png",
                "indoorDistanceFromInterest": 200,
                "indoorStartFloor": 0,
                "isActive": true,
                "isFixedBugFloor": false,
                "isSponser": true,
                "location": {
                    "coordinates": [
                        100.54075285792,
                        13.745195191261
                    ],
                    "type": "Point"
                },
                "mallAddress": {
                    "chi1": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330",
                    "chi2": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330",
                    "eng": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330",
                    "thai": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330"
                },
                "mallDetail": {
                    "chi1": "Gaysorn Village",
                    "chi2": "Gaysorn Village",
                    "eng": "",
                    "thai": "เกษรวิลเลจ"
                },
                "mallName": {
                    "chi1": "Gaysorn Village",
                    "chi2": "Gaysorn Village",
                    "eng": "Gaysorn Village",
                    "thai": "เกษรวิลเลจ"
                },
                "mapIndoorId": "EIM-0a656478-3d18-40a3-bfda-8eaacc0d9e55",
                "mapOutdoorId": "GaysornVillage",
                "order": 9,
                "updated_at": "2019-05-29T05:15:35Z"
            },
            "mallFloorDetail": {
                "chi1": "Gaysorn Village, Floor 3",
                "chi2": "Gaysorn Village, Floor 3",
                "eng": "Gaysorn Village, Floor 3",
                "thai": "ศูนย์การค้าเกษร ชั้น 3"
            },
            "mallFloorName": {
                "chi1": "Gaysorn Village, Floor 3",
                "chi2": "Gaysorn Village, Floor 3",
                "eng": "Gaysorn Village, Floor 3",
                "thai": "ศูนย์การค้าเกษร ชั้น 3"
            },
            "mallId": "5bcf5fb7fe135920500046f2",
            "mapIndoorFloorData": "5",
            "mapIndoorFloorKey": "Gaysorn Village, Floor 3",
            "updated_at": "2018-11-15T09:32:10Z"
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

## 1.4 Mall Floor list by location
GET /api/v2/mall/floor/byLocation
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
    "data": {
        "mallFloors": [
           {
            "_id": "5bc06b96794a206482e349a5",
            "created_at": "2018-10-08T11:01:46Z",
            "mall": {
                "_id": "5bcf5fb7fe135920500046f2",
                "created_at": "2018-10-23T17:51:51Z",
                "filenameLogo1": "5c25dad371f53.png",
                "filenameLogo2": "5c25dad37236a.png",
                "indoorDistanceFromInterest": 200,
                "indoorStartFloor": 0,
                "isActive": true,
                "isFixedBugFloor": false,
                "isSponser": true,
                "location": {
                    "coordinates": [
                        100.54075285792,
                        13.745195191261
                    ],
                    "type": "Point"
                },
                "mallAddress": {
                    "chi1": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330",
                    "chi2": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330",
                    "eng": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330",
                    "thai": "เกษรวิลเลจ แขวงลุมพินี เขตปทุมวัน กรุงเทพมหานคร 10330"
                },
                "mallDetail": {
                    "chi1": "Gaysorn Village",
                    "chi2": "Gaysorn Village",
                    "eng": "",
                    "thai": "เกษรวิลเลจ"
                },
                "mallName": {
                    "chi1": "Gaysorn Village",
                    "chi2": "Gaysorn Village",
                    "eng": "Gaysorn Village",
                    "thai": "เกษรวิลเลจ"
                },
                "mapIndoorId": "EIM-0a656478-3d18-40a3-bfda-8eaacc0d9e55",
                "mapOutdoorId": "GaysornVillage",
                "order": 9,
                "updated_at": "2019-05-29T05:15:35Z"
            },
            "mallFloorDetail": {
                "chi1": "Gaysorn Village, Floor 3",
                "chi2": "Gaysorn Village, Floor 3",
                "eng": "Gaysorn Village, Floor 3",
                "thai": "ศูนย์การค้าเกษร ชั้น 3"
            },
            "mallFloorName": {
                "chi1": "Gaysorn Village, Floor 3",
                "chi2": "Gaysorn Village, Floor 3",
                "eng": "Gaysorn Village, Floor 3",
                "thai": "ศูนย์การค้าเกษร ชั้น 3"
            },
            "mallId": "5bcf5fb7fe135920500046f2",
            "mapIndoorFloorData": "5",
            "mapIndoorFloorKey": "Gaysorn Village, Floor 3",
            "updated_at": "2018-11-15T09:32:10Z"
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