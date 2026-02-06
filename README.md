# Happy-birthday-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday Kalpana ❤️</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #ff758c, #ff7eb3);
  text-align: center;
  color: white;
}

.container {
  padding: 20px;
}

h1 {
  margin-top: 20px;
}

.hearts button {
  font-size: 28px;
  padding: 12px 18px;
  margin: 10px;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  background: white;
  transition: 0.3s;
}

.hearts button:hover {
  transform: scale(1.2);
}

.card {
  display: none;
  margin-top: 20px;
  background: white;
  color: #333;
  padding: 15px;
  border-radius: 15px;
  width: 90%;
  max-width: 350px;
  margin-left: auto;
  margin-right: auto;
}

.card img {
  width: 100%;
  border-radius: 12px;
}

.line {
  margin-top: 10px;
  font-size: 17px;
}
</style>
</head>

<body>

<div class="container">

<h1>Happy Birthday Kalpana ❤️</h1>

<p>
Happy birthday, baby. I hope your special day is as special as you are to me,  
and as special as I am to you!  
<br><br>
Happy birthday to the one who owns my heart, even from afar.
</p>

<div class="hearts">
  <button onclick="showCard(1)">💖</button>
  <button onclick="showCard(2)">💗</button>
  <button onclick="showCard(3)">💘</button>
</div>

<!-- CARD 1 -->
<div id="card1" class="card">
  <img src="photo1.jpg">
  <div class="line">Your smile is my favorite view in the world</div>
</div>

<!-- CARD 2 -->
<div id="card2" class="card">
  <img src="photo2.jpg">
  <div class="line">Every moment with you feels like a beautiful dream</div>
</div>

<!-- CARD 3 -->
<div id="card3" class="card">
  <img src="photo3.jpg">
  <div class="line">
  I love you because you make even the simplest moments feel meaningful.  
  Your presence brings calm to my chaos, warmth to my heart, and a smile to my face without any effort.  
  I love you more than I imagined.
  </div>
</div>

</div>

<script>
function showCard(num) {
  document.getElementById("card1").style.display = "none";
  document.getElementById("card2").style.display = "none";
  document.getElementById("card3").style.display = "none";

  document.getElementById("card" + num).style.display = "block";
}
</script>

</body>
</html>
