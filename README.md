<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>until it became you</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;1,500&family=Fira+Code:wght@400;500&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: radial-gradient(circle at top, #241911 0%, #100b08 60%, #090604 100%);
      color: #f5ebe0;
      font-family: 'Inter', sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow-x: hidden;
    }

    .container {
      width: 100%;
      max-width: 440px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 18px;
    }

    /* Top Title */
    .title {
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-size: 2.3rem;
      font-weight: 500;
      color: #f6e7d8;
      letter-spacing: 0.5px;
      text-shadow: 0 2px 18px rgba(246, 211, 165, 0.25);
      text-align: center;
    }

    /* Canvas Portrait Frame */
    .canvas-wrapper {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 4.2;
      border-radius: 14px;
      overflow: hidden;
      background: #140e0a;
      box-shadow: 0 18px 50px rgba(0, 0, 0, 0.7), inset 0 0 0 1px rgba(255, 224, 189, 0.08);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    canvas {
      width: 100%;
      height: 100%;
      display: block;
      transform-origin: center center;
      transition: transform 4.5s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .zoom-in {
      transform: scale(2.8);
    }

    .zoom-out {
      transform: scale(1);
    }

    .placeholder {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 12px;
      padding: 24px;
      text-align: center;
      background: #140e0a;
      z-index: 2;
    }

    .placeholder p {
      font-size: 0.9rem;
      color: #c8b29b;
    }

    .upload-btn {
      background: linear-gradient(135deg, #d4a373, #a97c50);
      color: #120c08;
      border: none;
      padding: 10px 22px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: transform 0.2s, opacity 0.2s;
    }

    .upload-btn:hover {
      transform: translateY(-1px);
      opacity: 0.92;
    }

    input[type="file"] {
      display: none;
    }

    /* Caption */
    .caption {
      text-align: center;
      font-size: 1.05rem;
      font-weight: 600;
      line-height: 1.4;
      color: #f7efe7;
      padding: 0 10px;
    }

    /* Code Card */
    .code-card {
      width: 100%;
      background: rgba(24, 17, 13, 0.92);
      border: 1px solid rgba(255, 226, 194, 0.14);
      border-radius: 10px;
      overflow: hidden;
      font-family: 'Fira Code', monospace;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
    }

    .code-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 14px;
      font-size: 0.72rem;
      color: #b79f87;
      border-bottom: 1px solid rgba(255, 226, 194, 0.08);
      background: rgba(34, 24, 18, 0.7);
    }

    .code-body {
      padding: 14px 16px;
      font-size: 0.78rem;
      line-height: 1.75;
      color: #ead7c3;
    }

    .code-line {
      display: flex;
      gap: 14px;
      opacity: 0.3;
      transition: opacity 0.6s ease;
    }

    .code-line.active {
      opacity: 1;
    }

    .ln {
      color: #6f5c4a;
      user-select: none;
      width: 12px;
      text-align: right;
    }

    .str { color: #e2b887; }
    .kw { color: #c78d62; }
    .fn { color: #f6e1c5; }
    .num { color: #d4a373; }
    .bool { color: #e09f7d; }

    /* Controls */
    .controls {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .ctrl-btn {
      background: transparent;
      color: #e6d2bc;
      border: 1px solid rgba(255, 226, 194, 0.22);
      padding: 7px 14px;
      border-radius: 8px;
      font-size: 0.78rem;
      cursor: pointer;
      transition: background 0.2s;
    }

    .ctrl-btn:hover {
      background: rgba(255, 226, 194, 0.1);
    }
  </style>
</head>
<body>
  <div class="container">
    <h1 class="title">until it became you</h1>

    <div class="canvas-wrapper">
      <div class="placeholder" id="placeholder">
        <p>Apni koi clear portrait photo upload karo</p>
        <label for="imageInput" class="upload-btn">Upload Photo</label>
      </div>
      <canvas id="portraitCanvas"></canvas>
    </div>

    <div class="caption">
      he wrote &ldquo;I love you&rdquo; in 60 languages<br />and it turned into me
    </div>

    <div class="code-card">
      <div class="code-header">
        <span>for-her.ts</span>
        <span id="wordCounter">0 &ldquo;I love you&rdquo;</span>
      </div>
      <div class="code-body">
        <div class="code-line active" id="line1">
          <span class="ln">1</span>
          <span><span class="fn">type</span>(<span class="str">'I love you'</span>)</span>
        </div>
        <div class="code-line active" id="line2">
          <span class="ln">2</span>
          <span><span class="kw">const</span> words = <span class="fn">inEveryLanguage</span>(<span class="num">60</span>)</span>
        </div>
        <div class="code-line active" id="line3">
          <span class="ln">3</span>
          <span>camera.<span class="fn">pullOut</span>({ slowly: <span class="bool">true</span> })</span>
        </div>
        <div class="code-line active" id="line4">
          <span class="ln">4</span>
          <span>words.<span class="fn">turnInto</span>(herPhoto)</span>
        </div>
      </div>
    </div>

    <div class="controls" id="controls" style="display: none;">
      <label for="imageInput" class="ctrl-btn">Change Photo</label>
      <button class="ctrl-btn" id="replayBtn">Replay Animation</button>
      <button class="ctrl-btn" id="downloadBtn">Download Art</button>
    </div>

    <input type="file" id="imageInput" accept="image/*" />
  </div>

  <script>
    const phrases = [
      "I love you", "Main tumse pyaar karta hoon", "Ami tomake bhalobashi", "Je t'aime",
      "Te amo", "Ich liebe dich", "Ti amo", "Eu te amo", "Aishiteru", "Saranghae",
      "Wo ai ni", "Ana behibak", "Ya tebya lyublyu", "Seni seviyorum", "Ik hou van jou",
      "Jag älskar dig", "Jeg elsker deg", "Jeg elsker dig", "Rakastan sinua", "Kocham cię",
      "Miluji tě", "Szeretlek", "Te iubesc", "S'agapo", "Nakupenda", "Mahal kita",
      "Aku cinta kamu", "Anh yêu em", "Phom rak khun", "Nenu ninnu premistunnanu",
      "Naan unnai kadhalikkiren", "Njan ninne premikkunnu", "Mi tula prem karto",
      "Hu tane prem karu chu", "Main tainu pyar karda haan", "Ma timilai maya garchu",
      "Mo timilai maya garchu", "Tuma ku bhala pae", "Chit pa de", "Te dua", "Volim te",
      "Ljubim te", "Obicham te", "M'agapas", "Es tevi mīlu", "Aš tave myliu",
      "Ma armastan sind", "Ég elska tig", "Tá grá agam duit", "Rwy'n dy garu di",
      "Tha gaol agam ort", "Inħobbok", "Te quiero", "T'estimo", "Maite zaitut",
      "Mwen renmen ou", "Aroha ahau ki a koe", "Kei te aroha au ki a koe", "Ngiyakuthanda",
      "Mina niku randa"
    ];

    const canvas = document.getElementById("portraitCanvas");
    const ctx = canvas.getContext("2d");
    const imageInput = document.getElementById("imageInput");
    const placeholder = document.getElementById("placeholder");
    const controls = document.getElementById("controls");
    const wordCounter = document.getElementById("wordCounter");
    const replayBtn = document.getElementById("replayBtn");
    const downloadBtn = document.getElementById("downloadBtn");

    let currentImg = null;

    function renderTextPortrait(img) {
      const width = 900;
      const height = 945;
      canvas.width = width;
      canvas.height = height;

      // Draw image to offscreen canvas to read pixel brightness
      const off = document.createElement("canvas");
      off.width = width;
      off.height = height;
      const offCtx = off.getContext("2d");

      // Cover crop (center)
      const imgRatio = img.width / img.height;
      const canvasRatio = width / height;
      let sx = 0, sy = 0, sw = img.width, sh = img.height;

      if (imgRatio > canvasRatio) {
        sw = img.height * canvasRatio;
        sx = (img.width - sw) / 2;
      } else {
        sh = img.width / canvasRatio;
        sy = (img.height - sh) / 2;
      }

      offCtx.drawImage(img, sx, sy, sw, sh, 0, 0, width, height);
      const imageData = offCtx.getImageData(0, 0, width, height).data;

      // Dark warm background
      ctx.fillStyle = "#160f0b";
      ctx.fillRect(0, 0, width, height);

      const fontSize = 7;
      const lineHeight = 7.5;
      ctx.font = `500 ${fontSize}px 'Fira Code', monospace`;
      ctx.textBaseline = "top";

      const fullStream = phrases.join("  •  ") + "  •  ";
      let charIndex = 0;
      let totalWords = 0;

      for (let y = 0; y < height; y += lineHeight) {
        let x = 0;
        while (x < width) {
          const ch = fullStream[charIndex % fullStream.length];
          charIndex++;

          const charWidth = ctx.measureText(ch).width;
          const px = Math.min(width - 1, Math.floor(x + charWidth / 2));
          const py = Math.min(height - 1, Math.floor(y + fontSize / 2));
          const idx = (py * width + px) * 4;

          const r = imageData[idx];
          const g = imageData[idx + 1];
          const b = imageData[idx + 2];

          // Perceived brightness (0 to 1)
          let lum = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
          // Boost contrast slightly so face pops nicely
          lum = Math.pow(lum, 0.85);

          // Warm golden-ivory tone matching the screenshot
          const red = Math.floor(45 + lum * 210);
          const green = Math.floor(32 + lum * 195);
          const blue = Math.floor(22 + lum * 165);
          const alpha = Math.max(0.16, Math.min(1, lum * 1.15));

          ctx.fillStyle = `rgba(${red}, ${green}, ${blue}, ${alpha})`;
          ctx.fillText(ch, x, y);

          x += charWidth;
        }
        totalWords += 110;
      }

      wordCounter.textContent = `${totalWords.toLocaleString()} "I love you"`;
    }

    function playAnimation() {
      const lines = [
        document.getElementById("line1"),
        document.getElementById("line2"),
        document.getElementById("line3"),
        document.getElementById("line4")
      ];

      lines.forEach(l => l.classList.remove("active"));
      canvas.classList.remove("zoom-out");
      canvas.classList.add("zoom-in");

      // Trigger smooth pull-out animation
      requestAnimationFrame(() => {
        setTimeout(() => {
          lines[0].classList.add("active");
        }, 150);
        setTimeout(() => {
          lines[1].classList.add("active");
        }, 650);
        setTimeout(() => {
          lines[2].classList.add("active");
          canvas.classList.remove("zoom-in");
          canvas.classList.add("zoom-out");
        }, 1150);
        setTimeout(() => {
          lines[3].classList.add("active");
        }, 2000);
      });
    }

    imageInput.addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (event) => {
        const img = new Image();
        img.onload = () => {
          currentImg = img;
          placeholder.style.display = "none";
          controls.style.display = "flex";
          renderTextPortrait(img);
          playAnimation();
        };
        img.src = event.target.result;
      };
      reader.readAsDataURL(file);
    });

    replayBtn.addEventListener("click", () => {
      if (currentImg) playAnimation();
    });

    downloadBtn.addEventListener("click", () => {
      const link = document.createElement("a");
      link.download = "until-it-became-you.png";
      link.href = canvas.toDataURL("image/png");
      link.click();
    });
  </script>
</body>
</html>
