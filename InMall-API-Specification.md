# Inmall Game API Overviews

***

* [x] [0. Authentication](https://github.com/ahoo-studio/inmall-doc/wiki/Authen-API)
* [x] [1. Player](https://github.com/ahoo-studio/inmall-api/wiki/Player-API) (**Delete player not yet implement.**)
* [x] [2. Costume]()
* [x] [3. TeamPlayer]()
* [x] [4. Sticker]()
* [x] [5. Monster]()
* [x] [5A. WildMonster]()
* [x] [5B. MonsterDefault]()
* [x] [6. ZoneType]()
* [x] [7. ItemPlayer, ItemDefault, categoryItem]()
* [x] [7A. WildItem]()
* [x] [8. Mall, MallFloor]()
* [x] [8A. Shop]()
* [x] [9. Channel]()
* [x] [10. User]()
* [x] [11. Friend]()
* [x] [12. News]()
* [x] [13. NewsType]()
* [x] [14. ShopMode]()
* [x] [15. shopAsserts]()
* [x] [16. shopAds]()
* [x] [17. ShopCategory]()
* [x] [18. PrivilegeGroup]()
* [x] [19. PrivilegeDefaultPlayers]()
* [x] [20. PrivilegeDefaultShops]()
* [x] [PrivacyPolicy](###%2010.%20PrivacyPolicy)  
### Helpers
* [ER Diagram](https://github.com/ahoo-studio/inmall-api/wiki/InMall-API-Specification#er-diagram)
* [Authentication Diagram](https://github.com/ahoo-studio/inmall-api/wiki/InMall-API-Specification#authentication-diagram)

### More Information
> For geospatial please review  https://docs.mongodb.com/manual/reference/geojson/#overview

> DateTime referrence  
// 2006-01-02T15:04:05Z  
// 2006-01-02T15:04:05+07:00  
t, _ = time.Parse(time.RFC3339, "2006-01-02T15:04:05Z")  
t, _ = time.Parse(time.RFC3339, "2006-01-02T15:04:05+07:00")  

### ER Diagram
![ER Diagram](https://github.com/ahoo-studio/inmall-api/wiki/assets/ER-Diagram-1.png)

### Authentication Diagram
![Auth Diagram](https://github.com/ahoo-studio/inmall-api/wiki/assets/Authentication.jpg)
