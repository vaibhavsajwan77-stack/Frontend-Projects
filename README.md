# THRIFT IT 

A modern thrift clothing e-commerce website built using **HTML, CSS, and JavaScript**. THRIFT IT promotes sustainable fashion by providing a platform to browse, add to cart, and purchase unique thrift clothing items.

## Features

✨ Modern and responsive UI

🛒 Add products to cart

📦 View cart with product images and prices

💳 Checkout multiple products at once

📱 Mobile-friendly design

🎨 Clean and aesthetic thrift-fashion inspired interface

## Pages

### Home Page (`thrift.html`)

* Hero section
* Product categories
* Featured products
* Product listings
* Add to Cart functionality
* Buy Now functionality

### Cart Page (`cart.html`)

* Displays all selected products
* Product image preview
* Remove items from cart
* Cart total calculation
* Proceed to checkout

### Checkout Page (`buy-now.html`)

* Displays all products selected for checkout
* Shipping details form
* Payment method selection
* Order placement system

## Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* Local Storage API

## How It Works

1. Browse products on the home page.
2. Click **Add to Cart** to save products.
3. Open the cart page to review items.
4. Click **Proceed to Checkout**.
5. Fill shipping information.
6. Place your order.

## Local Storage Used

### Cart Items

```javascript
localStorage.setItem("cart", JSON.stringify(cart));
```

### Checkout Items

```javascript
localStorage.setItem("checkoutItems", JSON.stringify(cart));
```

## Future Improvements

* User authentication
* Wishlist feature
* Online payment gateway integration
* Product search and filters
* Order tracking
* Backend database integration

## Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/thrift-it.git
```

2. Open the project folder

```bash
cd thrift-it
```

3. Run `thrift.html` in your browser.

## Author

Created by Shane

## License

This project is open-source and available under the MIT License.
