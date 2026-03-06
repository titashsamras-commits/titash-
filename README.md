
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Café Delight</title>

<style>

body{
font-family: Arial, sans-serif;
margin:0;
background:#f8f8f8;
color:#333;
}

header{
background:#1e1e1e;
color:white;
padding:20px;
display:flex;
justify-content:space-between;
align-items:center;
}

header h1{
margin:0;
}

nav a{
color:white;
text-decoration:none;
margin:0 15px;
font-weight:bold;
}

nav a:hover{
color:#ffb347;
}

.hero{
height:500px;
background:url("https://images.unsplash.com/photo-1495474472287-4d71bcdd2085") center/cover no-repeat;
display:flex;
align-items:center;
justify-content:center;
color:white;
font-size:40px;
font-weight:bold;
text-shadow:2px 2px 8px black;
}

section{
padding:60px 10%;
text-align:center;
}

.menu-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
margin-top:40px;
}

.menu-card{
background:white;
border-radius:10px;
overflow:hidden;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
transition:0.3s;
}

.menu-card:hover{
transform:translateY(-5px);
}

.menu-card img{
width:100%;
height:180px;
object-fit:cover;
}

.menu-card h3{
margin:15px 0 5px;
}

.menu-card p{
padding-bottom:15px;
color:#666;
}

footer{
background:#1e1e1e;
color:white;
text-align:center;
padding:20px;
}

</style>
</head>

<body>

<header>
<h1>Café Delight</h1>
<nav>
<a href="#">Home</a>
<a href="#menu">Menu</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
</nav>
</header>

<div class="hero">
Fresh Coffee & Tasty Snacks
</div>

<section id="menu">

<h2>Our Menu</h2>

<div class="menu-grid">

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93">
<h3>Coffee</h3>
<p>Espresso • Cappuccino • Latte</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1571934811356-5cc061b6821f">
<h3>Tea</h3>
<p>Masala Tea • Green Tea • Lemon Tea</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d">
<h3>Momos</h3>
<p>Veg • Chicken • Fried</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1594007654729-407eedc4be65">
<h3>Pizza</h3>
<p>Cheese • Chicken • Veg</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1606755962773-d324e0a13086">
<h3>Crispy Chicken</h3>
<p>Spicy Crispy Chicken</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1605475128023-44d0e90bff0f">
<h3>Wraps</h3>
<p>Chicken Wrap • Veg Wrap</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1550547660-d9450f859349">
<h3>Fries</h3>
<p>French Fries • Peri Peri Fries</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092">
<h3>Nuggets</h3>
<p>Crispy Chicken Nuggets</p>
</div>

<div class="menu-card">
<img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb">
<h3>Dessert</h3>
<p>Cakes • Brownies • Ice Cream</p>
</div>

</div>

</section>

<section id="about">
<h2>About Our Café</h2>
<p>
Café Delight is a cozy place where friends and families come together
to enjoy fresh coffee, delicious snacks, and amazing desserts.
</p>
</section>


