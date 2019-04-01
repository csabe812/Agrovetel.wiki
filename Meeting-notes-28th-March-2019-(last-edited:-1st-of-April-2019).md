tables:  
`User (id, fullname, eMail, password, phoneNumber, countyId)`  
`Role(id, rolename)`  
`Ads(id, title, price, description, timestamp, sellOrSearch, yearOfManufact, hp, categoryId, manufacturerId, userId)`  
`Category(id, categoryname)`  
`Manufacturer(id, manufacturerName)`  
`Counties(id, countyname)`

Role:
* GLOBAL_ADMIN
* ADMIN
* USER

Category:
* Tractor (<= 50HP)
* Tractor (> 50HP)
* Combine harvester
* Seed drill
* Cultivator
* Tyre
* Others

Future works:
* Listing Ads by countyId (FOR ALL)
* Listing Ads by categoryId (FOR ALL)
* Listing "My ads" (FOR CURRENT USER)
* Listing registered Users (FOR ADMIN)
* CREATE-READ-UPDATE-DELETE (CRUD) users, ads, manufactures
* "To the top" action: every user can put one ad (a day) to the top

Template:  
[Bootstarp ecommerce](http://bootstrap-ecommerce.com/ui-ecommerce/starter-page-listing.html#)