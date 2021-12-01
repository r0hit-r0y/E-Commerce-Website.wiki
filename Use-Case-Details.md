### Use Case Name: Sign-in & Sign up

**Actor**: User, Admin

**Scenario**:

1. 	 New users need to sign up.
2. 	Users need to sign in for smooth safely use of the system
3. 	 Admin must sign in to take control of the system. 

**Exception**:

1. 	Required page not found.
2. 	No database connection.

**Precondition**:

1. 	Users must have a stable internet connection.
2. 	Users have to log in to the system.

**Postcondition**:

1. 	Successful: successfully login. 
2. 	Unsuccessful: username or password incorrect. 
3. 	Exception: Try again.


### Use Case Name: Home

**Actor**: User

**Scenario**:

1. Users can see this page after login
2. First page and main page
3. User gets an overview of the whole website
4. Users can find many options on the homepage 

**Exception**:

1. Error 404
2. Website isn't available right now, please try again
3. In maintenance.

**Precondition**:

1. Users must have a stable internet connection.
2. Users have to have an account on the website.

**Postcondition**:

1. Successful: Show the homepage.
2. Unsuccessful: Can't log in or register for invalid information.
3. Exception: Error 404

### Use Case Name: User Dashboard

**Actor**: User

**Scenario**:

1. Users can view this option on the home page in the name of "My Account".
2. User can view his details in it which were used during registering his account.
3. Users can change their information.


**Exception**:

1. Error 404

**Precondition**:

1. User has to have an account.
2. Stable internet.

**Postcondition**:

1. Successful: Show user dashboard with all user information.
2. Unsuccessful: The dashboard is not loading.
3. Exception: Error 404

### Use case name: Products

**Actor**: User

**Scenario**:

1. Users will be able to select and add products. 
2. We will create a cart to add products. 
3. Users will receive a confirmation message after confirming the products.
4. Users can get offers on products.

**Exception**:

1. 	Failed to add products.
2. 	Stock out products
3. 	Page not found
 
**Precondition**:

1. Users has to have the account
 
**Postcondition**:

1. Successful: product selection is done
2. Unsuccessful: Order is done.
3. Exception: Page not found

### Use Case Name: New Arrivals

**Actor**: User

**Scenario**:

1. 	Users can view the home page menu.
2. 	At the top of the home page, Users can see the New Arrivals section.
3. 	Users click the “New Arrivals” button.
4. 	New pages will arrive with new arrival’s products. 
5. 	Users can buy based on their demand.

**Exception**:
1. 	Page not found.
2. 	No new arrivals available.

**Precondition**:
1. 	Users must have a stable internet connection.
2. 	Users have to log in to avail the section. 

**Postcondition**:

1. 	Successful: New arrivals page have been successfully availed
2. 	Unsuccessful: 
3. 	Exception: No new arrivals available.

### Use Case Name: Special Offers

**Actor**: User

**Scenario**:

1. 	Users can view the home page menu.
2. 	At the top of the home page, Users can see the special offers section.
3. 	Users click the “Special Offers” button.
4. 	New pages will arrive with different offers and discounts.
5. 	Users can select any offers of their choice.

**Exception**:

1. 	Page not found.
2. 	No offers available.

**Precondition**:

1. 	Users must have a stable internet connection.
2. 	Users have to log in to avail the offer.

**Postcondition**:
1. 	Successful: Offers have been successfully availed
2. 	Unsuccessful: Offer is not selected
3. 	Exception: No offers available.

### Use Case Name: Wish list

**Actor**: User

**Scenario**:

1. 	Users can view the “Wish list” button with every product.
2. 	Users click the wish list button for the product he/she likes.
3. 	Users can select multiple products and store them in the wishlist menu.
4. 	Users can view the wish lists from the navigation bar.

**Exception**:

1. 	Product has not been listed.
2. 	No database connection.
3. 	The following Page is not found.

**Precondition**:

1. 	Users have a registered account.
2. 	Users must have a stable internet connection.
3. 	Users have the URL of the website.

**Postcondition**:

1. 	Successful: Show the list of products from the wish list.
2. 	Unsuccessful: Show the message that the list hasn’t been wished listed.
3. 	Exception: Stay on the same page.

### Use Case Name: Find in Store

**Actor**: User

**Scenario**:

1. 	Users can view the search box on the home page.
2. 	Users can give any keywords related to the product.
3. 	Users can click on the search button to begin the find process.
4. 	Users can view the products which they search.

**Exception**:

1. 	No internet connection.
2. 	Blank page.
3. 	User doesn’t give a valid keyword.

