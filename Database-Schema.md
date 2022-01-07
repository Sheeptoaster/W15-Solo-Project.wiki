## Schema Overview
### ![Solo-DB-Schema](https://user-images.githubusercontent.com/85136034/148592427-e174f004-2ed8-41d6-ba6a-0a0da86715fd.png)

## Relations 

### Primary Key User.id

One to Many with Stores.ownerId

One to Many with Drinks.userId

One to Many with Checkin.userId


### Primary Key Stores.id

One to Many with Drinks.storeId

One to Many with Checkin.storeId

### Primary Key Drinks.id

One to Many with Checkin.drinkId

Many to Many with FlavorJoin.drinkId


### Primary Key Flavors.id

One to One with FlavorJoin.flavorId