
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Anniversary</title>
<style>
body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #fde2e4, #f9c5d1);
    font-family: 'Segoe UI', sans-serif;
}

.envelope-container {
    position: relative;
    width: 320px;
    height: 220px;
    cursor: pointer;
}

.envelope {
    position: absolute;
    width: 100%;
    height: 100%;
    background: #c9184a;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 15px 30px rgba(0,0,0,0.3);
}

.flap {
    position: absolute;
    width: 0;
    height: 0;
    border-left: 160px solid transparent;
    border-right: 160px solid transparent;
    border-top: 110px solid #ff4d6d;
    top: 0;
    left: 0;
    transform-origin: top;
    transition: transform 1s;
    z-index: 3;
}

.card {
    position: absolute;
    width: 90%;
    height: 85%;
    background: #fff;
    top: 10%;
    left: 5%;
    border-radius: 12px;
    text-align: center;
    padding: 20px;
    box-sizing: border-box;
    transform: translateY(100%);
    transition: transform 1s;
    z-index: 2;
}

.card h1 {
    color: #c9184a;
    margin-bottom: 5px;
}

.card h2 {
    font-size: 18px;
    margin-bottom: 10px;
}

.card p {
    font-size: 14px;
    color: #555;
    line-height: 1.6;
}

.heart {
    color: red;
    font-size: 20px;
}

.open .flap {
    transform: rotateX(180deg);
}

.open .card {
    transform: translateY(0);
}

.tap {
    position: absolute;
    bottom: -35px;
    width: 100%;
    text-align: center;
    color: #7a0a23;
    font-weight: bold;
}
</style>
</head>

<body>

<div class="envelope-container" onclick="openEnvelope()">
    <div class="envelope">
        <div class="flap"></div>

        <div class="card">
            <h1>Happy Anniversary</h1>
            <h2>Dear Chacha & Chachi ❤️</h2>

            <p>
                Wishing you both a lifetime filled with love,
                laughter, and beautiful memories.
                Your bond is truly inspiring and timeless.
            </p>

            <p class="heart">💐❤️💐</p>

            <p><strong>With Love & Best Wishes</strong></p>
        </div>
    </div>

    <div class="tap">Tap to Open ✉️</div>
</div>

<script>
function openEnvelope() {
    document.querySelector('.envelope-container').classList.toggle('open');
}
</script>

</body>
</html>
