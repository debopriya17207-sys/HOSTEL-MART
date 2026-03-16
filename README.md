<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Hostel Mart</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
}

body{
background:#f4f6f9;
}

/* HEADER */

header{
background:#2c7be5;
color:white;
padding:20px;
text-align:center;
}

header h1{
font-size:32px;
}

/* MAIN LAYOUT */

.main-container{
display:flex;
height:calc(100vh - 90px);
}

/* LEFT CONTENT */

.content{
flex:1;
padding:30px;
overflow-y:auto;
}

/* CART PANEL */

.cart-panel{
width:300px;
background:white;
border-left:3px solid #2c7be5;
padding:20px;
box-shadow:-3px 0 8px rgba(0,0,0,0.1);
}

.cart-panel h2{
margin-bottom:10px;
}

/* LOGIN */

.login-box{
max-width:400px;
background:white;
padding:30px;
border-radius:8px;
box-shadow:0 4px 10px rgba(0,0,0,0.1);
}

.login-box input{
width:100%;
padding:10px;
margin-top:10px;
margin-bottom:15px;
border:1px solid #ccc;
border-radius:5px;
}

button{
background:#2c7be5;
color:white;
border:none;
padding:10px 15px;
border-radius:5px;
cursor:pointer;
}

button:hover{
background:#1f5fb8;
}

/* PRODUCTS */

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
margin-top:20px;
}

.product-card{
background:white;
padding:20px;
border-radius:8px;
box-shadow:0 3px 8px rgba(0,0,0,0.1);
text-align:center;
}

.product-card h3{
margin-bottom:10px;
}

.product-card p{
margin-bottom:10px;
font-weight:bold;
}

.checkout-btn{
margin-top:20px;
width:100%;
font-size:16px;
}

</style>
</head>

<body>

<header>
<h1>Hostel Mart</h1>
<p>Order essentials from your hostel store</p>
</header>

<div class="main-container">

<!-- LEFT CONTENT -->
<div class="content">

<!-- LOGIN -->
<div id="loginSection" class="login-box">
<h2>Login</h2>

<input type="text" placeholder="Enter Hostel ID" id="user">
<input type="password" placeholder="Password">

<button onclick="login()">Login</button>

</div>

<!-- STORE -->
<div id="storeSection" style="display:none">

<h2>Browse Products</h2>

<div class="products">

<div class="product-card">
<h3>Maggi</h3>
<p>₹20</p>
<button onclick="addToCart('Maggi',20)">Add to Cart</button>
</div>

<div class="product-card">
<h3>Chips</h3>
<p>₹30</p>
<button onclick="addToCart('Chips',30)">Add to Cart</button>
</div>

<div class="product-card">
<h3>Notebook</h3>
<p>₹50</p>
<button onclick="addToCart('Notebook',50)">Add to Cart</button>
</div>

<div class="product-card">
<h3>Toothpaste</h3>
<p>₹90</p>
<button onclick="addToCart('Toothpaste',90)">Add to Cart</button>
</div>

</div>

<button class="checkout-btn" onclick="checkout()">Proceed to Checkout</button>

</div>

</div>

<!-- RIGHT CART -->
<div class="cart-panel">

<h2>Cart</h2>

<ul id="cartItems"></ul>

<h3 id="total">Total: ₹0</h3>

</div>

</div>

<script>

let cart=[]
let total=0

function login(){

document.getElementById("loginSection").style.display="none"
document.getElementById("storeSection").style.display="block"

}

function addToCart(item,price){

cart.push({item,price})
total+=price
updateCart()

}

function updateCart(){

let cartList=document.getElementById("cartItems")
cartList.innerHTML=""

cart.forEach(product=>{

let li=document.createElement("li")
li.textContent=product.item+" - ₹"+product.price
cartList.appendChild(li)

})

document.getElementById("total").textContent="Total: ₹"+total

}

function checkout(){

alert("Order Confirmed! Your items will be delivered to your hostel room.")

cart=[]
total=0
updateCart()

}

</script>

</body>
</html>
