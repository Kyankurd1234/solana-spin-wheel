# solana-spin-wheel
Solana spin wheel demo — Phantom wallet integration and sample transfer  Static spin-wheel dApp for Solana (connects to Phantom, prompts a 0.001 SOL transfer
<!doctype html>

<html lang="fa">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Spin Wheel — Solana Airdrop Demo</title>
  <style>
    body{font-family: Tahoma, Arial;direction: rtl;background:#0b1020;color:#eee;display:flex;flex-direction:column;align-items:center;gap:18px;padding:24px}
    .card{background:#0f1724;border-radius:12px;padding:18px;box-shadow:0 8px 24px rgba(2,6,23,.6);width:900px;max-width:96%}
    header{display:flex;justify-content:space-between;align-items:center;gap:12px}
    button{cursor:pointer;padding:8px 12px;border-radius:8px;border:0;background:#0ea5a4;color:#012; font-weight:600}
    #wheelCanvas{background:#061025;border-radius:12px}
    .row{display:flex;gap:12px;align-items:center}
    .small{font-size:13px;color:#9aa9c7}
    .status{margin-top:8px}
    .controls{display:flex;gap:8px;margin-top:12px}
    .center{display:flex;flex-direction:column;align-items:center}
    .result{font-size:20px;margin-top:10px}
    label.switch{display:inline-flex;align-items:center;gap:8px}
  </style>
</head>
<body>
  <div class="card">
    <header>
      <div>
        <h2>گردونه ایردراپ — Solana (دمو)</h2>
        <div class="small">اتصال ولت: <span id="walletAddr">ناشناخته</span></div>
      </div>
      <div class="row">
        <button id="connectBtn">اتصال به Phantom</button>
        <button id="spinBtn">بچرخون</button>
      </div>
    </header><div style="display:flex;gap:18px;margin-top:16px;flex-wrap:wrap">
  <div class="center" style="flex:1;min-width:320px">
    <canvas id="wheelCanvas" width="500" height="500"></canvas>
    <div class="controls">
      <label class="switch small"><input type="checkbox" id="autoSend"> <span>ارسال خودکار 0.001 SOL (هنگام کلیم)</span></label>
      <button id="forcePayBtn">ارسال 0.001 SOL به صاحب (دستی)</button>
    </div>
    <div class="result" id="resultText">نتیجه: -</div>
    <div class="status small" id="status">وضعیت اتصال: قطع</div>
  </div>

  <div style="width:340px;min-width:260px">
    <h3>تنظیمات/توضیحات</h3>
    <p class="small">این صفحهٔ نمونه با <code>@solana/web3.js</code> ساخته شده. ۸ بخش روی گردونه وجود دارد که جوایز زیر را نمایش می‌دهند (SOL):</p>
    <ul class="small">
      <li>1.5</li><li>2</li><li>2.5</li><li>3</li><li>3.5</li><li>4</li><li>4.5</li><li>5</li>
    </ul>
    <p class="small">آدرس دریافت‌کننده (صاحب): <code id="ownerAddr">Aif28gDfCKAXxJamRcLLmoo5TsCeAYhk5V8RxdzjpSEW</code></p>
    <p class="small"><strong>توجه امنیتی:</strong> این اسکریپت هیچ‌گاه کلید خصوصی را نمی‌گیرد و برای ارسال تراکنش از Phantom استفاده می‌کند؛ هر تراکنش نیازمند تایید کاربر در ولت است. ارسال خودکار نیز تنها درخواست امضا می‌کند و بدون تایید کاربر تراکنش ارسال نخواهد شد.</p>
    <h4 class="small">انتشار سایت</h4>
    <ol class="small">
      <li>روی GitHub آپلود کنید و GitHub Pages فعال کنید، یا پوشه را به Vercel/Netlify درگ کنید.</li>
      <li>برای شبکه اصلی Solana آدرس RPC پیش‌فرض mainnet-beta استفاده شده؛ در زمان تست می‌توانید آن را به devnet تغییر دهید (نقدی استفاده نکنید).</li>
    </ol>
  </div>
</div>

  </div>  <script src="https://cdn.jsdelivr.net/npm/@solana/web3.js@1.73.0/lib/index.iife.min.js"></script>  <script>
    // CONFIG
    const OWNER_ADDRESS = 'Aif28gDfCKAXxJamRcLLmoo5TsCeAYhk5V8RxdzjpSEW'; // آدرسی که 0.001 SOL دریافت میکند
    const LAMPORTS_PER_SOL = solanaWeb3.LAMPORTS_PER_SOL || 1000000000;
    const TRANSFER_AMOUNT_SOL = 0.001; // مقدار ثابت که فرستاده میشود
    const RPC_URL = 'https://api.mainnet-beta.solana.com'; // برای تست میتونید به devnet تغییر بدید

    // UI
    const connectBtn = document.getElementById('connectBtn');
    const spinBtn = document.getElementById('spinBtn');
    const forcePayBtn = document.getElementById('forcePayBtn');
    const walletAddrEl = document.getElementById('walletAddr');
    const statusEl = document.getElementById('status');
    const resultText = document.getElementById('resultText');
    const ownerAddrEl = document.getElementById('ownerAddr');
    const autoSendCheckbox = document.getElementById('autoSend');

    ownerAddrEl.textContent = OWNER_ADDRESS;

    // Solana connection
    const connection = new solanaWeb3.Connection(RPC_URL, 'confirmed');

    // Phantom provider helper
    function getProvider() {
      if ('solana' in window) {
        const provider = window.solana;
        if (provider.isPhantom) return provider;
      }
      return null;
    }

    let provider = getProvider();
    let walletPublicKey = null;

    async function connectWallet(){
      provider = getProvider();
      if (!provider) {
        alert('Phantom wallet نصب نیست. لطفا افزونه یا اپلیکیشن Phantom را نصب کنید.');
        return;
      }
      try {
        const resp = await provider.connect();
        walletPublicKey = resp.publicKey;
        walletAddrEl.textContent = walletPublicKey.toString();
        statusEl.textContent = 'اتصال برقرار شد';
      } catch (err){
        console.error(err);
        statusEl.textContent = 'وصل نشد';
      }
    }

    connectBtn.addEventListener('click', connectWallet);

    // Wheel drawing
    const canvas = document.getElementById('wheelCanvas');
    const ctx = canvas.getContext('2d');
    const size = Math.min(canvas.width, canvas.height);
    const center = {x: canvas.width/2, y: canvas.height/2};
    const sectors = [1.5,2,2.5,3,3.5,4,4.5,5];
    const colors = ['#ef4444','#f97316','#f59e0b','#eab308','#84cc16','#10b981','#06b6d4','#6366f1'];

    function drawWheel(rotation=0) {
      const n = sectors.length;
      const anglePer = (Math.PI*2)/n;
      ctx.clearRect(0,0,canvas.width,canvas.height);
      ctx.save();
      ctx.translate(center.x, center.y);
      ctx.rotate(rotation);
      for (let i=0;i<n;i++){
        const start = i*anglePer;
        ctx.beginPath();
        ctx.moveTo(0,0);
        ctx.arc(0,0,size/2 - 10, start, start+anglePer);
        ctx.closePath();
        ctx.fillStyle = colors[i%colors.length];
        ctx.fill();
        // label
        ctx.save();
        ctx.rotate(start + anglePer/2);
        ctx.translate(size/4,0);
        ctx.rotate(Math.PI/2);
        ctx.fillStyle = '#021126';
        ctx.font = 'bold 20px Tahoma';
        ctx.fillText(sectors[i].toString() + ' SOL', -20, 0);
        ctx.restore();
      }
      // pointer
      ctx.restore();
      ctx.fillStyle = '#fff';
      ctx.beginPath();
      ctx.moveTo(center.x, 10);
      ctx.lineTo(center.x - 20, 40);
      ctx.lineTo(center.x + 20, 40);
      ctx.closePath();
      ctx.fill();
    }

    drawWheel();

    // spin logic
    let isSpinning = false;
    spinBtn.addEventListener('click', async ()=>{
      if (isSpinning) return;
      isSpinning = true;
      resultText.textContent = 'در حال چرخش...';
      // random selection
      const n = sectors.length;
      const chosenIndex = Math.floor(Math.random()*n);
      // animate rotation to land on chosenIndex
      const fullSpins = 5 + Math.floor(Math.random()*3);
      const anglePer = (2*Math.PI)/n;
      const targetRotation = fullSpins*2*Math.PI + (n - chosenIndex)*anglePer + (anglePer/2);
      const duration = 3500; // ms
      const start = performance.now();
      function animate(t){
        const elapsed = t - start;
        const pct = Math.min(1, elapsed/duration);
        // ease out
        const ease = 1 - Math.pow(1-pct,3);
        const rot = targetRotation * ease;
        drawWheel(rot);
        if (pct<1) requestAnimationFrame(animate);
        else {
          isSpinning = false;
          const prize = sectors[chosenIndex];
          resultText.textContent = 'بردی: ' + prize + ' SOL';
          // If auto-send checked, trigger payment request for 0.001 SOL
          if (autoSendCheckbox.checked) {
            sendTinyPayment().catch(e=>{console.error(e); alert('خطا در ارسال تراکنش: '+e.message)});
          }
        }
      }
      requestAnimationFrame(animate);
    });

    // manual pay button
    forcePayBtn.addEventListener('click', async ()=>{
      try{
        await sendTinyPayment();
      }catch(e){
        console.error(e);
        alert('خطا: '+(e.message||e));
      }
    });

    // send 0.001 SOL using Phantom (requires user confirmation)
    async function sendTinyPayment(){
      provider = getProvider();
      if (!provider) throw new Error('Phantom در دسترس نیست');
      if (!walletPublicKey) {
        // try to connect silently
        try{ await provider.connect(); walletPublicKey = provider.publicKey; walletAddrEl.textContent = walletPublicKey.toString(); }
        catch(e){ throw new Error('ابتدا ولت را متصل کنید'); }
      }
      const fromPubkey = walletPublicKey;
      const toPubkey = new solanaWeb3.PublicKey(OWNER_ADDRESS);
      const lamports = Math.round(TRANSFER_AMOUNT_SOL * LAMPORTS_PER_SOL);

      // create transaction
      const tx = new solanaWeb3.Transaction().add(
        solanaWeb3.SystemProgram.transfer({
          fromPubkey: fromPubkey,
          toPubkey: toPubkey,
          lamports: lamports
        })
      );
      tx.recentBlockhash = (await connection.getRecentBlockhash()).blockhash;
      tx.feePayer = fromPubkey;

      // Use provider.signAndSendTransaction if available (Phantom modern API)
      if (provider.signAndSendTransaction) {
        // this will prompt Phantom UI and return signature
        const signed = await provider.signAndSendTransaction(tx);
        const sig = signed.signature || signed;
        statusEl.textContent = 'تراکنش ارسال شد: ' + sig;
        alert('تراکنش ارسال شد. شناسه: '+sig);
        return sig;
      }

      // fallback: signTransaction then sendRawTransaction
      if (provider.signTransaction) {
        const signedTx = await provider.signTransaction(tx);
        const raw = signedTx.serialize();
        const txid = await connection.sendRawTransaction(raw);
        await connection.confirmTransaction(txid, 'confirmed');
        statusEl.textContent = 'تراکنش ارسال شد: ' + txid;
        alert('تراکنش ارسال شد. شناسه: '+txid);
        return txid;
      }

      throw new Error('متد مناسب برای امضای تراکنش در Phantom پیدا نشد');
    }

    // helpful: let user paste an address to check incoming txs (not implemented: offchain mapping)
    // NOTE: دربارهٔ اینکه بتونی ببینی تراکنش از چه آدرسی فرستاده شده: پس از ارسال، شناسه تراکنش (signature) را میگیری و میتوانی با یک بلاک‌اکسپلورر مثل solscan یا explorer.solana.com آن را باز کنی و آدرس فرستنده را ببینی.

  </script></body>
</html>
