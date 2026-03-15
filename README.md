<!DOCTYPE html>
<html>
<head>
<title>Aman Website</title>

<style>

body{
font-family:Arial;
margin:0;
background:#f2f2f2;
}

header{
background:#222;
color:white;
text-align:center;
padding:20px;
}

nav{
background:#444;
text-align:center;
padding:10px;
}

nav a{
color:white;
margin:10px;
text-decoration:none;
font-size:18px;
}

section{
padding:20px;
text-align:center;
}

.gallery{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:10px;
padding:20px;
}

.gallery img{
width:100%;
border-radius:10px;
}

button{
padding:10px 20px;
font-size:16px;
background:green;
color:white;
border:none;
border-radius:5px;
}

</style>

</head>

<body>

<header>
<h1>Welcome to Aman Website</h1>
</header>

<nav>
<a href="#">Home</a>
<a href="#">About</a>
<a href="#">Contact</a>
</nav>

<section>
<h2>About Me</h2>
<p>Hello! My name is Aman. I am learning coding and website making.</p>
</section>

<section>

<h2>Photo Gallery</h2>

<div class="gallery">

<img src="https://picsum.photos/300?1">
<img src="https://picsum.photos/300?2">
<img src="https://picsum.photos/300?3">
<img src="https://picsum.photos/300?4">
<img src="https://picsum.photos/300?5">
<img src="https://picsum.photos/300?6">
<img src="https://picsum.photos/300?7">
<img src="https://picsum.photos/300?8">
<img src="https://picsum.photos/300?9">
<img src="https://picsum.photos/300?10">

</div>

</section>

<section>

<h2>Contact Me</h2>

<button onclick="contact()">Click to Contact</button>

<br><br>

<a href="https://instagram.com">My Instagram</a>

</section>

<script>

function contact(){
alert("Thank you for visiting Aman Website");
}

</script>

</body>
</html>
