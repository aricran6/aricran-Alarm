alarm.html


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARICRAN ALARM Z</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#07111f;color:#eaf4ff;
 font-family:Arial,sans-serif;
}
header{
 background:linear-gradient(120deg,#092d50,#075b79);
 padding:24px 16px;text-align:center;
 border-bottom:2px solid #13c9ed;
}
header h1{margin:0;color:#35dafa;letter-spacing:3px}
header p{color:#b9d9e8}
main{max-width:850px;margin:auto;padding:16px}
.card{
 background:#102238;border:1px solid #244661;
 border-radius:15px;padding:18px;margin:15px 0;
}
h2{color:#38d9f5;font-size:19px}
label{display:block;margin:12px 0 6px;color:#c7dbea}
input,select,textarea{
 width:100%;padding:12px;border-radius:8px;
 background:#071827;border:1px solid #3c627b;
 color:white;font-size:15px;
}
button{
 padding:12px 16px;border:0;border-radius:8px;
 background:#09a9d2;color:white;font-weight:bold;
 cursor:pointer;margin:5px 3px;
}
button:hover{background:#087da8}
button.secondary{background:#344e68}
button.danger{background:#b93848}
button:disabled{opacity:.5}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
#clock{font-size:35px;text-align:center;color:#40e2ff}
#status{text-align:center;color:#a8d8e9}
.subjects{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.subject{
 background:#091a2b;border:1px solid #31506b;
 padding:12px;border-radius:9px;
}
.subject input{width:auto}
#quiz{display:none;text-align:center}
#question{font-size:20px;line-height:1.5}
.option{
 display:block;width:100%;text-align:left;
 background:#1a3852;margin:9px 0;
}
#feedback{min-height:28px;font-weight:bold}
#progress{color:#48dafa}
.small{color:#a8c0d2;font-size:13px}
footer{text-align:center;color:#7995a9;padding:25px}
@media(max-width:500px){
 .grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header>
 <h1>ARICRAN ALARM Z</h1>
 <p>Wake Up. Think. Solve. Conquer.</p>
 <div id="clock">00:00:00</div>
 <div id="status">Your intelligence is your snooze button!</div>
</header>

<main>
<section class="card" id="setup">
 <h2>⏰ Set Your Smart Alarm</h2>
 <label>Alarm time</label>
 <input type="time" id="alarmTime">

 <div class="grid">
  <div>
   <label>Number of questions</label>
   <input type="number" id="number" value="5" min="1" max="30">
  </div>
  <div>
   <label>Difficulty</label>
   <select id="difficulty">
    <option>Easy</option>
    <option selected>Medium</option>
    <option>Hard</option>
    <option>Mixed</option>
   </select>
  </div>
 </div>

 <label>Choose your science subjects</label>
 <div class="subjects">
  <label class="subject"><input type="checkbox" value="Biology" checked> Biology</label>
  <label class="subject"><input type="checkbox" value="Chemistry" checked> Chemistry</label>
  <label class="subject"><input type="checkbox" value="Physics" checked> Physics</label>
  <label class="subject"><input type="checkbox" value="Mathematics"> Mathematics</label>
  <label class="subject"><input type="checkbox" value="Agriculture"> Agriculture</label>
  <label class="subject"><input type="checkbox" value="Computer Studies"> Computer Studies</label>
 </div>

 <button onclick="setAlarm()">ACTIVATE ALARM</button>
 <button class="secondary" onclick="testAlarm()">Test Sound</button>
 <button class="danger" onclick="cancelAlarm()">Cancel Alarm</button>
 <p id="alarmStatus" class="small">No alarm activated.</p>
</section>

<section class="card">
 <h2>🧠 My Personal Question Bank</h2>
 <p class="small">Add your own revision questions and answers.</p>

 <label>Subject</label>
 <select id="customSubject">
  <option>Biology</option><option>Chemistry</option>
  <option>Physics</option><option>Mathematics</option>
  <option>Agriculture</option><option>Computer Studies</option>
 </select>

 <label>Question</label>
 <textarea id="customQuestion" placeholder="Enter your question"></textarea>

 <div class="grid">
  <div><label>Option A</label><input id="a"></div>
  <div><label>Option B</label><input id="b"></div>
  <div><label>Option C</label><input id="c"></div>
  <div><label>Option D</label><input id="d"></div>
 </div>

 <label>Correct answer</label>
 <select id="correct">
  <option value="0">A</option><option value="1">B</option>
  <option value="2">C</option><option value="3">D</option>
 </select>

 <label>Explanation (optional)</label>
 <textarea id="explanation" placeholder="Explain the correct answer"></textarea>
 <button onclick="addQuestion()">SAVE MY QUESTION</button>
 <button class="secondary" onclick="showCustom()">VIEW MY QUESTIONS</button>
 <div id="customList"></div>
</section>

<section class="card">
 <h2>🏆 My Performance</h2>
 <div class="grid">
  <div><p class="small">Challenges completed</p><h2 id="completed">0</h2></div>
  <div><p class="small">Total correct answers</p><h2 id="totalScore">0</h2></div>
 </div>
 <p id="streak" class="small">Keep learning every day!</p>
</section>

<section class="card" id="quiz">
 <h2>⚡ WAKE-UP CHALLENGE</h2>
 <p id="progress"></p>
 <p id="subjectName" class="small"></p>
 <p id="question"></p>
 <div id="options"></div>
 <p id="feedback"></p>
 <p id="volume"></p>
 <button id="next" onclick="nextQuestion()" style="display:none">NEXT QUESTION</button>
</section>

</main>
<footer>ARICRAN ALARM Z © 2026 | Built for curious minds.</footer>

<script>
// SCIENCE QUESTION BANK
const bank=[
{subject:"Biology",difficulty:"Easy",q:"Which organelle is responsible for photosynthesis?",o:["Nucleus","Chloroplast","Mitochondrion","Ribosome"],a:1,e:"Chloroplasts contain chlorophyll for photosynthesis."},
{subject:"Biology",difficulty:"Easy",q:"What is the basic unit of life?",o:["Tissue","Organ","Cell","System"],a:2,e:"The cell is the basic structural and functional unit of life."},
{subject:"Biology",difficulty:"Medium",q:"Which blood cells transport oxygen?",o:["White cells","Red cells","Platelets","Plasma"],a:1,e:"Red blood cells contain haemoglobin."},
{subject:"Biology",difficulty:"Hard",q:"Which process produces genetically different gametes?",o:["Mitosis","Meiosis","Binary fission","Budding"],a:1,e:"Meiosis produces haploid cells and introduces genetic variation."},

{subject:"Chemistry",difficulty:"Easy",q:"What is the chemical formula of water?",o:["CO2","H2O","O2","NaCl"],a:1,e:"Water consists of two hydrogen atoms and one oxygen atom."},
{subject:"Chemistry",difficulty:"Easy",q:"What is the pH of a neutral solution at 25°C?",o:["0","7","10","14"],a:1,e:"A neutral solution has a pH of 7 at 25°C."},
{subject:"Chemistry",difficulty:"Medium",q:"Which gas is released when an acid reacts with a carbonate?",o:["Oxygen","Hydrogen","Carbon dioxide","Nitrogen"],a:2,e:"Acid-carbonate reactions release carbon dioxide."},
{subject:"Chemistry",difficulty:"Hard",q:"What is the oxidation number of oxygen in most compounds?",o:["+1","-1","-2","+2"],a:2,e:"Oxygen usually has an oxidation number of -2."},

{subject:"Physics",difficulty:"Easy",q:"What is the SI unit of force?",o:["Joule","Newton","Watt","Pascal"],a:1,e:"Force is measured in newtons."},
{subject:"Physics",difficulty:"Easy",q:"Which instrument measures electric current?",o:["Voltmeter","Ammeter","Barometer","Thermometer"],a:1,e:"An ammeter measures electric current."},
{subject:"Physics",difficulty:"Medium",q:"What is the speed of light in a vacuum approximately?",o:["3 x 10^8 m/s","300 m/s","1500 m/s","3 x 10^5 m/s"],a:0,e:"Light travels at approximately 3 x 10^8 metres per second."},
{subject:"Physics",difficulty:"Hard",q:"What happens to the resistance of a metallic conductor as temperature increases?",o:["It decreases","It increases","It stays zero","It disappears"],a:1,e:"The increased lattice vibrations cause greater resistance."},

{subject:"Mathematics",difficulty:"Easy",q:"What is 12 x 8?",o:["86","96","108","88"],a:1,e:"12 multiplied by 8 is 96."},
{subject:"Mathematics",difficulty:"Medium",q:"Solve: 2x + 6 = 16.",o:["3","4","5","6"],a:2,e:"Subtract 6 and divide by 2: x = 5."},
{subject:"Mathematics",difficulty:"Hard",q:"What is the derivative of x²?",o:["x","2x","2","x³"],a:1,e:"Using the power rule, the derivative is 2x."},

{subject:"Agriculture",difficulty:"Easy",q:"Which nutrient mainly promotes leafy vegetative growth?",o:["Nitrogen","Phosphorus","Potassium","Calcium"],a:0,e:"Nitrogen supports vegetative growth."},
{subject:"Agriculture",difficulty:"Medium",q:"Which farming practice reduces soil erosion on slopes?",o:["Overgrazing","Contour farming","Burning","Deforestation"],a:1,e:"Contour farming slows water runoff."},
{subject:"Agriculture",difficulty:"Hard",q:"What is crop rotation mainly used to help manage?",o:["Soil exhaustion and pests","Sunlight","Wind speed","Day length"],a:0,e:"Rotation can improve soil health and interrupt pest cycles."},

{subject:"Computer Studies",difficulty:"Easy",q:"What does CPU stand for?",o:["Central Processing Unit","Computer Power Utility","Control Program User","Central Print Unit"],a:0,e:"CPU means Central Processing Unit."},
{subject:"Computer Studies",difficulty:"Medium",q:"Which number system uses only 0 and 1?",o:["Decimal","Octal","Binary","Hexadecimal"],a:2,e:"Binary is a base-two number system."},
{subject:"Computer Studies",difficulty:"Hard",q:"Which HTML element creates a hyperlink?",o:["<p>","<a>","<h1>","<img>"],a:1,e:"The anchor element creates hyperlinks."}
];

// STORAGE
let custom=JSON.parse(localStorage.getItem("aricranQuestions")||"[]");
let stats=JSON.parse(localStorage.getItem("aricranStats")||'{"completed":0,"score":0}');
let alarm=null,active=false,questions=[],index=0,score=0,wrong=0;
let audio=null,osc=null,gain=null,alarmInterval=null;

function save(){
 localStorage.setItem("aricranQuestions",JSON.stringify(custom));
 localStorage.setItem("aricranStats",JSON.stringify(stats));
}

function updateStats(){
 document.getElementById("completed").textContent=stats.completed;
 document.getElementById("totalScore").textContent=stats.score;
}

function addQuestion(){
 const q=document.getElementById("customQuestion").value.trim();
 const opts=["a","b","c","d"].map(x=>document.getElementById(x).value.trim());
 if(!q||opts.some(x=>!x)){alert("Complete the question and all four options.");return;}
 custom.push({
  subject:document.getElementById("customSubject").value,
  difficulty:document.getElementById("difficulty").value==="Mixed"?"Medium":document.getElementById("difficulty").value,
  q,o:opts,a:Number(document.getElementById("correct").value),
  e:document.getElementById("explanation").value
 });
 save();
 alert("Your question has been saved!");
 document.getElementById("customQuestion").value="";
 ["a","b","c","d","explanation"].forEach(x=>document.getElementById(x).value="");
}

function showCustom(){
 const box=document.getElementById("customList");
 box.innerHTML="<h3>Your saved questions: "+custom.length+"</h3>";
 custom.forEach((q,i)=>{
  const p=document.createElement("p");
  p.textContent=(i+1)+". "+q.subject+": "+q.q;
  const b=document.createElement("button");
  b.textContent="Delete";
  b.className="danger";
  b.onclick=()=>{custom.splice(i,1);save();showCustom();};
  box.append(p,b);
 });
}

function setAlarm(){
 const t=document.getElementById("alarmTime").value;
 if(!t){alert("Please select an alarm time.");return;}
 const chosen=[...document.querySelectorAll(".subjects input:checked")].map(x=>x.value);
 if(!chosen.length){alert("Choose at least one subject.");return;}
 const now=new Date();
 const target=new Date();
 const [h,m]=t.split(":").map(Number);
 target.setHours(h,m,0,0);
 if(target<=now)target.setDate(target.getDate()+1);
 alarm=target.getTime();
 localStorage.setItem("aricranAlarm",String(alarm));
 localStorage.setItem("aricranSubjects",JSON.stringify(chosen));
 localStorage.setItem("aricranNumber",document.getElementById("number").value);
 localStorage.setItem("aricranDifficulty",document.getElementById("difficulty").value);
 document.getElementById("alarmStatus").textContent="Alarm set for "+target.toLocaleString();
}

function cancelAlarm(){
 alarm=null;active=false;
 localStorage.removeItem("aricranAlarm");
 stopSound();
 document.getElementById("alarmStatus").textContent="Alarm cancelled.";
 document.getElementById("quiz").style.display="none";
}

function startSound(){
 try{
  audio=audio||new (window.AudioContext||window.webkitAudioContext)();
  audio.resume();
  osc=audio.createOscillator();
  gain=audio.createGain();
  osc.type="square";osc.frequency.value=750;
  gain.gain.value=.15;
  osc.connect(gain);gain.connect(audio.destination);
  osc.start();
  let level=.15;
  alarmInterval=setInterval(()=>{
   level=Math.min(.95,level+.035);
   if(gain)gain.gain.setTargetAtTime(level,audio.currentTime,.1);
  },1500);
 }catch(e){alert("Sound unavailable. Please check your browser.");}
}

function stopSound(){
 if(alarmInterval)clearInterval(alarmInterval);
 alarmInterval=null;
 try{if(osc){osc.stop();osc.disconnect();}}catch(e){}
 osc=null;gain=null;
}

function testAlarm(){
 startSound();
 setTimeout(stopSound,3000);
}

function triggerAlarm(){
 if(active)return;
 active=true;
 wrong=0;score=0;index=0;
 startSound();
 prepareQuestions();
 document.getElementById("setup").style.display="none";
 document.getElementById("quiz").style.display="block";
 showQuestion();
}

function prepareQuestions(){
 const chosen=JSON.parse(localStorage.getItem("aricranSubjects")||"[]");
 const diff=localStorage.getItem("aricranDifficulty")||"Mixed";
 const count=Math.max(1,Math.min(30,Number(localStorage.getItem("aricranNumber"))||5));
 let pool=[...bank,...custom].filter(q=>
  chosen.includes(q.subject)&&
  (diff==="Mixed"||q.difficulty===diff)
 );
 pool.sort(()=>Math.random()-.5);
 questions=pool.slice(0,count);
 if(!questions.length){
  questions=[{subject:"General Science",q:"Which planet is known as the Red Planet?",o:["Earth","Mars","Venus","Jupiter"],a:1,e:"Mars is known as the Red Planet."}];
 }
}

function showQuestion(){
 const q=questions[index];
 document.getElementById("progress").textContent=
 "QUESTION "+(index+1)+" OF "+questions.length;
 document.getElementById("subjectName").textContent=
 q.subject+" | "+(q.difficulty||"General");
 document.getElementById("question").textContent=q.q;
 document.getElementById("feedback").textContent="";
 document.getElementById("next").style.display="none";
 document.getElementById("options").innerHTML="";
 document.getElementById("volume").textContent=
 "Wrong answers: "+wrong;
 q.o.forEach((option,i)=>{
  const b=document.createElement("button");
  b.className="option";
  b.textContent=String.fromCharCode(65+i)+". "+option;
  b.onclick=()=>checkAnswer(i);
  document.getElementById("options").appendChild(b);
 });
}

function checkAnswer(choice){
 const q=questions[index];
 const buttons=document.querySelectorAll(".option");
 buttons.forEach(b=>b.disabled=true);
 if(choice===q.a){
  score++;
  document.getElementById("feedback").textContent="✓ CORRECT! "+q.e;
  document.getElementById("feedback").style.color="#48ed9b";
  document.getElementById("next").style.display="inline-block";
 }else{
  wrong++;
  document.getElementById("feedback").textContent=
  "✗ WRONG! Try again. The alarm is getting louder!";
  document.getElementById("feedback").style.color="#ff6679";
  document.getElementById("volume").textContent=
  "Wrong answers: "+wrong+" | Sound level: "+Math.min(100,15+wrong*15)+"%";
  // Increase alarm volume
  if(gain&&audio){
   gain.gain.setTargetAtTime(
    Math.min(.95,.15+wrong*.12),audio.currentTime,.1
   );
  }
  setTimeout(()=>{
   buttons.forEach(b=>b.disabled=false);
   document.getElementById("feedback").textContent="Try again!";
  },900);
 }
}

function nextQuestion(){
 index++;
 if(index<questions.length){showQuestion();return;}
 finishChallenge();
}

function finishChallenge(){
 stopSound();
 active=false;
 stats.completed++;
 stats.score+=score;
 save();updateStats();
 document.getElementById("quiz").innerHTML=`
 <h2>🎉 CHALLENGE COMPLETED!</h2>
 <h1 style="color:#48ed9b">ARICRAN CHAMPION!</h1>
 <p>You answered ${score} out of ${questions.length} questions correctly.</p>
 <p>Total wrong attempts: ${wrong}</p>
 <button onclick="location.reload()">RETURN HOME</button>`;
 localStorage.removeItem("aricranAlarm");
 document.getElementById("setup").style.display="block";
}

// CLOCK AND ALARM MONITOR
function tick(){
 const now=new Date();
 document.getElementById("clock").textContent=
 now.toLocaleTimeString();
 if(alarm&&!active&&Date.now()>=alarm)triggerAlarm();
}
setInterval(tick,500);
tick();
updateStats();

// Restore alarm after page refresh
const savedAlarm=Number(localStorage.getItem("aricranAlarm"));
if(savedAlarm&&savedAlarm>Date.now()){
 alarm=savedAlarm;
 document.getElementById("alarmStatus").textContent=
 "Saved alarm restored: "+new Date(alarm).toLocaleString();
}else if(savedAlarm){
 localStorage.removeItem("aricranAlarm");
}
</script>
</body>
</html>

