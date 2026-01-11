# -<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy 15th Birthday Navya ❤️</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI', sans-serif;
}
body{
    background: linear-gradient(120deg,#ff758c,#ff7eb3);
    min-height:100vh;
    text-align:center;
    overflow-x:hidden;
    color:#fff;
}

/* Heading */
h1{
    font-size:3rem;
    margin-top:30px;
    text-shadow:0 5px 15px rgba(0,0,0,0.3);
}

/* Countdown */
#countdown{
    margin:20px auto;
    font-size:1.6rem;
    background:rgba(255,255,255,0.25);
    padding:15px 25px;
    border-radius:20px;
    display:inline-block;
}

/* Cake */
.cake{
    margin:40px auto;
    width:240px;
    height:200px;
    position:relative;
}
.layer{
    width:240px;
    height:65px;
    background:#ff4d6d;
    border-radius:18px;
    position:absolute;
}
.layer:nth-child(1){bottom:0;}
.layer:nth-child(2){bottom:60px;background:#ff758c;}
.layer:nth-child(3){bottom:120px;background:#ffb3c6;}

.candle{
    width:14px;
    height:45px;
    background:#fff;
    position:absolute;
    top:-40px;
    left:50%;
    transform:translateX(-50%);
}
.flame{
    width:18px;
    height:18px;
    background:orange;
    border-radius:50%;
    position:absolute;
    top:-18px;
    left:50%;
    transform:translateX(-50%);
    animation:flicker 0.6s infinite alternate;
}
@keyframes flicker{
    from{transform:translateX(-50%) scale(1);}
    to{transform:translateX(-50%) scale(1.3);}
}

/* Message */
.message{
    max-width:750px;
    margin:30px auto;
    background:rgba(255,255,255,0.18);
    padding:28px;
    border-radius:25px;
    font-size:1.2rem;
    line-height:1.8;
}

/* Button */
button{
    padding:14px 30px;
    border:none;
    border-radius:35px;
    background:#ff1744;
    color:white;
    font-size:1.1rem;
    cursor:pointer;
    margin-top:20px;
}
button:hover{
    background:#d50000;
}

/* Confetti */
.confetti{
    position:fixed;
    width:10px;
    height:10px;
    top:-10px;
    animation:fall linear infinite;
}
@keyframes fall{
    to{transform:translateY(110vh) rotate(360deg);}
}
</style>
</head>

<body>

<h1>🎉 Happy 15th Birthday Navya 🎂</h1>

<div id="countdown">Loading countdown...</div>

<!-- Cake -->
<div class="cake">
    <div class="layer"></div>
    <div class="layer"></div>
    <div class="layer"></div>
    <div class="candle">
        <div class="flame"></div>
    </div>
</div>

<!-- Message -->
<div class="message">
    💖 Dear Navya,<br><br>
    Today is not just your birthday, it’s the day the world became brighter.  
    You are turning **15**, and with every year, you become more beautiful, kind,  
    and special in ways words can’t explain.  
    <br><br>
    Your smile is my favorite view, your happiness is my biggest wish,  
    and your presence makes everything feel perfect.  
    <br><br>
    🌸 May this 15th birthday bring you endless joy, dreams come true,  
    and a life filled with love and success.  
    <br><br>
    💕 Happy Birthday Navya — always stay the amazing person you are. 💕
</div>

<button onclick="startCelebration()">🎆 Start Birthday Celebration 🎆</button>

<!-- Music -->
<audio id="music" loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" type="audio/mpeg">
</audio>

<script>
// 🎂 Birthday Countdown (14 January)
const birthday = new Date("January 14, 2026 00:00:00").getTime();

setInterval(()=>{
    const now = new Date().getTime();
    const diff = birthday - now;

    if(diff <= 0){
        document.getElementById("countdown").innerHTML =
        "🎉 Happy 15th Birthday Navya! 🎉";
        return;
    }

    const d = Math.floor(diff / (1000*60*60*24));
    const h = Math.floor((diff%(1000*60*60*24))/(1000*60*60));
    const m = Math.floor((diff%(1000*60*60))/(1000*60));
    const s = Math.floor((diff%(1000*60))/1000);

    document.getElementById("countdown").innerHTML =
    `⏳ ${d} Days ${h} Hours ${m} Minutes ${s} Seconds`;
},1000);

// 🎆 Celebration
function startCelebration(){
    document.getElementById("music").play();
    for(let i=0;i<150;i++){
        const conf = document.createElement("div");
        conf.className="confetti";
        conf.style.left=Math.random()*100+"vw";
        conf.style.background=`hsl(${Math.random()*360},100%,50%)`;
        conf.style.animationDuration=(Math.random()*3+2)+"s";
        document.body.appendChild(conf);

        setTimeout(()=>conf.remove(),5000);
    }
}
</script>

</body>
</html>
