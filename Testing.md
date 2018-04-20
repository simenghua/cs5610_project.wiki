# Accounts
* admin/admin  -Admin role 
* bob/bob      -Seller role 
* dan/dan      -Buyer role 
* alice/alice  -Buyer role 
* (anonymous)  -Anonymous role 


# Testing Steps
## **i. A user related to another user**
When buyer dan buys an item listed by seller bob, this item will appear both in ban's order history and bob's sale history.
1. Login with seller account bob/bob.
2. In profile page, click "sell" button. List an item named as "Box Logo Tee" following the instructions.
3. Logout bob/bob and login in with buyer account dan/dan.
4. Go to home page and type "Box" in search box and click search button. The Box Logo Tee will appear in the search result.
5. Go to the detailed product page by clicking the Box Logo Tee image.
6. Click "add to cart" and then go to the shopping cart by clicking the cart sign in the left side of the footer.
7. Click "Checkout" button and fill in all the information needed in the checkout page and then click "Check Out".
8. Go to buyer profile by clicking the user sign in the right sign of the footer.
9. Click "Order History" button and you will see the Box Logo Tee is listed in the order history.
10. Switch the account with seller bob/bob.
11. In seller profile page, Click "Sale History" button and you will see the Box Logo Tee is listed in the sale history.


## **ii. A user searches for list of domain objects that match a criteria**
After seller bob listing an item called "Box Logo Tee", buyer dan can search for this item by searching with the key words.
1. Login with seller account bob/bob.
2. In profile page, click "sell" button. List an item named as "Box Logo Tee" following the instructions.
3. Logout bob/bob and login in with buyer account dan/dan.
4. Go to home page and type "Box" (or any key words related to "Box Logo Tee") in search box and click search button. The Box Logo Tee will appear in the search result.


## **iii. A user views details of a particular domain object listed in the search results**
After seller bob listing an item called "Box Logo Tee", buyer dan can search for this item and go to the detailed product page.
1. Login with seller account bob/bob.
2. In profile page, click "sell" button. List an item named as "Box Logo Tee" following the instructions.
3. Logout bob/bob and login in with buyer account dan/dan.
4. Go to home page and type "Box" in search box and click search button. The Box Logo Tee will appear in the search result.
5. Go to the detailed product page by clicking the Box Logo Tee image.


## **iv. A user views all domain objects related to the user**
Buyer dan sees all orders listed in his order history
1. Login with seller account bob/bob.
2. In profile page, click "sell" button. List first item named as "Box Logo Tee" and second item names as "Supreme Logo Hat".
3. Logout bob/bob and login in with buyer account dan/dan.
4. Go to home page and type "Box" in search box and click search button. The Box Logo Tee will appear in the search result.
5. Go to the detailed product page by clicking the Box Logo Tee image and add it to the cart.
6. Go to home page and type "Hat" in search box and click search button. The Supreme Logo Hat will appear in the search result.
7. Go to the detailed product page by clicking the Supreme Logo Hat image and add it to the cart.
8. Go to the shopping cart by clicking the cart sign in the left side of the footer.
9. Click "Checkout" button and fill in all the information needed in the checkout page and then click "Check Out".
10. Go to buyer profile by clicking the user sign in the right sign of the footer.
11. Click "Order History" button and you will see all bought items are listed in the order history.


## **v. A user views all other users related to the user**
Seller bob can view all the users bought his items in sale history.
1. Login with seller account bob/bob.
2. In profile page, click "sell" button. List first item named as "Box Logo Tee" and second item names as "Supreme Logo Hat".
3. Logout bob/bob and login in with buyer account dan/dan.
4. Go to home page and type "Box" in search box and click search button. The Box Logo Tee will appear in the search result.
5. Go to the detailed product page by clicking the Box Logo Tee image and add it to the cart.
8. Go to the shopping cart by clicking the cart sign in the left side of the footer.
9. Click "Checkout" button and fill in all the information needed in the checkout page and then click "Check Out".
10. Switch the account with buyer alice/alice
11. repeat the step from 4 to 9, but searching with "Hat" to buy the Supreme Logo Hat.
12. Switch the account with seller bob/bob and go to sale history by clicking "Sale History" in profile page.
13. All the buyers are shown in bob's sale history.


## **vi. A user related to a domain object**
Buyer buys a product.
1. Login with seller account bob/bob.
2. In profile page, click "sell" button. List an item named as "Box Logo Tee" following the instructions.
3. Logout bob/bob and login in with buyer account dan/dan.
4. Go to home page and type "Box" in search box and click search button. The Box Logo Tee will appear in the search result.
5. Go to the detailed product page by clicking the Box Logo Tee image.
6. Click "add to cart" and then go to the shopping cart by clicking the cart sign in the left side of the footer.
7. Click "Checkout" button and fill in all the information needed in the checkout page and then click "Check Out" to buy the item.


## **vii. A domain object related to another domain object**
An order that contains several products
1. Login with seller account bob/bob.
2. In profile page, click "sell" button. List first item named as "Box Logo Tee" and second item names as "Supreme Logo Hat".
3. Logout bob/bob and login in with buyer account dan/dan.
4. Go to home page and type "Box" in search box and click search button. The Box Logo Tee will appear in the search result.
5. Go to the detailed product page by clicking the Box Logo Tee image and add it to the cart.
6. Go to home page and type "Hat" in search box and click search button. The Supreme Logo Hat will appear in the search result.
7. Go to the detailed product page by clicking the Supreme Logo Hat image and add it to the cart.
8. Go to the shopping cart by clicking the cart sign in the left side of the footer and there are two items in the cart.


## **viii. An admin creates a user**
1. Login in with Admin account admin/admin.
2. Click "Edit Users" button in admin profile page.
3. Go to user create page by clicking "New User" button.
4. Fill in the username and password for this new user and confirm the entry by clicking "Submit" button.

## **ix. An admin lists all users**
1. Login in with Admin account admin/admin.
2. Click "Edit Users" button in admin profile page.
3. Click "Show All" button and all users will show in page.

## **x. An admin edits/updates a particular user**
1. Login in with Admin account admin/admin.
2. Click "Edit Users" button in admin profile page.
3. Type the particular user name in User Search box and click the "Search" button.
4. This particular user will show on page.
5. Go to user edit page by clicking "Update" button under the user information.
6. Edit the user information and confirm the change by clicking "Update" button.

## **xi. An admin removes a user**
1. Login in with Admin account admin/admin.
2. Click "Edit Users" button in admin profile page.
3. Click "Show All" button and all users will show in page or Type the particular user name in User Search box and click the "Search" button.
4. Click "Delete" button under the user information and the user will be deleted.