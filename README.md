
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS AI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#07111f;color:#00eaff;
 font-family:Arial;text-align:center;padding:25px 15px;
}
h1{font-size:38px;text-shadow:0 0 18px #00eaff}
.circle{
 width:190px;height:190px;border:3px solid #00eaff;
 border-radius:50%;margin:35px auto;
 display:flex;align-items:center;justify-content:center;
 font-size:65px;box-shadow:0 0 30px #00eaff;
}
button{
 background:#00d9ff;color:#00111b;border:0;
 padding:15px 25px;margin:9px;border-radius:30px;
 font-size:17px;font-weight:bold;
}
#answer{
 margin:25px auto;padding:18px;max-width:500px;
 border:1px solid #00eaff;border-radius:12px;
 min-height:65px;color:white;
}
</style>
</head>
<body>
<h1>JARVIS AI</h1>
<p>YOUR PERSONAL VOICE ASSISTANT</p>
<div class="circle">🤖</div>
<button onclick="startJarvis()">🎤 START JARVIS</button>
<button onclick="stopJarvis()">⏹ STOP</button>
<div id="answer">Hello! I am Jarvis. How can I help you?</div>

<script>
const output=document.getElementById("answer");
const SpeechRecognition=window.SpeechRecognition||window.webkitSpeechRecognition;
let recognition;
let listening=false;

function speak(text){
 output.innerText=text;
 let speech=new SpeechSynthesisUtterance(text);
 speech.lang="hi-IN";
 speechSynthesis.cancel();
 speechSynthesis.speak(speech);
}

function startJarvis(){
 if(!SpeechRecognition){
 speak("Sorry, your browser does not support voice recognition.");
 return;
 }
 if(listening)return;
 recognition=new SpeechRecognition();
 recognition.lang="hi-IN";
 recognition.continuous=true;
 recognition.interimResults=false;

 recognition.onstart=()=>{listening=true;speak("Jarvis is listening.");};
 recognition.onend=()=>{listening=false;};
 recognition.onerror=()=>{listening=false;};
 recognition.onresult=(event)=>{
 let command=event.results[event.results.length-1][0].transcript.toLowerCase();
 output.innerText="You said: "+command;
 processCommand(command);
 };
 recognition.start();
}

function stopJarvis(){
 if(recognition)recognition.stop();
 listening=false;
 speechSynthesis.cancel();
 output.innerText="Jarvis stopped.";
}

function processCommand(command){
 if(command.includes("hello")||command.includes("नमस्ते")){
 speak("Hello sir! How can I help you?");
 }
 else if(command.includes("time")||command.includes("समय")){
 speak("The time is "+new Date().toLocaleTimeString());
 }
 else if(command.includes("date")||command.includes("तारीख")){
 speak("Today is "+new Date().toLocaleDateString());
 }
 else if(command.includes("youtube")){
 speak("Opening YouTube");
 window.open("https://www.youtube.com","_blank");
 }
 else if(command.includes("google")){
 speak("Opening Google");
 window.open("https://www.google.com","_blank");
 }
 else if(command.includes("whatsapp")){
 speak("Opening WhatsApp");
 window.open("https://web.whatsapp.com","_blank");
 }
 else if(command.includes("stop")){
 stopJarvis();
 }
 else{
 speak("Sorry sir, I do not understand this command yet.");
 }
}
</script>
</body>
</html>

