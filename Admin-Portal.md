1. ## **Product list Activity**

### `Design`

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/Product_list.png" alt="product list image over here" width="300" height="600">

As shown in the above screenshot, all the details of the products are displayed on this page. The other settings like Login, Go to Cart, Previous Orders and Logout are implemented in the three dots of the toolbar.

> At the starting of the application users will land on this page
> This page shows a list of available products. 
> This product list is public information so the user does not need to sign-in or sign-up to see this.

### `Implementation`

# From this page, users have five options
> Go to the cart
> Go to previous orders
> Go to the product detail page
> Login and
> Logout

### `Data Design`

> * As mentioned above since the product and the details of the product are public it comes as the initial page. 
> * But to add to the cart or visit the previous orders page, the user has to login using his/her credentials. 
> * And if the user is not logged in then the Go to Cart, Previous Order and Logout buttons are disabled. 
> * First, when the app is opened, the system verifies if a token is present or not, if the token is present then the app will enable or disable the buttons accordingly.