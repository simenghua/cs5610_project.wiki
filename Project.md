# Project Description
Project Name: Supreme<br/>
Team Member: Jiawei Zhang, Yujun Mao, Simeng Hua<br/>
Demo: https://youtu.be/Ocf3ProePSE

# Problem Statement and Proposed Solution
Supreme is a famous street brand and becomes more and more popular nowadays. All the Supreme items are limited in quantity and they are usually sold out online in several seconds. Most of Supreme items have great resale value. Many people want to resell their Supreme items to make some money and many other Supreme fans want to buy Supreme items even their prices are higher than retail prices. People are using websites such as eBay.com to handle the transaction. However, there is no resale platform specifically for Supreme in the market. Our project is created for Supreme fans. In our project, we solved this problem by making a transaction platform specifically for Supreme. Sellers can list their Supreme items by adding item details including name, size, color, image, price, and category. Buyers can browse all the listing items and buy them. Only buyers can buy listing items. If a seller wants to buy, he/she has to create a separate buyer account.  

# Domain Object and Relation to Human User
We have only one domain object: item. Item has attributes name, color, category, size, URL of its picture, price, buyer, and seller. For each item, its category can only be one of jacket, shirt, top, sweatshirt, pants, hat, bag, skate, accessory; its size can only be one of no size, small, medium, large, extra large. Both item’s buyer and seller are user objects, which are referred by their user id. An item object
1. 	Can be created, updated or deleted by a Seller user;
2. 	Can be added to cart and checked out by a Buyer user;
3. 	Can be deleted by an Admin user;
4. 	Can only be viewed by an Anonymous user;
5. Can be searched by name and category by any user types.

# User Goals 
## i. An Admin user 
1.	Can create users of buyer and seller;
2. 	Can update or delete users;
3. 	Can search and view all listing items;
4. Can delete listing items;
## ii. A Buyer user
1. 	Can browse all listed items;
2. 	Can search and buy items;
3. 	Can edit and update his/her user information;
4. 	Can view his/her order history;
## iii. A Seller user 
1. 	Can search and browse all listed items, but cannot add items to cart or check out;
2. 	Can view all items he/she posted;
3. 	Can edit and update his/her user information;
4.	Can view his/her sale history;
## iv. An Anonymous user
1. Can search and view all listing items, but has to login or register to add items to cart

# User Relation to Other Users
## i. An Admin user 
1.	Can create users of buyer and seller;
2.	Can update or delete users;
## ii. A Buyer user
1. Can view and buy listed items posted by sellers. Items bought by this buyer can be found in his/her order history.
## iii. A Seller user 
1. Can post, edit and update items he/she wants to sell. Items sold by this seller can be found in his/her sale history;
## iv. An Anonymous user
1. Can view all listing items, but has to login or register to add items to cart.

# User Relation to Domain Objects
## i. An Admin user
1. Can search and view any listing items by name or category
2. Can delete any items
## ii. A Buyer user
1. Can search and view any listing items by name or category
2. Can add items to cart and check out
3. Can review items he/she bought
## iii. A Seller user 
1. Can search and view any listing items by name or category
2. Can post an item he/she wants to sell
3. Can edit and update his/her posted items
4. Can review items he/she sold
## iv. An Anonymous user
1. Can search and view any listing items by name or category
2. Cannot add items to cart unless he/she logins as an existing user or registers as a new user


