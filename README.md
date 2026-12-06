# Ex.05 Complex Problem: Restaurant Website
## Date:01/12/26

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
```
menu.html

<html>
<head>
    <title>Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <nav>
        <a href="index.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
    <h1>MENU</h1>
    <div class="container">
        <div class="card">
            <img src="images/Mutton.jpg">
            <h2>Mutton Briyani</h2>
            <p>Rs. 604</p>
        </div>
        <div class="card">
            <img src="images/Veg Briyani.jpg">
            <h2>Veg Briyani</h2>
            <p>Rs. 339</p>
        </div>
        <div class="card">
            <img src="images/panner.jpg">
            <h2>Panner Butter Masala</h2>
            <p>Rs.280</p>
        </div>
        <div class="card">
            <img src="images/Egg.jpg">
            <h2>Egg Briyani</h2>
            <p>Rs.220</p>
        </div>
        <div class="card">
            <img src="images/chicken.jpg">
            <h2>Chicken Majestic Special Briyani</h2>
            <p>Rs. 509</p>
        </div>
        <div class="card">
            <img src="images/eparotta.jpg">
            <h2>Egg Ceylon Parotta</h2>
            <p>Rs. 320</p>
        </div>
        <div class="card">
            <img src="images/cparotta.jpg">
            <h2>chicken Kizhi Parotta</h2>
            <p>Rs. 570</p>
        </div>

        <div class="card">
            <img src="images/coconut.jpg">
            <h2>Coconut pudding</h2>
            <p>Rs. 150</p>
        </div>

    </div>

</body>
</html>

index.html

<html>
<head>
  <title>Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>
  <h1>THE MAJESTIC HOTEL</h1>
  <p class="subtitle">A Royal Feast in Every Bite</p>
  <p class="quote">"Food is symbolic of love when words are inadequate."</p>
  <p class="about">
    Wekcome to THE MAJESTIC MANOR.We serve fresh,delicious food made with care,bringing royal hospitality to every table.
  </p>
  <div class="gallery">
    <img src="images/image1.avif">
    <img src="images/image2.jpeg">
  </div>
  <footer>&copy; Roshinipriya - (26010199)</footer>
</body>
</html>

admin.html

<html>
<head>
    <title>Admin Team</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <nav>
        <a href="index.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
    <h1>ADMINISTRATION TEAM</h1>
    <div class="container">
        <div class="card">
            <img src="images/person1.jpeg">
            <h2>Roshinipriya</h2>
            <p>CEO</p>
        </div>
        <div class="card">
            <img src="images/person2.jpg">
            <h2>SivaKarthikeyan</h2>
            <p>Marketing Manager</p>
        </div>
        <div class="card">
            <img src="images/person3.jpeg">
            <h2>Dhanush</h2>
            <p>Operations Manager</p>
        </div>
        <div class="card">
            <img src="images/person4.jpg">
            <h2>Suriya</h2>
            <p>HR Manager</p>
        </div>
        <div class="card">
            <img src="images/person5.jpg">
            <h2>Jyothika</h2>
            <p>Executive Chef</p>
        </div>
        <div class="card">
            <img src="images/person6.jpg">
            <h2>Vijay Sethupathi</h2>
            <p>Customer Service Manager</p>
        </div>
    </div>
</body>
</html>

contact.html

<html>
<head>
    <title>Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <nav>
        <a href="index.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
    <h1>CONTACT</h1>
    <div class="contact">
        <h2>Visit us at:</h2>
        <p>
            537,Anna Salai,Fanepet,<br>
            Nandanam,Chennai<br>
            TamilNadu 600035
        </p>
        <h2>Phone:</h2>
        <p>+91 9876543210</p>
        <h2>Email ID:</h2>
        <p>Majestic234@gmail.com</p>
    </div>
</body>
</html>

style.css

body {
    margin: 0;
    padding: 20px;
    background: url("./images/background.avif") no-repeat center center fixed;
    background-size: cover;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
    font-size: medium;
    color: silver;
    min-height: 100vh;
}

nav {
    background-color: aliceblue;
    padding: 18px;
    text-align: right;
}

nav a {
    margin: 25px;
    color: black;
    font-size: 17px;
}

h1 {
    color: white;
    font-size: 65px;
    margin-top: 40px;
}

.container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.card {
    background-color: beige;
    color: black;
    width: 250px;
    padding: 15px;
    text-align: center;
    border-radius: 10px;
    box-sizing: border-box;
    margin-top: 20px;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    object-position: top;
    border-radius: 10px;
}

.contact {
    margin-left: 50px;
    font-size: 17px;
    line-height: 1.5;
}

.gallery img {
    width: 45%;
    height: 310px;
    object-fit: cover;

}

.about {
    text-align: center;
}

.quote{
    text-align: center;
}
.card h3{
    font-size: 18px;
    word-wrap: break-word;
}
.h3{
    font-weight: 900;
    font-size: 28px;
}
```

## OUTPUT:
![alt text](<Screenshot 2026-12-06 150000.png>)
![alt text](<Screenshot 2026-12-06 150019.png>)
![alt text](<Screenshot 2026-12-06 150051.png>)
![alt text](<Screenshot 2026-12-06 150109.png>)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
