# vennilatheivandran-1993
Valentine's day 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>My Quiz Website</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Google AdSense (add your code later) -->
<!--
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
-->

<style>
body{
font-family: Arial, sans-serif;
background: linear-gradient(to right,#ff758c,#ff7eb3);
padding:20px;
}
.container{
background:#fff;
max-width:450px;
margin:auto;
padding:20px;
border-radius:12px;
text-align:center;
}
button{
width:100%;
padding:10px;
margin:6px 0;
border:none;
border-radius:6px;
background:#ff4d6d;
color:#fff;
font-size:16px;
cursor:pointer;
}
button:hover{background:#e63950;}
#timer{font-weight:bold;color:red;}
</style>
</head>

<body>

<div class="container" id="home">
<h2>Select Quiz</h2>
<button onclick="startQuiz('valentine')">❤️ Valentine Quiz</button>
<button onclick="startQuiz('kids')">🧒 Kids Quiz</button>
<button onclick="startQuiz('gk')">🌍 General Knowledge</button>
</div>

<div class="container" id="quiz" style="display:none;">
<h3 id="timer">Time: 10</h3>
<p id="question"></p>
<div id="answers"></div>
</div>

<div class="container" id="result" style="display:none;">
<h2>Quiz Finished 🎉</h2>
<p id="finalScore"></p>
<button onclick="location.reload()">Play Again</button>
</div>

<script>
let quizData = {
valentine:[
{q:"Love day is?", a:["Feb 14","Jan 1","Dec 25"], c:0},
{q:"Heart symbol means?", a:["Friendship","Love","Anger"], c:1}
],
kids:[
{q:"How many legs does a dog have?", a:["2","4","6"], c:1},
{q:"Color of banana?", a:["Red","Yellow","Blue"], c:1}
],
gk:[
{q:"Capital of India?", a:["Delhi","Chennai","Mumbai"], c:0},
{q:"Sun rises in?", a:["West","East","North"], c:1}
]
};

let quiz=[], index=0, score=0, time=10, timer;

function startQuiz(type){
quiz = quizData[type];
document.getElementById("home").style.display="none";
document.getElementById("quiz").style.display="block";
loadQuestion();
startTimer();
}

function loadQuestion(){
document.getElementById("question").innerText = quiz[index].q;
let ansDiv = document.getElementById("answers");
ansDiv.innerHTML="";
quiz[index].a.forEach((ans,i)=>{
let btn=document.createElement("button");
btn.innerText=ans;
btn.onclick=()=>checkAnswer(i);
ansDiv.appendChild(btn);
});
}

function checkAnswer(i){
if(i===quiz[index].c) score++;
nextQuestion();
}

function nextQuestion(){
index++;
resetTimer();
if(index<quiz.length){
loadQuestion();
}else{
showResult();
}
}

function startTimer(){
timer=setInterval(()=>{
time--;
document.getElementById("timer").innerText="Time: "+time;
if(time===0) nextQuestion();
},1000);
}

function resetTimer(){
clearInterval(timer);
time=10;
startTimer();
}

function showResult(){
clearInterval(timer);
document.getElementById("quiz").style.display="none";
document.getElementById("result").style.display="block";
document.getElementById("finalScore").innerText="Your Score: "+score+"/"+quiz.length;
}
</script>

</body>
</html>
