# Kucing-
Pablo
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Kucing Ngikutin Omongan</title>
<style>
body{
    background:#87CEEB;
    text-align:center;
    font-family:Arial;
}
#cat{
    font-size:150px;
}
#bubble{
    display:inline-block;
    background:white;
    padding:15px;
    border-radius:15px;
    margin:20px;
    min-width:200px;
}
button{
    padding:10px 20px;
    font-size:18px;
}
</style>
</head>
<body>

<div id="bubble">Tekan tombol lalu bicara!</div>
<div id="cat">🐱</div>
<br>
<button onclick="startListening()">🎤 Mulai Bicara</button>

<script>
function startListening() {
    const SpeechRecognition =
        window.SpeechRecognition ||
        window.webkitSpeechRecognition;

    if (!SpeechRecognition) {
        alert("Browser tidak mendukung Speech Recognition.");
        return;
    }

    const recognition = new SpeechRecognition();
    recognition.lang = "id-ID";

    recognition.start();

    recognition.onresult = function(event) {
        const text = event.results[0][0].transcript;
        document.getElementById("bubble").innerText =
            "🐱: " + text;
    };
}
</script>

</body>
</html>
