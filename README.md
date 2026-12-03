# Ex.07 Restaurant Website
## Date:03/12/2026
## Ref No:26017865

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
Publish the website in the given URL.

## PROGRAM:
```
home.html
<html>
<head>
    <title>Taru's foodzone- Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>Taru's foodzone</h1>

    <h2>The taste of Indian!</h2>

    
    <p class="quote">
        "Good food is the foundation of genuine happiness."
    </p>

    <p class="description">
       "One cannot think well, love well, sleep well, if one has not dined well."
    </p>

    <div class="images">
        <img src="c:\Users\acer\Documents\res.jpg">
        <img src="c:\Users\acer\Documents\res1.jpg">
    </div>

    <footer>
        TARUNICA M - (26017865)
    </footer>

</body>
</html>
home.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-image: url(../../../Documents/background.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: rgb(36, 155, 155);
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: paleturquoise;
    font-size: 90px;
    margin: 20px;
}

h2 {
    color: white;
    font-size: 40px;
    margin: 25px;
}

.quote {
    color: white;
    text-align: center;
    font-size: 23px;
    font-style: italic;
    margin: 20px;
}

.description {
    color: white;
    text-align: center;
    font-size: 22px;
    margin: 25px;
}

.images {
    display: flex;
    justify-content: space-around;
    margin: 25px 8%;
    gap: 30px;
}

.images img {
    width: 48%;
    height: 300px;
    object-fit: cover;
}

footer {
    background-color: gray;
    text-align: center;
    padding: 10px;
    margin-top: 40px;
}
a{
    text-decoration: none;
}
menu.html
<html>
<head>
    <title>Taru's foodzone</title>
    <link href="menu.css" rel="stylesheet">
</head>

<body>

    <header>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Admin</a>
            <a href="contact.html">Contact</a>
            
        </nav>
    </header>

    <h1>MENU</h1>

    <div class="parent-card">

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\biriyani.jpg">
            </div>
            <div class="card-child2">
                <h3>Biryani</h3>
                <p>Rs. 420</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\noodles.jpg">
            </div>
            <div class="card-child2">
                <h3>Noodles</h3>
                <p>Rs. 280</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\chicken gravy.jpg">
            </div>
            <div class="card-child2">
                <h3>Chicken Gravy</h3>
                <p>Rs. 380</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\burger.jpg">
            </div>
            <div class="card-child2">
                <h3>Burger</h3>
                <p>Rs. 130</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\momo.jpg">
            </div>
            <div class="card-child2">
                <h3>Momo</h3>
                <p>Rs. 110</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\redvelvet.jpg">
            </div>
            <div class="card-child2">
                <h3>Red velvet</h3>
                <p>Rs. 120</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\oreo milkshake.jpg">
            </div>
            <div class="card-child2">
                <h3>Oreo Milkshake</h3>
                <p>Rs. 210</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="c:\Users\acer\Documents\juice.jpg">
            </div>
            <div class="card-child2">
                <h3>Juice</h3>
                <p>Rs. 100</p>
            </div>
        </div>

    </div>

    <footer>
        Designed & Developed by Tarunica M
    </footer>

</body>
</html>
menu.css
*{

    margin: 0;
    padding: 0;
    box-sizing: border-box;
}



body {
    margin: 0;
    
    background-image: url('../../../Documents/background.jpeg');
    background-size: cover;
    background-position: center;
    
    font-family: Georgia, serif;
}


.header {
    display: flex;
    justify-content: flex-end;
    padding: 20px;
}


nav {
    display: flex;
    justify-content: space-around;
    gap: 60px;
    background-color: rgb(213, 14, 84);
    border: 2px solid black;
    padding: 15px 30px;
}

nav a {
    color: purple;
    font-size: 16px;
    font-weight: bold;
}


h1 {
    color: turquoise;
    font-size: 80px;
    padding: 20px;
    margin: 0;

}


.parent-card {
    display: flex;
    flex-direction: row;
    justify-content: center;
    
    gap: 10px;
    padding: 20px;
}
.card {
    display: flex;
    flex-direction: column;
    width: 12%;
    background-color: beige;
    padding: 12px;
    text-align: center;
    
}
.card-child1 {
    width: 100%;
    height: 180px;
}
.card-child1 img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 10px;
}


.card-child2 {
    text-align: center;
}

.card-child2 h3 {
    font-size: 18px;
    color: black;
}

.card-child2 p {
    font-size: 15px;
    color: black;
}


footer {
    background-color: seashell;
    position: fixed;
    text-align: center;
    padding: 10px;
    width: 100%;
    bottom: 0;
    left: 0;
}
a{
    text-decoration: none;
}
admin.html
<html>
<head>
    <title>Taru's foodzone - Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>ADMINISTRATION TEAM</h1>

    <div class="admin-container">

        <div class="admin-card">
            <img src="c:\Users\acer\Documents\me.jpeg">
            <h2>TARUNICA M</h2>
            <p>CEO</p>
        </div>

        <div class="admin-card">
            <img src="c:\Users\acer\Documents\vijay.jpg">
            <h2>VIJAY</h2>
            <p>Marketing Manager</p>
        </div>

        <div class="admin-card">
            <img src="c:\Users\acer\Documents\dhanush.jpg">
            <h2>DHANUSH</h2>
            <p>Operations Manager</p>
        </div>

        <div class="admin-card">
            <img src="c:\Users\acer\Documents\keerthi suresh.jpg">
            <h2>KEERTHI SURESH</h2>
            <p>HR Manager</p>
        </div>

        <div class="admin-card">
            <img src="c:\Users\acer\Documents\dhuruv.jpg">
            <h2>DHRUV</h2>
            <p>Executive Chef</p>
        </div>

        <div class="admin-card">
            <img src="c:\Users\acer\Documents\new heroine.jpg">
            <h2>MAMITHA</h2>
            <p>Customer Service Manager</p>
        </div>

    </div>

    <footer>
        TARUNICA M-(26011940)
    </footer>

</body>
</html>
admin.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-image: url('../../../Documents/background.jpeg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: rgb(47, 121, 186);
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: paleturquoise;
    font-size: 70px;
    text-align: center;
    margin: 25px;
}

.admin-container {
    display: flex;
    justify-content: space-around;
    gap: 10px;
    margin: 80px 20px;
}

.admin-card {
    background-color: beige;
    width: 17%;
    padding: 20px;
    text-align: center;
    border-radius: 12px;
}

.admin-card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 50%;
}

.admin-card h2 {
    font-size: 21px;
    margin: 15px 0;
}

.admin-card p {
    font-size: 16px;
}

footer {
    background-color: gray;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0;
}
a{
    text-decoration: none;
}
contact.html
<html>
<head>
    <title>Taru's foodzone - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>CONTACT</h1>

    <div class="contact-details">

        <h2>Visit us at:</h2>

        <p>
            Taru's foodzone,<br>
            10, Anna nagar,<br>
            CA 10321<br>
            India
        </p>

        <h2>Phone:</h2>

        <p>+91 7358010740</p>

        <h2>Email ID:</h2>

        <p>tarunicamani2009@gmail.com</p>

    </div>

    <footer>
        TARUNICA M - (26017865)
    </footer>

</body>
</html>
contact.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-image: url('../../../Documents/background.jpeg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: rgb(61, 144, 217);
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: paleturquoise;
    font-size: 90px;
    margin: 20px;
}

.contact-details {
    color: white;
    margin: 50px 80px;
}

.contact-details h2 {
    font-size: 28px;
    margin-top: 45px;
    margin-bottom: 20px;
}

.contact-details p {
    font-size: 16px;
    line-height: 22px;
}

footer {
    background-color: gray;
    text-align: center;
    padding: 10px;
    margin-top: 40px;
}
a{
    text-decoration: none;
}

```

## OUTPUT:
![alt text](1.png)
![alt text](2.png)
![alt text](3.png)
![alt text](4.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
