<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>A Little Surprise</title>
  
  <!-- Import MediaPipe Hands & Camera Utils via CDN -->
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #fce4ec;
      color: #880e4f;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
      text-align: center;
    }

    /* Input Card Styles */
    .card {
      background: white;
      padding: 30px 40px;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      border: 2px solid #f8bbd0;
      max-width: 400px;
      width: 90%;
    }

    input[type="text"] {
      width: 80%;
      padding: 12px;
      margin: 15px 0;
      border: 2px solid #f48fb1;
      border-radius: 10px;
      font-size: 1rem;
      outline: none;
      text-align: center;
    }

    input[type="text"]:focus {
      border-color: #e91e63;
    }

    button {
      background-color: #e91e63;
      color: white;
      border: none;
      padding: 12px 25px;
      font-size: 1rem;
      border-radius: 10px;
      cursor: pointer;
      transition: background 0.3s;
    }

    button:hover {
      background-color: #c2185b;
    }

    /* Camera View Styles */
    #camera-section {
      display: none;
      flex-direction: column;
      align-items: center;
    }

    .video-container {
      position: relative;
      width: 320px;
      height: 240px;
      border-radius: 15px;
      overflow: hidden;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
      border: 4px solid #f48fb1;
      margin-top: 15px;
    }

    video {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transform: scaleX(-1); /* Mirror camera feed */
    }

    /* Quote Reveal Overlay */
    #quote-screen {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(255, 240, 245, 0.95);
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      box-sizing: border-box;
      animation: fadeIn 0.8s ease-in-out forwards;
    }

    .quote-box {
      background: white;
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 15px 35px rgba(233, 30, 99, 0.2);
      max-width: 500px;
      border: 2px solid #f8bbd0;
    }

    .quote-text {
      font-size: 1.6rem;
      font-style: italic;
      color: #ad1457;
      line-height: 1.5;
    }

    .heart-icon {
      font-size: 3rem;
      margin-bottom: 15px;
      animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.2); }
      100% { transform: scale(1); }
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: scale(0.9); }
      to { opacity: 1; transform: scale(1); }
    }
  </style>
</head>
<body>

  <!-- Step 1: Ask for Name -->
  <div id="name-section" class="card">
    <h2>Welcome! ✨</h2>
    <p>Before we begin, what is your name?</p>
    <input type="text" id="user-name" placeholder="Enter your name..." required />
    <br>
    <button onclick="startApp()">Continue</button>
  </div>

  <!-- Step 2: Show Camera Feed -->
  <div id="camera-section">
    <h1 id="greeting-title">Hi there!</h1>
    <p>Show a heart gesture 🫶 with both hands to unlock your message!</p>
    <div class="video-container">
      <video id="webcam" autoplay playsinline></video>
    </div>
  </div>

  <!-- Step 3: Reveal Personalized Quote -->
  <div id="quote-screen">
    <div class="quote-box">
      <div class="heart-icon">💖</div>
      <div class="quote-text" id="personalized-quote"></div>
    </div>
  </div>

  <script>
    let userName = "Friend";
    const videoElement = document.getElementById('webcam');
    const quoteScreen = document.getElementById('quote-screen');
    let detected = false;
    let cameraStarted = false;

    // Positive quote templates
    const quotes = [
      (name) => `${name}, you carry so much warmth and positivity into the world. Keep shining bright! ✨`,
      (name) => `${name}, never forget how capable and extraordinary you really are! 💖`,
      (name) => `The world is a much brighter place with you in it, ${name}! 🌟`
    ];

    function startApp() {
      const inputVal = document.getElementById('user-name').value.trim();
      if (inputVal) {
        userName = inputVal;
      }

      // Hide name card, show camera section
      document.getElementById('name-section').style.display = 'none';
      document.getElementById('camera-section').style.display = 'flex';
      document.getElementById('greeting-title').innerText = `Hi, ${userName}! 👋`;

      // Start webcam and MediaPipe
      initCamera();
    }

    function detectHeartSymbol(landmarks) {
      if (landmarks.length < 2) return false;

      const hand1 = landmarks[0];
      const hand2 = landmarks[1];

      const index1 = hand1[8];
      const index2 = hand2[8];
      const thumb1 = hand1[4];
      const thumb2 = hand2[4];

      const indexDist = Math.hypot(index1.x - index2.x, index1.y - index2.y);
      const thumbDist = Math.hypot(thumb1.x - thumb2.x, thumb1.y - thumb2.y);

      return indexDist < 0.15 && thumbDist < 0.15;
    }

    function onResults(results) {
      if (detected) return;

      if (results.multiHandLandmarks && results.multiHandLandmarks.length >= 2) {
        if (detectHeartSymbol(results.multiHandLandmarks)) {
          detected = true;

          // Select a random personalized quote
          const randomQuote = quotes[Math.floor(Math.random() * quotes.length)](userName);
          document.getElementById('personalized-quote').innerText = `"${randomQuote}"`;

          // Show quote overlay
          quoteScreen.style.display = 'flex';
        }
      }
    }

    function initCamera() {
      if (cameraStarted) return;
      cameraStarted = true;

      const hands = new Hands({
        locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
      });

      hands.setOptions({
        maxNumHands: 2,
        modelComplexity: 1,
        minDetectionConfidence: 0.6,
        minTrackingConfidence: 0.6
      });

      hands.onResults(onResults);

      const camera = new Camera(videoElement, {
        onFrame: async () => {
          await hands.send({ image: videoElement });
        },
        width: 640,
        height: 480
      });

      camera.start();
    }
  </script>
</body>
</html>
