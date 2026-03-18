<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Voice Assistant</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #111;
      color: #fff;
      padding-top: 100px;
    }
    button {
      padding: 15px 30px;
      font-size: 18px;
      border: none;
      border-radius: 10px;
      background: #00c3ff;
      color: #000;
      cursor: pointer;
    }
    #output {
      margin-top: 20px;
      font-size: 20px;
    }
  </style>
</head>
<body>

<h1>🎤 Smart Voice Assistant</h1>
<button onclick="startListening()">Start Listening</button>
<p id="output">Say something...</p>

<script>
  const output = document.getElementById("output");

  // Speech Recognition Setup
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
  const recognition = new SpeechRecognition();

  recognition.lang = "en-US";
  recognition.continuous = false;

  function startListening() {
    recognition.start();
    output.innerText = "Listening...";
  }

  recognition.onresult = function(event) {
    const transcript = event.results[0][0].transcript;
    output.innerText = "You said: " + transcript;
    handleCommand(transcript.toLowerCase());
  };

  recognition.onerror = function() {
    output.innerText = "Error occurred. Try again.";
  };

  // Text-to-Speech
  function speak(text) {
    const speech = new SpeechSynthesisUtterance(text);
    speech.lang = "en-US";
    window.speechSynthesis.speak(speech);
  }

  // Command Handler
  function handleCommand(command) {
    if (command.includes("hello")) {
      speak("Hello! How can I help you?");
    }
    else if (command.includes("time")) {
      const time = new Date().toLocaleTimeString();
      speak("The time is " + time);
    }
    else if (command.includes("date")) {
      const date = new Date().toDateString();
      speak("Today's date is " + date);
    }
    else if (command.includes("open google")) {
      speak("Opening Google");
      window.open("https://www.google.com", "_blank");
    }
    else {
      speak("Sorry, I didn't understand that.");
    }
  }
</script>

</body>
</html>
