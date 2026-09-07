<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Lomba Tingkat III Kwarcab Tapin Tahun 2026</title>

<style>
*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

body{
    font-family:Arial,Helvetica,sans-serif;
    min-height:100vh;
    background:
        radial-gradient(circle at top,#3b82f6 0%,transparent 35%),
        linear-gradient(135deg,#0f172a,#172554,#14532d);
    color:white;
    padding:20px;
}

.container{
    max-width:1450px;
    margin:auto;
}

/* HEADER */
.header{
    text-align:center;
    padding:25px 15px;
}

.logo{
    font-size:48px;
    margin-bottom:8px;
}

.header h1{
    font-size:38px;
    font-weight:900;
    letter-spacing:1px;
    text-transform:uppercase;
}

.header h2{
    font-size:22px;
    margin-top:8px;
    color:#fde68a;
}

.header p{
    margin-top:8px;
    color:#dbeafe;
}

/* CONTROL */
.control{
    background:rgba(255,255,255,.10);
    backdrop-filter:blur(12px);
    padding:22px;
    border-radius:20px;
    border:1px solid rgba(255,255,255,.15);
    margin-bottom:25px;
}

.control h3{
    margin-bottom:15px;
    font-size:20px;
}

.inputs{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:12px;
}

input{
    width:100%;
    padding:14px;
    border:none;
    border-radius:10px;
    outline:none;
    font-size:15px;
}

.buttons{
    margin-top:18px;
    display:flex;
    gap:10px;
    flex-wrap:wrap;
}

button{
    border:none;
    border-radius:10px;
    padding:13px 20px;
    font-weight:bold;
    cursor:pointer;
    transition:.2s;
}

button:hover{
    transform:translateY(-2px);
}

.btn-random{
    background:#facc15;
    color:#111827;
}

.btn-reset{
    background:#ef4444;
    color:white;
}

.btn-print{
    background:#22c55e;
    color:white;
}

.btn-full{
    background:#3b82f6;
    color:white;
}

/* STATUS */
.status{
    text-align:center;
    background:rgba(255,255,255,.08);
    border-radius:15px;
    padding:15px;
    margin-bottom:20px;
}

.status span{
    color:#fde68a;
    font-weight:bold;
}

/* BRACKET */
.bracket{
    display:grid;
    grid-template-columns:1.2fr 1fr 1fr;
    gap:25px;
    align-items:center;
}

.round{
    background:rgba(255,255,255,.08);
    border-radius:20px;
    padding:20px;
    min-height:580px;
    border:1px solid rgba(255,255,255,.1);
}

.round-title{
    text-align:center;
    font-size:22px;
    font-weight:bold;
    margin-bottom:25px;
    color:#fde68a;
}

/* MATCH */
.match{
    background:white;
    color:#111827;
    border-radius:15px;
    padding:12px;
    margin-bottom:28px;
    box-shadow:0 8px 25px rgba(0,0,0,.3);
}

.match-name{
    text-align:center;
    font-size:12px;
    font-weight:bold;
    color:#64748b;
    margin-bottom:8px;
    text-transform:uppercase;
}

.player{
    background:#f1f5f9;
    margin:5px 0;
    padding:12px;
    border-radius:9px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    cursor:pointer;
    font-weight:bold;
    transition:.2s;
}

.player:hover{
    background:#dbeafe;
}

.player.selected{
    background:#22c55e;
    color:white;
}

.player.waiting{
    color:#94a3b8;
    cursor:default;
}

.win{
    font-size:11px;
    opacity:.8;
}

/* CHAMPION */
.champion{
    margin-top:25px;
    background:linear-gradient(135deg,#facc15,#f59e0b);
    color:#111827;
    padding:25px;
    border-radius:20px;
    text-align:center;
    display:none;
    animation:pop .5s ease;
}

.champion .trophy{
    font-size:55px;
}

.champion h2{
    font-size:27px;
    margin:5px 0;
}

.champion-name{
    font-size:28px;
    font-weight:900;
}

/* FOOTER */
.footer{
    text-align:center;
    margin-top:25px;
    color:#cbd5e1;
    font-size:13px;
}

/* ANIMATION */
@keyframes pop{
    0%{
        transform:scale(.7);
        opacity:0;
    }
    100%{
        transform:scale(1);
        opacity:1;
    }
}

.shuffling{
    animation:shake .15s infinite;
}

@keyframes shake{
    0%{transform:translateX(-3px)}
    50%{transform:translateX(3px)}
    100%{transform:translateX(-3px)}
}

/* RESPONSIVE */
@media(max-width:1000px){

    .inputs{
        grid-template-columns:repeat(2,1fr);
    }

    .bracket{
        grid-template-columns:1fr;
    }

    .round{
        min-height:auto;
    }
}

@media(max-width:600px){

    body{
        padding:10px;
    }

    .header h1{
        font-size:25px;
    }

    .header h2{
        font-size:17px;
    }

    .inputs{
        grid-template-columns:1fr;
    }

    .buttons{
        flex-direction:column;
    }

    button{
        width:100%;
    }
}

/* PRINT */
@media print{

    body{
        background:white;
        color:black;
    }

    .control,
    .status,
    .footer,
    button{
        display:none !important;
    }

    .header h1,
    .header h2{
        color:black;
    }

    .bracket{
        grid-template-columns:1fr 1fr 1fr;
    }

    .round{
        background:white;
        border:1px solid #ccc;
    }

    .match{
        box-shadow:none;
        border:1px solid #ccc;
    }

}
</style>
</head>

<body>

<div class="container">

<!-- HEADER -->
<div class="header">

    <div class="logo">🏕️ 🏆</div>

    <h1>
        Lomba Tingkat III Kwarcab Tapin
    </h1>

    <h2>
        Tahun 2026
    </h2>

    <p>
        RANDOM TOURNAMENT • SISTEM GUGUR • 8 PEMAIN
    </p>

</div>


<!-- CONTROL -->
<div class="control">

    <h3>👥 DAFTAR PESERTA</h3>

    <div class="inputs">

        <input id="p1" placeholder="Peserta 1">
        <input id="p2" placeholder="Peserta 2">
        <input id="p3" placeholder="Peserta 3">
        <input id="p4" placeholder="Peserta 4">

        <input id="p5" placeholder="Peserta 5">
        <input id="p6" placeholder="Peserta 6">
        <input id="p7" placeholder="Peserta 7">
        <input id="p8" placeholder="Peserta 8">

    </div>

    <div class="buttons">

        <button class="btn-random" onclick="startTournament()">
            🎲 ACAK & MULAI
        </button>

        <button class="btn-reset" onclick="resetTournament()">
            🔄 RESET
        </button>

        <button class="btn-print" onclick="window.print()">
            🖨️ CETAK
        </button>

        <button class="btn-full" onclick="fullscreen()">
            ⛶ FULLSCREEN
        </button>

    </div>

</div>


<!-- STATUS -->
<div class="status">

    Status:
    <span id="status">
        Masukkan 8 peserta kemudian tekan ACAK & MULAI
    </span>

</div>


<!-- BRACKET -->
<div class="bracket">

    <!-- PEREMPAT FINAL -->
    <div class="round">

        <div class="round-title">
            ⚔️ PEREMPAT FINAL
        </div>

        <div class="match" id="qf1"></div>

        <div class="match" id="qf2"></div>

        <div class="match" id="qf3"></div>

        <div class="match" id="qf4"></div>

    </div>


    <!-- SEMIFINAL -->
    <div class="round">

        <div class="round-title">
            🔥 SEMIFINAL
        </div>

        <div class="match" id="sf1"></div>

        <div class="match" id="sf2"></div>

    </div>


    <!-- FINAL -->
    <div class="round">

        <div class="round-title">
            🏆 FINAL
        </div>

        <div class="match" id="final"></div>

        <div class="champion" id="champion">

            <div class="trophy">
                🏆
            </div>

            <h2>JUARA</h2>

            <div class="champion-name" id="championName">
            </div>

            <p style="margin-top:10px;">
                Lomba Tingkat III Kwarcab Tapin Tahun 2026
            </p>

        </div>

    </div>

</div>


<div class="footer">
    Lomba Tingkat III Kwartir Cabang Gerakan Pramuka Tapin • Tahun 2026
</div>

</div>


<script>

let players = [];

let qfWinners = [];

let sfWinners = [];


/* ======================================
   ACAK ARRAY
====================================== */

function shuffle(array){

    let result = [...array];

    for(let i=result.length-1;i>0;i--){

        let j=Math.floor(Math.random()*(i+1));

        [result[i],result[j]] =
        [result[j],result[i]];

    }

    return result;
}


/* ======================================
   MULAI TURNAMEN
====================================== */

function startTournament(){

    players=[];

    for(let i=1;i<=8;i++){

        let value=document
            .getElementById("p"+i)
            .value
            .trim();

        if(value===""){
            value="Peserta "+i;
        }

        players.push(value);
    }


    document.getElementById("status").innerHTML =
        "🎲 Mengacak peserta...";


    document.querySelector(".btn-random")
        .classList.add("shuffling");


    setTimeout(()=>{

        document.querySelector(".btn-random")
            .classList.remove("shuffling");

        players=shuffle(players);

        qfWinners=[];
        sfWinners=[];

        renderQuarterFinal();

        clear("sf1");
        clear("sf2");
        clear("final");

        document.getElementById("champion")
            .style.display="none";

        document.getElementById("status").innerHTML =
            "⚔️ Perempat Final siap dimainkan";

    },1000);

}


/* ======================================
   PEREMPAT FINAL
====================================== */

function renderQuarterFinal(){

    for(let i=0;i<4;i++){

        let p1=players[i*2];

        let p2=players[i*2+1];

        createMatch(
            "qf"+(i+1),
            "Pertandingan "+(i+1),
            p1,
            p2,
            function(winner){

                qfWinners[i]=winner;

                document.getElementById("status")
                    .innerHTML=
                    "🔥 Pemenang Perempat Final "+(i+1)+
                    ": <b>"+winner+"</b>";

                checkSemifinal();

            }
        );

    }

}


/* ======================================
   CEK SEMIFINAL
====================================== */

function checkSemifinal(){

    if(qfWinners.filter(Boolean).length===4){

        createMatch(
            "sf1",
            "Semifinal 1",
            qfWinners[0],
            qfWinners[1],
            function(winner){

                sfWinners[0]=winner;

                document.getElementById("status")
                    .innerHTML=
                    "🔥 Pemenang Semifinal 1: <b>"+
                    winner+
                    "</b>";

                checkFinal();

            }
        );


        createMatch(
            "sf2",
            "Semifinal 2",
            qfWinners[2],
            qfWinners[3],
            function(winner){

                sfWinners[1]=winner;

                document.getElementById("status")
                    .innerHTML=
                    "🔥 Pemenang Semifinal 2: <b>"+
                    winner+
                    "</b>";

                checkFinal();

            }
        );

    }

}


/* ======================================
   FINAL
====================================== */

function checkFinal(){

    if(
        sfWinners[0] &&
        sfWinners[1]
    ){

        createMatch(
            "final",
            "GRAND FINAL",
            sfWinners[0],
            sfWinners[1],
            function(winner){

                document.getElementById("championName")
                    .innerText=winner;

                document.getElementById("champion")
                    .style.display="block";

                document.getElementById("status")
                    .innerHTML=
                    "🏆 TURNAMEN SELESAI — JUARA: <b>"+
                    winner+
                    "</b>";

                window.scrollTo({
                    top:document.body.scrollHeight,
                    behavior:"smooth"
                });

            }
        );

    }

}


/* ======================================
   BUAT MATCH
====================================== */

function createMatch(
    id,
    title,
    player1,
    player2,
    callback
){

    const box=
        document.getElementById(id);

    box.innerHTML="";


    const titleDiv=
        document.createElement("div");

    titleDiv.className="match-name";

    titleDiv.innerText=title;

    box.appendChild(titleDiv);


    const p1=
        createPlayer(player1,callback);

    const p2=
        createPlayer(player2,callback);


    box.appendChild(p1);

    box.appendChild(p2);

}


/* ======================================
   PLAYER
====================================== */

function createPlayer(name,callback){

    const div=
        document.createElement("div");

    div.className="player";


    div.innerHTML=`
        <span>${name}</span>
        <span class="win">MENANG</span>
    `;


    div.onclick=function(){

        const parent=
            div.parentElement;

        parent
            .querySelectorAll(".player")
            .forEach(el=>{
                el.classList.remove("selected");
            });


        div.classList.add("selected");


        callback(name);

    };


    return div;

}


/* ======================================
   CLEAR
====================================== */

function clear(id){

    document.getElementById(id)
        .innerHTML="";

}


/* ======================================
   RESET
====================================== */

function resetTournament(){

    players=[];

    qfWinners=[];

    sfWinners=[];


    for(let i=1;i<=8;i++){

        document.getElementById("p"+i)
            .value="";

    }


    [
        "qf1",
        "qf2",
        "qf3",
        "qf4",
        "sf1",
        "sf2",
        "final"
    ].forEach(clear);


    document.getElementById("champion")
        .style.display="none";


    document.getElementById("status")
        .innerText=
        "Masukkan 8 peserta kemudian tekan ACAK & MULAI";

}


/* ======================================
   FULLSCREEN
====================================== */

function fullscreen(){

    if(!document.fullscreenElement){

        document.documentElement
            .requestFullscreen();

    }else{

        document.exitFullscreen();

    }

}

</script>

</body>
</html>
