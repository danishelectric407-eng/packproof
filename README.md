<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PackProof - Order Packaging Recorder</title>
  <!-- Barcode Scanner & OCR Libraries -->
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <style>
    * { box-sizing: border-box; font-family: Arial, sans-serif; }
    body { margin: 0; padding: 12px; background: #f4f6f9; color: #222; }
    h2 { margin: 0 0 10px; font-size: 18px; text-align: center; color: #1a237e; }
    
    /* 1. Top Search Bar */
    .search-box { width: 100%; padding: 10px 12px; border: 1px solid #ccc; border-radius: 8px; font-size: 14px; margin-bottom: 12px; background: #fff; }
    
    /* 2. Platform Icons */
    .platforms { display: flex; gap: 8px; margin-bottom: 12px; }
    .plat-btn { flex: 1; padding: 10px 5px; border: 2px solid #ddd; border-radius: 8px; background: #fff; font-weight: bold; cursor: pointer; text-align: center; font-size: 13px; }
    .plat-btn.active.amazon { border-color: #ff9900; background: #fff8eb; color: #e47911; }
    .plat-btn.active.flipkart { border-color: #2874f0; background: #eef4ff; color: #2874f0; }
    .plat-btn.active.meesho { border-color: #f43397; background: #fff0f7; color: #f43397; }

    /* 3. Scanner & Auto-Fill Section */
    .card { background: #fff; padding: 12px; border-radius: 10px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); margin-bottom: 12px; }
    .scan-btn { width: 100%; padding: 12px; background: #1a73e8; color: #fff; border: none; border-radius: 8px; font-size: 15px; font-weight: bold; cursor: pointer; margin-bottom: 8px; }
    #reader { width: 100%; display: none; margin-bottom: 10px; border-radius: 8px; overflow: hidden; }
    
    .form-group { margin-bottom: 8px; }
    .form-group label { display: block; font-size: 12px; font-weight: bold; color: #555; margin-bottom: 3px; }
    .form-group input, .form-group textarea { width: 100%; padding: 8px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; }
    
    /* 4. Video Recorder with Live Stamp */
    .video-wrap { position: relative; width: 100%; background: #000; border-radius: 8px; overflow: hidden; }
    video { width: 100%; display: block; max-height: 280px; object-fit: cover; }
    .overlay-stamp { position: absolute; top: 8px; left: 8px; background: rgba(0,0,0,0.65); color: #fff; padding: 6px 8px; font-size: 11px; border-radius: 4px; line-height: 1.4; pointer-events: none; }
    
    .rec-controls { display: flex; gap: 8px; margin-top: 10px; }
    .btn-rec { flex: 1; padding: 12px; background: #d93025; color: #fff; border: none; border-radius: 8px; font-weight: bold; font-size: 14px; cursor: pointer; }
    .btn-stop { flex: 1; padding: 12px; background: #188038; color: #fff; border: none; border-radius: 8px; font-weight: bold; font-size: 14px; cursor: pointer; display: none; }

    /* Saved Videos List */
    .log-item { padding: 8px; border-bottom: 1px solid #eee; font-size: 13px; display: flex; justify-content: space-between; align-items: center; }
    .badge { padding: 2px 6px; border-radius: 4px; font-size: 11px; font-weight: bold; color: #fff; }
  </style>
</head>
<body>

  <h2>📦 PackProof - Return Claim Video</h2>

  <!-- Top Search Bar -->
  <input type="text" id="searchInput" class="search-box" placeholder="🔍 Search Order ID, AWB, ya Customer Name..." onkeyup="filterLogs()" />

  <!-- Platform Selection Icons -->
  <div class="platforms">
    <button class="plat-btn active amazon" onclick="selectPlatform('Amazon', this)">🟠 Amazon</button>
    <button class="plat-btn flipkart" onclick="selectPlatform('Flipkart', this)">🔵 Flipkart</button>
    <button class="plat-btn meesho" onclick="selectPlatform('Meesho', this)">🟣 Meesho</button>
  </div>

  <!-- Scanner & Auto-Fill Form -->
  <div class="card">
    <button class="scan-btn" onclick="startScanner()">📷 Scan Label (Auto-Fill Details)</button>
    <div id="reader"></div>
    <p id="scanStatus" style="font-size:12px; color:#188038; margin:0 0 8px; display:none;"></p>

    <div class="form-group">
      <label>Order ID</label>
      <input type="text" id="orderId" placeholder="Scan ya type karein" oninput="updateOverlay()" />
    </div>
    <div class="form-group">
      <label>AWB / Tracking Number</label>
      <input type="text" id="awbNumber" placeholder="Barcode scan se auto-fill hoga" oninput="updateOverlay()" />
    </div>
    <div class="form-group">
      <label>Customer Name</label>
      <input type="text" id="custName" placeholder="Customer ka naam" oninput="updateOverlay()" />
    </div>
    <div class="form-group">
      <label>Customer Address</label>
      <textarea id="custAddress" rows="2" placeholder="Customer ka address"></textarea>
    </div>
  </div>

  <!-- Video Recording Section -->
  <div class="card">
    <div class="video-wrap">
      <video id="preview" autoplay muted playsinline></video>
      <canvas id="recordCanvas" style="display:none;"></canvas>
      <div class="overlay-stamp" id="liveOverlay">
        Platform: Amazon<br>
        Order ID: - | AWB: -<br>
        Customer: -<br>
        Time: --
      </div>
    </div>

    <div class="rec-controls">
      <button class="btn-rec" id="startRecBtn" onclick="startRecording()">🔴 Start Packaging Video</button>
      <button class="btn-stop" id="stopRecBtn" onclick="stopRecording()">⏹️ Stop & Save Proof</button>
    </div>
  </div>

  <!-- Saved Proof History -->
  <div class="card">
    <h3 style="margin:0 0 8px; font-size:15px;">Saved Video Proofs</h3>
    <div id="logList"></div>
  </div>

<script>
  let selectedPlatform = "Amazon";
  let html5QrCode;
  let mediaRecorder;
  let recordedChunks = [];
  let videoStream;
  let canvasInterval;

  // Initialize Camera for Packaging Video
  async function initCamera() {
    try {
      videoStream = await navigator.mediaDevices.getUserMedia({
        video: { facingMode: "environment" },
        audio: true
      });
      document.getElementById("preview").srcObject = videoStream;
    } catch (err) {
      alert("Camera permission allow karein: " + err.message);
    }
  }
  initCamera();

  // Select Platform
  function selectPlatform(platform, btn) {
    selectedPlatform = platform;
    document.querySelectorAll(".plat-btn").forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    updateOverlay();
  }

  // Update Live Overlay Text
  function updateOverlay() {
    const oid = document.getElementById("orderId").value || "-";
    const awb = document.getElementById("awbNumber").value || "-";
    const name = document.getElementById("custName").value || "-";
    const now = new Date().toLocaleString("en-IN");
    document.getElementById("liveOverlay").innerHTML = 
      `Platform: <b>${selectedPlatform}</b><br>` +
      `Order: ${oid} | AWB: ${awb}<br>` +
      `Customer: ${name}<br>` +
      `Time: ${now}`;
  }
  setInterval(updateOverlay, 1000);

  // Barcode & OCR Scanner
  function startScanner() {
    const readerDiv = document.getElementById("reader");
    const statusText = document.getElementById("scanStatus");
    readerDiv.style.display = "block";
    statusText.style.display = "block";
    statusText.innerText = "Label ke Barcode/QR par camera rakhein...";

    html5QrCode = new Html5Qrcode("reader");
    html5QrCode.start(
      { facingMode: "environment" },
      { fps: 10, qrbox: { width: 250, height: 150 } },
      async (decodedText) => {
        // Auto-fill AWB / Order ID from Barcode
        if (decodedText.includes("-") && decodedText.length > 15) {
          document.getElementById("orderId").value = decodedText;
        } else {
          document.getElementById("awbNumber").value = decodedText;
        }
        statusText.innerText = "Barcode Scanned! Label text read ho raha hai...";
        
        // Capture frame for OCR (Customer Name & Address)
        await extractLabelText();
        
        html5QrCode.stop().then(() => {
          readerDiv.style.display = "none";
        });
      },
      (errorMessage) => {}
    );
  }

  // OCR Text Extraction from Shipping Label
  async function extractLabelText() {
    const videoEl = document.querySelector("#reader video");
    if (!videoEl) return;
    const tempCanvas = document.createElement("canvas");
    tempCanvas.width = videoEl.videoWidth;
    tempCanvas.height = videoEl.videoHeight;
    tempCanvas.getContext("2d").drawImage(videoEl, 0, 0);

    try {
      const { data: { text } } = await Tesseract.recognize(tempCanvas, 'eng');
      const lines = text.split("\n").map(l => l.trim()).filter(l => l.length > 2);

      // Extract Amazon/Flipkart/Meesho Order ID pattern
      const orderMatch = text.match(/\b\d{3}-\d{7}-\d{7}\b/) || text.match(/\bOD\d{15,20}\b/i) || text.match(/\b\d{10,16}\b/);
      if (orderMatch && !document.getElementById("orderId").value) {
        document.getElementById("orderId").value = orderMatch[0];
      }

      // Extract Customer Name & Address after "Ship To" or "Deliver To"
      const shipIdx = lines.findIndex(l => /ship to|deliver to|customer/i.test(l));
      if (shipIdx !== -1 && lines[shipIdx + 1]) {
        document.getElementById("custName").value = lines[shipIdx + 1];
        document.getElementById("custAddress").value = lines.slice(shipIdx + 2, shipIdx + 5).join(", ");
      }
      document.getElementById("scanStatus").innerText = "✅ Details Auto-Filled!";
      updateOverlay();
    } catch (e) {
      document.getElementById("scanStatus").innerText = "Barcode filled. Name/Address manual check karein.";
    }
  }

  // Record Video WITH Burned-in Date/Time/Order Stamp
  function startRecording() {
    const video = document.getElementById("preview");
    const canvas = document.getElementById("recordCanvas");
    const ctx = canvas.getContext("2d");

    canvas.width = video.videoWidth || 640;
    canvas.height = video.videoHeight || 480;

    canvasInterval = setInterval(() => {
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
      // Draw Dark Stamp Box on Video
      ctx.fillStyle = "rgba(0, 0, 0, 0.65)";
      ctx.fillRect(10, 10, canvas.width - 20, 85);
      ctx.fillStyle = "#ffffff";
      ctx.font = "bold 15px Arial";
      
      const oid = document.getElementById("orderId").value || "N/A";
      const awb = document.getElementById("awbNumber").value || "N/A";
      const name = document.getElementById("custName").value || "N/A";
      const time = new Date().toLocaleString("en-IN");

      ctx.fillText(`Platform: ${selectedPlatform} | Time: ${time}`, 20, 32);
      ctx.fillText(`Order ID: ${oid} | AWB: ${awb}`, 20, 55);
      ctx.fillText(`Customer: ${name}`, 20, 78);
    }, 1000 / 24);

    const canvasStream = canvas.captureStream(24);
    const audioTracks = videoStream.getAudioTracks();
    if (audioTracks.length > 0) canvasStream.addTrack(audioTracks[0]);

    recordedChunks = [];
    mediaRecorder = new MediaRecorder(canvasStream, { mimeType: "video/webm" });
    mediaRecorder.ondataavailable = e => { if (e.data.size > 0) recordedChunks.push(e.data); };
    mediaRecorder.onstop = saveVideoProof;
    mediaRecorder.start();

    document.getElementById("startRecBtn").style.display = "none";
    document.getElementById("stopRecBtn").style.display = "block";
  }

  function stopRecording() {
    clearInterval(canvasInterval);
    mediaRecorder.stop();
    document.getElementById("startRecBtn").style.display = "block";
    document.getElementById("stopRecBtn").style.display = "none";
  }

  function saveVideoProof() {
    const blob = new Blob(recordedChunks, { type: "video/webm" });
    const url = URL.createObjectURL(blob);
    const oid = document.getElementById("orderId").value || "Order";
    const awb = document.getElementById("awbNumber").value || Date.now();
    const fileName = `${selectedPlatform}_${oid}_${awb}.webm`;

    // Auto Download Video File
    const a = document.createElement("a");
    a.href = url;
    a.download = fileName;
    a.click();

    // Save Record in Local Storage for Search
    const logs = JSON.parse(localStorage.getItem("packLogs") || "[]");
    logs.unshift({
      platform: selectedPlatform,
      orderId: oid,
      awb: awb,
      name: document.getElementById("custName").value || "N/A",
      address: document.getElementById("custAddress").value || "",
      date: new Date().toLocaleString("en-IN"),
      file: fileName
    });
    localStorage.setItem("packLogs", JSON.stringify(logs));
    renderLogs();
  }

  function renderLogs(filter = "") {
    const logs = JSON.parse(localStorage.getItem("packLogs") || "[]");
    const list = document.getElementById("logList");
    list.innerHTML = "";
    logs.filter(item => 
      item.orderId.toLowerCase().includes(filter) ||
      item.awb.toLowerCase().includes(filter) ||
      item.name.toLowerCase().includes(filter)
    ).forEach(item => {
      const color = item.platform === "Amazon" ? "#ff9900" : item.platform === "Flipkart" ? "#2874f0" : "#f43397";
      list.innerHTML += `
        <div class="log-item">
          <div>
            <span class="badge" style="background:${color}">${item.platform}</span>
            <b>${item.orderId}</b><br>
            <small>AWB: ${item.awb} | ${item.name} (${item.date})</small>
          </div>
        </div>`;
    });
  }

  function filterLogs() {
    const q = document.getElementById("searchInput").value.toLowerCase();
    renderLogs(q);
  }
  renderLogs();
</script>
</body>
</html>
Is file ko mobile me kaise install Kare