**Precondition**:

1. 	Users must have a registered account.
2. 	Users must give valid keywords.
3. 	Users must click on the search button.

**Postcondition**:

1. 	Successful: Show the products related to the searching keyword.
2. 	Unsuccessful: Show the message that the product is not found.
3. 	Exception: Stay on the same page.

### Use Case Name: Men’s Section

**Actor**: User

**Scenario**:

1. 	Users can view the home page menu.
2. 	At the top of the home page, Users can see the Men’s Section.
3. 	Users click the “Men’s Section” button.
4. 	New pages will arrive with only the men’s products.  
5. 	Users can buy based on their demand.

**Exception**:

1. 	Page not found.

**Precondition**:

1. 	Users must have a stable internet connection.
2. 	Users have to log in to buy any product from the section. 

**Postcondition**:

1. 	Successful: “Men’s section” page has been successfully availed
2. 	Unsuccessful: Not added to cart.
3. 	Exception: No men’s product available.

### Use Case Name : Women section

**Actor**: User

**Scenario**:

1. User browses through the catalog and selects items to buy.
2. user goes to check out
3. user fills in the shipping information.
4. system presents full pricing information, including shipping
5. user fills in credit card information
6. System authorizes the purchase
7. System confirms sale immediately
8. The system sends a confirmation email to the user.
9. user clicks the “women products" button.
 
**Exception**:

1. System fails on saving item to list
2. An error has occurred.
3. Return the user to the main step. 
 
**Precondition**:

1. Users have a device with an internet connection.
2. Users can view an item in the catalog
3. User has the URL of the web app
 
**Postcondition**:

1. Successful: The item selected to be saved is visible to the user when the user saved items
2. Unsuccessful: The item selected to be saved is failed.
3. Exception: An error has occurred.

### Use Case Name: Kid’s Section

**Actor**: User

**Scenario**:

1. 	Users can view the home page menu.
2. 	At the top of the home page, Users can see the Kid’s Section.
3. 	Users click the “Kid’s Section” button.
4. 	New pages will arrive with only the kid’s products.  
5. 	Users can buy based on their demand.

**Exception**:

1. 	Page not found.

**Precondition**:

1. 	Users must have a stable internet connection.
2. 	Users have to log in to buy any product from the section. 

**Postcondition**:

1. 	Successful: Kid’s Section page have been successfully availed
2. 	Unsuccessful: Not added to cart.
3. 	Exception: No kid’s product available.

### Use case Name: Grocery Shopping

**Scenario**:

1. User can get 50%off on the Grocery.
2. Users can view Grocery and add options on the web page.
 
**Exception**:

1. 	Failed to add products.
2. 	Required option not found.
3. 	No connection. 
4. 	No discounts
 
**Precondition**:

1. User must have a stable internet connection.
2. Users have to select exact products.
 
**Postcondition**:

1. Successful: products have been successfully order
2. Unsuccessful: Product is not selected
3. Exception: No products available
 

### Use Case Name: Payment

**Actor**: User

**Scenario**:

1. Users can view this option when viewing a product.
2. Users can have this option after adding products to the cart.
3. Users can pay for any product with this option.

**Exception**:

1. Error 404

**Precondition**:

1. User has to have an account.
2. Users have to have bank accounts or cards.
3. Users have to purchase a product in order to make payments.
4. Stable internet.

**Postcondition:**

1. Successful: Successfully payment done!
2. Unsuccessful: Payment failed!
3. Exception: Error 404

### Use Case Name: Shipping information

**Actor**: User

**Scenario**: 

1. 	Users need to set the shipping address.
2. 	Users can view the shipping information
3. 	Admin update the shipping information.

**Exception**:

1. 	Shipping information not updated yet.

**Precondition**:

1. 	Users must have a stable internet connection.
2. 	Users must confirm the shipping address.
3.         Admin will confirm shipping information.

**Postcondition**:

1. 	Successful: Your shipping is under the process of delivery. 
2. 	Unsuccessful: shipping address is not valid. 
3. 	Exception: Refresh for the updates.

### Use Case Name: Reviews

**Actor**: User

**Scenario**:

1. 	Users can review the products. 
2. 	Users can make comments on particular products after passing that particular product.

**Exception**:

1. 	Reviews not found.
2. 	This category of products has been sold yet.

**Precondition**:

1. 	Users can review before purchasing a product. 
2. 	Users must buy products for commenting upon products.

**Postcondition**:

1. 	Successful: User can easily understand the product quality
2. 	Unsuccessful: review not available
3.    Exception: This category of products has been sold yet








