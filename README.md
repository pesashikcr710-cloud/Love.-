# Love.-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Raidha Sherin ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    height: 100vh;
    background: linear-gradient(135deg, #ff5f9e, #ffc371);
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Poppins', sans-serif;
    color: white;
}

.card {
    background: rgba(0,0,0,0.35);
    padding: 30px 20px;
    border-radius: 20px;
    width: 90%;
    max-width: 420px;
    text-align: center;
    box-shadow: 0 15px 40px rgba(0,0,0,0.4);
}

h1 {
    font-family: 'Great Vibes', cursive;
    font-size: 42px;
}

p {
    font-size: 18px;
    line-height: 1.6;
}

.heart {
    font-size: 48px;
    margin: 15px 0;
    animation: beat 1s infinite;
}

@keyframes beat {
    0% { transform: scale(1); }
    50% { transform: scale(1.2); }
    100% { transform: scale(1); }
}

.buttons {
    margin-top: 30px;
    height: 120px;
    position: relative;
}

button {
    padding: 12px 25px;
    font-size: 18px;
    border-radius: 30px;
    border: none;
    cursor: pointer;
    position: absolute;
}

.yes {
    background: #ff2e63;
    color: white;
    left: 50%;
    transform: translateX(-50%);
}

.no {
    background: #555;
    color: white;
    top: 60px;
    left: 50%;
    transform: translateX(-50%);
    transition: 0.2s;
}
</style>
</head>

<body>

<div class="card">
    <h1>Raidha Sherin</h1>
    <div class="heart">❤️</div>

    <p>
        You make my world brighter,<br>
        my heart calmer,<br>
        and my life more beautiful.
    </p>

    <p>
        Raidha Sherin,<br>
        will you be my forever?
    </p>

    <div class="buttons">
        <button class="yes" onclick="yesClicked()">Yes 💖</button>
        <button class="no" id="noBtn">No 😢</button>
    </div>
</div>

<script>
const noBtn = document.getElementById("noBtn");
let warned = false;

noBtn.addEventListener("click", noClicked);
noBtn.addEventListener("touchstart", noClicked);

function noClicked() {
    if (!warned) {
        alert("Are you sure? 🥺💔");
        warned = true;
    }
    moveNoButton();
}

function moveNoButton() {
    const x = Math.random() * 200 - 100;
    const y = Math.random() * 80 - 40;
    noBtn.style.transform = `translate(${x}px, ${y}px)`;
}

function yesClicked() {
    const message = encodeURIComponent(
        "She said YES ❤️💍\nBest moment of my life!"
    );

    document.body.innerHTML = `
        <div style="
            height:100vh;
            display:flex;
            justify-content:center;
            align-items:center;
            flex-direction:column;
            background:linear-gradient(135deg,#ff0844,#ffb199);
            color:white;
            font-family:'Poppins',sans-serif;
            text-align:center;">
            
            <h1 style="font-family:'Great Vibes',cursive;font-size:50px;">
                She said YES ❤️
            </h1>

            <p style="font-size:20px;">
                Best moment of my life 💍
            </p>

            <a href="https://wa.me/?text=${message}"
               target="_blank"
               style="
                margin-top:20px;
                background:#25D366;
                color:white;
                padding:12px 25px;
                border-radius:30px;
                text-decoration:none;
                font-size:18px;">
                Share on WhatsApp 📲
            </a>
        </div>
    `;
}
</script>

</body>
</html>
