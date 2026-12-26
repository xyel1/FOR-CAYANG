
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Three Months With You ♡</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500&family=Playfair+Display:ital,wght@0,400;0,500;1,400&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #fffaf7;
    color: #66534f;
    font-family: 'DM Sans', sans-serif;
    text-align: center;
    overflow-x: hidden;
}

.container {
    max-width: 600px;
    margin: auto;
    padding: 75px 25px;
}

.tag {
    font-size: 11px;
    letter-spacing: 3px;
    color: #c49b96;
    text-transform: uppercase;
    margin-bottom: 25px;
}

h1, h2 {
    font-family: 'Playfair Display', serif;
    font-weight: 400;
}

h1 {
    font-size: 45px;
    color: #a97979;
    line-height: 1.3;
}

h1 span {
    font-style: italic;
}

.subtitle {
    margin-top: 18px;
    font-size: 14px;
    line-height: 2;
    color: #a9958e;
}

.heart {
    font-size: 30px;
    color: #d69d9b;
    margin: 30px 0;
}

.divider {
    width: 45px;
    height: 1px;
    background: #e6c9c2;
    margin: 35px auto;
}

.section {
    margin-top: 75px;
}

h2 {
    font-size: 29px;
    color: #a97979;
    margin-bottom: 18px;
}

.message {
    font-size: 14px;
    line-height: 2.1;
    color: #88766f;
}

.anniversary {
    background: #fff1ed;
    border-radius: 20px;
    padding: 35px 20px;
    margin-top: 45px;
}

.anniversary .number {
    font-family: 'Playfair Display', serif;
    font-size: 55px;
    color: #bd8989;
}

.anniversary p {
    font-size: 12px;
    letter-spacing: 2px;
    color: #b58d87;
}

button {
    background: #eac9c3;
    color: #805e59;
    border: none;
    border-radius: 30px;
    padding: 13px 27px;
    margin-top: 25px;
    font-family: 'DM Sans', sans-serif;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #dfb3ac;
    transform: translateY(-2px);
}

#letter {
    display: none;
    background: #fff1ed;
    border-radius: 15px;
    padding: 25px;
    margin-top: 25px;
    font-size: 14px;
    line-height: 2;
    animation: fade 1s ease;
}

.photo {
    background: white;
    padding: 12px 12px 35px;
    box-shadow: 0 5px 20px #d8c5bd55;
    transform: rotate(-2deg);
    max-width: 260px;
    margin: 30px auto;
}

.photo img {
    width: 100%;
    height: 230px;
    object-fit: cover;
}

.photo p {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    margin-top: 12px;
    color: #a97979;
}

.little-note {
    background: #fff5f1;
    padding: 20px;
    border-radius: 15px;
    margin-top: 15px;
    font-size: 14px;
    line-height: 2;
}

footer {
    margin-top: 90px;
    color: #c09b95;
    font-size: 11px;
    letter-spacing: 2px;
}

.floating {
    position: fixed;
    bottom: -20px;
    color: #e8b8b2;
    animation: float 6s linear infinite;
    pointer-events: none;
}

@keyframes float {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

@keyframes fade {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}

@media(max-width:480px) {
    h1 { font-size: 37px; }
}
</style>
</head>

<body>

<div class="container">

    <p class="tag">a tiny website for my favourite person</p>

    <h1>Three months<br><span>with you ♡</span></h1>

    <p class="subtitle">
        90 days of little moments,<br>
        countless smiles and a whole lot of love.
    </p>

    <div class="heart">♡</div>

    <div class="divider"></div>

    <div class="anniversary">
        <p>HAPPY 3 MONTHS OF US</p>
        <div class="number">03</div>
        <p>MONTHS TOGETHER ♡</p>
    </div>

    <div class="section">
        <h2>My favourite human</h2>

        <p class="message">
            I don't know how to explain it,<br>
            but having you in my life makes<br>
            ordinary days feel a little more special.<br><br>

            Thank you for the calls, the laughs,<br>
            the silly conversations and every<br>
            little thing you do.
        </p>
    </div>


        <p class="message">
            A little collection of moments<br>
            I wish I could keep forever.
        </p>
    </div>

    <div class="section">
        <h2>A little note for you</h2>

        <p class="message">
            I wrote something just for you...
        </p>

        <button onclick="openLetter()">
            Open your letter 💌
        </button>

        <div id="letter">
            HAII SAYANGGGG,<br><br>

            Happy three months, love! ♡<br><br>

            Hehe makasihhh yaa udahh selalu ada buat sy,
            udah layan sy dengan baikk dan sabarrr,
            sy harapp kedepannyaa kitaa teruss bersama yaaa.<br><br>

            I hope we get to make more memories,
            laugh at silly things and grow together.
            I may not be perfect, but I hope you
            always feel loved by me.<br><br>

            Here's to our little story.
            One month at a time. ♡<br><br>

            With love, always.
        </div>
    </div>

    <div class="section">
        <div class="little-note">
            <p>♡ a tiny reminder ♡</p>
            You're my favourite notification,
            favourite hello and favourite person.
        </div>
    </div>

    <footer>
        MADE WITH LOVE, JUST FOR YOU ♡
        <p style="margin-top:12px;">3 MONTHS DOWN, MORE TO GO.</p>
    </footer>

</div>

<script>
function openLetter() {
    const letter = document.getElementById("letter");

    if (letter.style.display === "block") {
        letter.style.display = "none";
    } else {
        letter.style.display = "block";
    }
}

// Floating hearts
function createHeart() {
    const heart = document.createElement("div");

    heart.className = "floating";
    heart.innerHTML = "♡";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (12 + Math.random() * 15) + "px";
    heart.style.animationDuration = (4 + Math.random() * 4) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 8000);
}

setInterval(createHeart, 1000);
</script>

</body>
</html>
