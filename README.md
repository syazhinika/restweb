# Ex.05 Complex Problem: Restaurant Website
## Date:24/11/26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
home.html
```
Home.html
<html>
<head>
    <title>HINATA WORLD</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="home.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        HINATA WORLD
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h2>HINATA WORLD</h2>
    </div>
    <div class="quote-box">
        <p>"Good food , Good mood!"</p>
    </div>
    <div class="offer-box">
        <h2>Festival Food Corner</h2>
        <p>Try our Special food varieties in this season!</p>
        <h3>20% offer</h3>
        <p>Enjoy your favourite dishes with your friends and family.</p>
    </div>
    <div class="about">
        <h2>Welcome to Hinata World</h2>
        <p>
            Hinata world is a place for people to try different foods.
            We serve tasty food like noodles, sushi, and desserts.
            Our aim is to make new food everyday.
        </p>
    </div>
</div>
<footer>
    <p>&copy; 2026 Hinata World | YAZHINIKA- 26004619</p>
</footer>
</body>
</html>
```

home.css
```
Home.css
body {
    background-color:antiquewhite;
    background-image: url("background\ img.png");
    background-position: center;
    color:saddlebrown;
    font-size: 18px;
}
.header {
    background-color:peachpuff;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: maroon;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color:bisque;
    color: saddlebrown;
    text-align: center;
    padding: 25px;
    margin: 20px;
    border: 2px solid peru;
}
.quote-box {
    color: ivory;
    font-size: 22px;
    text-align: center;
    padding: 10px;
}
.offer-box {
    background-color: transparent;
    color: red;
    text-align: center;
    padding: 20px;
    margin: 20px;
    border: none;
}
.about {
    color: ivory;
    text-align: center;
    padding: 20px;
}
h2 {
    color: saddlebrown;
}
h3 {
    color: green;
}
footer {
    background-color: sienna;
    color: ivory;
    text-align: center;
    padding: 10px;
}
```

menu.html
```
menu.html
<html>
<head>
    <title>HINATA WORLD - MENU</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="menu.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        HINATA WORLD
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h1>OUR MENU</h1>
        <p>Explore the flavours!</p>
    </div>
    <h2>Food varieties</h2>
    <div class="menu-item">
        <h3>1. chicken Rice</h3>
        <img src="chicken Rice.jpg" width="200" height="150">
        <p>Delicious chicken rice with a perfect blend of spices.</p>
        <p>Price: ₹140</p>
    </div>
    <div class="menu-item">
        <h3>2. dosa</h3>
        <img src="dosa.jpg" width="200" height="150">
        <p>Crispy dosa served hot with tasty chutney and sambar.</p>
        <p>Price: ₹80</p>
    </div>
    <div class="menu-item">
        <h3>3. paneer rice</h3>
        <img src="paneer rice.jpg" width="200" height="150">
        </p>Tasty rice mixed with soft paneer pieces and spices.></p>
        <p>Price: ₹90</p>
    </div>
    <div class="menu-item">
        <h3>4. parotta</h3>
        <img src="parotta.jpg" width="200" height="150">
        <p>Soft and flaky parotta served hot with tasty curry.</p>
        <p>Price: ₹50</p>
    </div>
    <div class="menu-item">
        <h3>5. prawn briyani</h3>
        <img src="prawn briyani.jpg" width="200" height="150">
        <p>Flavourful biryani with fresh prawns.</p>
        <p>Price: ₹180</p>
    </div>
    <div class="menu-item">
        <h3>6. pulao</h3>
        <img src="pulao.jpg" width="200" height="150">
        <p>Aromatic rice cooked with fresh vegetables.</p>
        <p>Price: ₹120</p>
    </div>
    <div class="menu-item">
        <h3>7. puttu</h3>
        <img src="puttu.jpg" width="200" height="150">
        <p>Steamed rice puttu served hot with coconut.</p>
        <p>Price: ₹200</p>
    </div>
    <div class="menu-item">
        <h3>8. Mandi</h3>
        <img src="mandi.jpg" width="200" height="150">
        <p>Delicious mandi rice with spices</p>
        <p>Price: ₹250</p>
    </div>
    <div class="menu-item">
        <h3>9. mexican rice</h3>
        <img src="mexican rice.jpg" width="200" height="150">
        <p>Spicy rice mixed with fresh vegetables and Mexican flavours.</p>
        <p>Price: ₹190</p>
    </div>
    <div class="menu-item">
        <h3>10. mutton briyani</h3>
        <img src="mutton briyani.jpg" width="200" height="150">
        <p>Hot and spicy biryani with soft mutton pieces.</p>
        <p>Price: ₹140</p>
    </div>
    <div class="menu-item">
        <h3>11. Egg rice</h3>
        <img src="egg rice.jpg" width="200" height="150">
        <p>Tasty rice mixed with scrambled eggs.</p>
        <p>Price: ₹70</p>
    </div>
    <div class="menu-item">
        <h3>12. Fish briyani</h3>
        <img src="fish briyani.jpg" width="200" height="150">
        <p>Tasty biryani served with soft fish pieces.</p>
        <p>Price: ₹100</p>
    </div>
</div>
<footer>
    <p>&copy; 2026 Hinata World | YAZHINIKA - 26004619</p>
</footer>
</body>
</html>
```

menu.css
```
menu.css
body {
    background-color: lavenderblush;
    background-image: url("background\ img.png");
    color: rebeccapurple;
    font-size: 18px;
}
.header {
    background-color: brown;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: hotpink;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color: pink;
    color: maroon;
    text-align: center;
    padding: 20px;
}
h2 {
    color: darkred;
    text-align: center;
}
h3 {
    color: palevioletred;
    font-size: 22px;
    margin: 15px;
}
p {
    color: darkcyan;
    font-size: 17px;
}
img {
    width: 150px;
    height: 120px;
    border: 2px solid pink;
    margin: 10px;
}
.menu-item {
    display: inline-block;
    width: 200px;
    margin: 15px;
    text-align: center;
}
footer {
    background-color: violet;
    color: white;
    text-align: center;
    padding: 10px;
}
```

admin.html
```
admin.html
<html>
<head>
    <title>HINATA WORLD - ADMIN</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="admin.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        HINATA WORLD
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h1>MEET OUR TEAM</h1>
        <p>The people behind hinata world</p>
    </div>
    <h2>Our Administration</h2>
    <div class="admin-item">
        <h3>1. Yazhinika S</h3>
        <p>Restaurant Manager</p>
        <img src="Yazhinika.jpeg" width="150">
    </div>
    <div class="admin-item">
        <h3>2.pradheep Kumar </h3>
        <p>Head Chef</p>
        <img src="pradheep kumar.jpg" width="150">
    </div>
    <div class="admin-item">
        <h3>3. shakthisri gopalan</h3>
        <p>Assistant Chef</p>
        <img src="shakthisri gopalan.jpg".jpg" width="150">
    </div>
    <div class="admin-item">
        <h3>4. sidsri ram</h3>
        <p>Finance Manager</p>
        <img src="sidsri ram.jpg" width="150">
    </div>
    <div class="admin-item">
        <h3>5. shreya ghoshal</h3>
        <p>Customer Relations Manager</p>
        <img src="shreya ghoshal.jpg" width="150">
    </div>
    <div class="admin-item">
        <h3>6. sai abiyankar</h3>
        <p>Operations Manager</p>
        <img src="sai abiyankar.jpg" width="150">
    </div>
</div>
<footer>
    <p>&copy; 2026 Hinata world | YAZHINIKA - 26004619</p>
</footer>
</body>
</html
```

admin.css
```
admin.css
body {
    background-color: palevioletred;
    background-image: url("background\ img.png");
    color: maroon;
    font-size: 18px;
}
.header {
    background-color: pink;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: salmon;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color: pink;
    color: maroon;
    text-align: center;
    padding: 20px;
}
h2 {
    color: plum;
    text-align: center;
}
h3 {
    color: maroon;
    font-size: 22px;
    text-align: center;
}
p {
    color: white;
    font-size: 17px;
    text-align: center;
}
img {
    width: 150px;
    height: 150px;
    border: 2px solid pink;
    margin: 10px;
}
.admin-item {
    display: inline-block;
    width: 200px;
    margin: 15px;
    text-align: center;
}
footer {
    background-color: red;
    color: white;
    text-align: center;
    padding: 10px;
}
```

contact.html
```
contact.html
<html>
<head>
    <title>HINATA WORLD - CONTACT</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="contact.css">
</head>
<body>
<div class="header">
    <div class="head-child1">
        <a href="home.html">HINATA WORLD</a>
    </div>
    <div class="head-child2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
</div>
<div class="container">
    <div class="title">
        <h1>CONTACT US</h1>
        <p>We would love to hear from you!</p>
    </div>
    <h2>Get in Touch</h2>
    <h3>Our Address</h3>
    <p>12 Dream Street, chennai.</p>
    <h3>Phone Number</h3>
    <p>+91 6385750417</p>
    <h3>Email Address</h3>
    <p>HinataWorld@gmail.com</p>
    <h3>Opening Hours</h3>
    <p>Monday - Sunday</p>
    <p>11:00 AM - 11:00 PM</p>
</div>
<footer>
    <p>&copy; 2026 Hinata world | YAZHINIKA - 26004619</p>
</footer>
</body>
</html>
```

contact.css
```
contact.css
body {
    background-color: plum;
    background-image: url("background.png");
    color: maroon;
    font-size: 18px;
}
.header {
    background-color: pink;
    display: flex;
    justify-content: space-between;
    position: fixed;
    left: 0;
    top: 0;
    width: 97%;
    padding: 10px;
}
.header a {
    color: maroon;
    text-decoration: none;
    margin: 10px;
}
.head-child1 {
    text-align: left;
}
.head-child2 {
    text-align: right;
}
.container {
    margin-top: 80px;
}
.title {
    background-color: pink;
    color: teal;
    text-align: center;
    padding: 25px;
}
h2 {
    color: white;
    text-align: center;
}
h3 {
    color: plum;
    font-size: 22px;
    text-align: center;
}
p {
    color: palevioletred;
    font-size: 18px;
    text-align: center;
    padding: 5px;
}
footer {
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 10px;
}
```


## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
