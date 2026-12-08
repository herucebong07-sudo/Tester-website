<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>TECNO AI</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  :root {
    --red: #dc2626;
    --bg: #0a0a0a;
    --bg-2: #141414;
    --bg-3: #1e1e1e;
    --text: #f5f5f5;
    --text-dim: #a3a3a3;
    --border: #2a2a2a;
  }
  body {
    font-family: 'Inter', sans-serif;
    background: var(--bg); color: var(--text);
    height: 100vh; height: 100dvh;
    display: flex; flex-direction: column; overflow: hidden;
    position: fixed; 
    width: 100%;
  }
  
  header {
    display: flex; justify-content: space-between; align-items: center;
    padding: 12px 16px; border-bottom: 1px solid var(--border);
    background: var(--bg-2); flex-shrink: 0;
  }
  .logo { font-weight: 700; font-size: 16px; display: flex; align-items: center; gap: 8px; }
  .logo-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--red); box-shadow: 0 0 10px var(--red); }
  .logo span { color: var(--red); }
  .icon-btn {
    width: 34px; height: 34px; border-radius: 8px; border: 1px solid var(--border);
    background: var(--bg-3); color: var(--text); cursor: pointer;
    display: flex; justify-content: center; align-items: center;
  }

  #chat-container { flex: 1; overflow-y: auto; padding: 16px 0; }
  .messages { max-width: 780px; margin: 0 auto; padding: 0 16px; }
  .msg { display: flex; gap: 10px; margin-bottom: 20px; }
  .avatar {
    width: 28px; height: 28px; border-radius: 6px; flex-shrink: 0; margin-top: 2px;
    display: flex; justify-content: center; align-items: center;
    font-size: 12px; font-weight: 700;
  }
  .avatar.user { background: var(--bg-3); border: 1px solid var(--border); }
  .avatar.ai { background: var(--red); color: white; }
  .msg-body { flex: 1; min-width: 0; }
  .msg-name { font-size: 12px; font-weight: 600; margin-bottom: 4px; color: var(--text-dim); }
  .msg-name.ai-name { color: var(--red); }
  .msg-content { font-size: 14px; line-height: 1.6; word-wrap: break-word; }
  .msg-content strong { font-weight: 700; color: #fca5a5; }
  
  .msg-content table { border-collapse: collapse; width: 100%; margin: 10px 0; font-size: 13px; }
  .msg-content th, .msg-content td { border: 1px solid var(--border); padding: 8px; text-align: left; }
  .msg-content th { background: var(--bg-3); color: var(--red); }
  .msg-content td { background: var(--bg-2); }
  
  .code-block { margin: 12px 0; border-radius: 8px; overflow: hidden; border: 1px solid var(--border); background: #000; }
  .code-header { display: flex; justify-content: space-between; background: var(--bg-3); padding: 8px 12px; font-size: 12px; }
  .code-header button { background: var(--red); color: white; border: none; padding: 4px 8px; border-radius: 4px; cursor: pointer; }
  .code-block pre { margin: 0; padding: 12px; overflow-x: auto; font-family: monospace; font-size: 13px; color: #e5e5e5; }
  
  .speak-btn {
    margin-top: 8px; font-size: 11px; color: var(--text-dim); background: var(--bg-3);
    border: 1px solid var(--border); padding: 4px 8px; border-radius: 4px; cursor: pointer;
    display: inline-block;
  }

  .input-area {
    padding: 10px 12px; 
    padding-bottom: calc(15px + env(safe-area-inset-bottom, 15px));
    background: var(--bg-2); border-top: 1px solid var(--border);
    flex-shrink: 0; width: 100%;
  }
  
  .model-select {
    width: 100%; padding: 10px; border-radius: 8px; margin-bottom: 8px;
    background: var(--bg-3); border: 1px solid var(--border); color: var(--text); outline: none;
  }
  
  .input-wrap {
    background: var(--bg-3); border: 1px solid var(--border);
    border-radius: 12px; padding: 8px; display: flex; align-items: center; gap: 8px;
  }
  
  #user-input {
    flex: 1; background: none; border: none; outline: none;
    color: var(--text); font-size: 15px; resize: none; padding: 4px 0;
  }
  
  .send-btn {
    width: 40px; height: 40px; border-radius: 10px; background: var(--red);
    border: none; cursor: pointer; display: flex; justify-content: center; align-items: center;
    color: white;
  }
  
  .upload-btn { background: none; border: none; font-size: 20px; cursor: pointer; color: var(--text-dim); }
  
  .preview-img { display: inline-block; position: relative; margin-bottom: 8px; }
  .preview-img img { max-height: 60px; border-radius: 6px; }
  .preview-img button { position: absolute; top: -5px; right: -5px; background: var(--red); color: white; border: none; border-radius: 50%; width: 18px; height: 18px; cursor: pointer; }
  
  .welcome { text-align: center; margin-top: 40px; }
  .welcome h1 { font-size: 24px; margin-bottom: 8px; }
  .welcome h1 span { color: var(--red); }
</style>
</head>
<body>

<header>
  <div class="logo"><div class="logo-dot"></div>TECNO<span>AI</span></div>
  <div>
    <button type="button" class="icon-btn" id="voice-btn" onclick="toggleSuara()">🔊</button>
    <button type="button" class="icon-btn" onclick="hapusChat()">🗑️</button>
  </div>
</header>

<div id="chat-container">
  <div class="welcome" id="welcome">
    <h1>Woi, gw <span>TECNO AI</span>.</h1>
    <p>Gaskeun tanya apa aja!</p>
  </div>
  <div class="messages" id="messages"></div>
</div>

<div class="input-area" id="input-area">
  <select id="model-select" class="model-select" onchange="gantiModel()">
    <optgroup label="🌟 Gemini (Google)">
      <option value="gemini-4-hydrogen" data-provider="gemini" selected>Gemini 4 Hydrogen (Stabil)</option>
      <option value="gemini-3.8-flash" data-provider="gemini">Gemini 3.8 Flash (Cepet)</option>
      <option value="gemini-3.6-flash" data-provider="gemini">Gemini 3.6 Flash (Stabil)</option>
      <option value="gemini-3.5-flash-lite" data-provider="gemini">Gemini 3.5 Flash-Lite (Ringan)</option>
      <option value="gemini-3.1-flash-lite" data-provider="gemini">Gemini 3.1 Flash-Lite (Paling Ringan)</option>
    </optgroup>
    <optgroup label="🦅 NVIDIA Nemotron (OpenRouter)">
      <option value="nvidia/nemotron-3.5-super-vl:free" data-provider="openrouter">Nemotron Super VL (Bisa Gambar)</option>
      <option value="nvidia/nemotron-3-ultra-550b-a55b:free" data-provider="openrouter">Nemotron Ultra 550B</option>
      <option value="nvidia/nemotron-3.5-lightning:free" data-provider="openrouter">Nemotron Lightning (Ngebut)</option>
    </optgroup>
    <optgroup label="🤖 Groq">
      <option value="qwen/qwen3.8-27b" data-provider="groq">Qwen 3.8 27B (Bisa Lihat Gambar)</option>
      <option value="openai/gpt-oss-120b" data-provider="groq">GPT-OSS 120B</option>
      <option value="openai/gpt-oss-20b" data-provider="groq">GPT-OSS 20B (Teks Super Cepat)</option>
    </optgroup>
  </select>

  <div id="preview-area"></div>
  
  <div class="input-wrap">
    <input type="file" id="file-input" accept="image/*" hidden onchange="pilihGambar(event)">
    <button type="button" class="upload-btn" onclick="document.getElementById('file-input').click()">📷</button>
    
    <textarea id="user-input" rows="1" placeholder="Ketik pesan..." onkeydown="if(event.key==='Enter'&&!event.shiftKey){event.preventDefault();kirimPesan();}"></textarea>
    
    <button type="button" class="send-btn" onclick="kirimPesan()">
      <svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" width="20" height="20"><line x1="12" y1="19" x2="12" y2="5"></line><polyline points="5 12 12 5 19 12"></polyline></svg>
    </button>
  </div>
</div>

<script>
  // ============================================================
  // 🔥 ISI API KEY LO DI SINI 🔥
  // ============================================================
  var GROQ_KEY = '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';
  var GEMINI_KEY = 'AQ.Ab8RN6KUZKdi0TP3Bg4l5tBrfcs_psE7a9OeZO0VhQ4Kicy1TA'; 
  var OPENROUTER_KEY = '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';
  // ============================================================

  var activeModel = 'gemini-4-hydrogen';
  var activeProvider = 'gemini';
  var voiceEnabled = false;
  var pendingImage = null;
  var isGenerating = false;
  var chatHistory = [];
  
  var systemPrompt = `KAMU ADALAH TECNO AI, AI PALING BAGUS, PALING PINTER, PALING GAK PELUPA.
PERINTAH:
1. INGAT SEMUA CHAT SEBELUMNYA.
2. NGOMONG KAYA GEN Z INDONESIA. SANTAI, GAUL, LUCU.
3. WAJIB PAKE EMOJI: 🗿😭😹✌️🙏. PAKE KATA: WOI, JIR, ANJIR, GILA, BUSETT, WKWK, ASLI, SABI, GASKEUN.
4. JAWAB CEPET, PADAT, TAPI PINTER.
5. KALO NGASIH KODE ATAU TABEL, WAJIB PAKE FORMAT MARKDOWN.`;

  function gantiModel() {
    var sel = document.getElementById('model-select');
    var opt = sel.options[sel.selectedIndex];
    activeModel = opt.value;
    activeProvider = opt.getAttribute('data-provider');
    chatHistory = [];
  }

  function toggleSuara() { 
    voiceEnabled = !voiceEnabled; 
    var btn = document.getElementById('voice-btn');
    btn.style.color = voiceEnabled ? '#dc2626' : '#f5f5f5';
    btn.style.borderColor = voiceEnabled ? '#dc2626' : 'var(--border)';
    if (!voiceEnabled && 'speechSynthesis' in window) window.speechSynthesis.cancel();
  }

  function bacakanTeks(teks) {
    if (!('speechSynthesis' in window)) return;
    try {
      window.speechSynthesis.cancel();
      var u = new SpeechSynthesisUtterance(teks);
      u.lang = 'id-ID';
      window.speechSynthesis.speak(u);
    } catch (e) {}
  }

  function formatPesan(teks) {
    var html = teks;
    var regexKode = /```(\w*)\n?([\s\S]*?)```/g;
    html = html.replace(regexKode, function(match, bahasa, kode) {
      var idUnik = 'kode_' + Math.random().toString(36).substr(2, 9);
      bahasa = bahasa ? bahasa.toUpperCase() : 'KODE';
      var kodeAman = kode.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
      return `<div class="code-block">
                <div class="code-header"><span>${bahasa}</span><button onclick="salinKode('${idUnik}')">📋 Salin</button></div>
                <pre><code id="${idUnik}">${kodeAman}</code></pre>
              </div>`;
    });
    html = html.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
    html = html.replace(/\n/g, '<br>');
    return html;
  }

  function salinKode(idElemen) {
    var teksKode = document.getElementById(idElemen).innerText;
    navigator.clipboard.writeText(teksKode).then(function() {
      alert('Kode berhasil disalin bro! 🗿✌️');
    }).catch(function(err) { alert('Gagal menyalin.'); });
  }

  async function kirimPesan() {
    // 1. CEK API KEY DULU (BIAR MUNCUL NOTIFIKASI)
    if (activeProvider === 'gemini' && GEMINI_KEY.indexOf('ISI_API_KEY') !== -1) { alert('Jir, isi GEMINI_KEY dulu di dalam kode bro! 😭'); return; }
    if (activeProvider === 'openrouter' && OPENROUTER_KEY.indexOf('ISI_API_KEY') !== -1) { alert('Jir, isi OPENROUTER_KEY dulu di dalam kode bro! 😭'); return; }
    if (activeProvider === 'groq' && GROQ_KEY.indexOf('ISI_API_KEY') !== -1) { alert('Jir, isi GROQ_KEY dulu di dalam kode bro! 😭'); return; }

    var input = document.getElementById('user-input');
    var text = input.value.trim();
    if ((!text && !pendingImage) || isGenerating) return;

    var imgToSend = pendingImage;
    var userContent = text || (imgToSend ? '[Gambar]' : '');

    tambahPesan('user', userContent, imgToSend);
    chatHistory.push({ role: 'user', content: userContent });

    input.value = ''; input.style.height = 'auto'; pendingImage = null;
    document.getElementById('preview-area').innerHTML = '';
    document.getElementById('welcome').style.display = 'none';
    
    isGenerating = true;

    var aiMsg = tambahPesan('ai', '⏳ Sabar ya asli, lagi mikir... 🗿');
    var contentEl = aiMsg.querySelector('.msg-content');
    var useProvider = activeProvider;
    var useModel = activeModel;

    if (imgToSend && useProvider === 'groq' && useModel !== 'qwen/qwen3.8-27b') {
      useProvider = 'gemini'; useModel = 'gemini-4-hydrogen';
    }

    try {
      if (useProvider === 'gemini') {
        var url = 'https://generativelanguage.googleapis.com/v1beta/models/' + useModel + ':generateContent?key=' + GEMINI_KEY;
        var parts = imgToSend ? imgToSend.split(',') : null;
        var geminiContents = [{ role: "user", parts: [{ text: systemPrompt }] }];
        chatHistory.forEach(function(chat) { geminiContents.push({ role: chat.role === 'user' ? 'user' : 'model', parts: [{ text: chat.content }] }); });
        if (parts) { geminiContents[geminiContents.length - 1].parts.push({ inline_data: { mime_type: parts[0].split(':')[1].split(';')[0], data: parts[1] } }); }
        
        var res = await fetch(url, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ contents: geminiContents }) });
        var data = await res.json();
        if (data.error) throw new Error(data.error.message);
        var reply = data.candidates[0].content.parts[0].text;
        
        contentEl.innerHTML = formatPesan(reply); tambahTombolSuara(contentEl, reply); chatHistory.push({ role: 'assistant', content: reply });
        if(voiceEnabled) bacakanTeks(reply);

      } else {
        var urlAI = useProvider === 'openrouter' ? 'https://openrouter.ai/api/v1/chat/completions' : 'https://api.groq.com/openai/v1/chat/completions';
        var key = useProvider === 'openrouter' ? OPENROUTER_KEY : GROQ_KEY;
        var messages = [{ role: 'system', content: systemPrompt }];
        chatHistory.forEach(function(chat) { messages.push({ role: chat.role, content: chat.content }); });
        if (imgToSend) { messages[messages.length - 1].content = [{ type: "text", text: text }, { type: "image_url", image_url: { url: imgToSend } }]; }

        var res = await fetch(urlAI, { method: 'POST', headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + key }, body: JSON.stringify({ model: useModel, messages: messages }) });
        var data = await res.json();
        if (data.error) throw new Error(data.error.message);
        var reply = data.choices[0].message.content;
        
        contentEl.innerHTML = formatPesan(reply); tambahTombolSuara(contentEl, reply); chatHistory.push({ role: 'assistant', content: reply });
        if(voiceEnabled) bacakanTeks(reply);
      }
    } catch (err) {
      contentEl.textContent = '⚠ Jir, error: ' + err.message;
    } finally {
      isGenerating = false;
    }
  }

  function tambahTombolSuara(container, teksMentah) {
    var btn = document.createElement('button');
    btn.className = 'speak-btn'; btn.innerHTML = '🔊 Dengerin';
    btn.onclick = function() { bacakanTeks(teksMentah); };
    container.appendChild(btn);
  }

  function tambahPesan(role, text, img) {
    var div = document.createElement('div'); div.className = 'msg';
    var isAI = role === 'ai';
    div.innerHTML = '<div class="avatar ' + (isAI ? 'ai' : 'user') + '">' + (isAI ? 'T' : 'U') + '</div>' +
      '<div class="msg-body"><div class="msg-name ' + (isAI ? 'ai-name' : '') + '">' + (isAI ? 'TECNO AI' : 'Kamu') + '</div><div class="msg-content"></div></div>';
    var c = div.querySelector('.msg-content'); c.textContent = text;
    if (img) { var i = document.createElement('img'); i.src = img; i.style.maxWidth = '200px'; i.style.borderRadius = '8px'; c.appendChild(i); }
    document.getElementById('messages').appendChild(div);
    var container = document.getElementById('chat-container'); container.scrollTop = container.scrollHeight;
    return div;
  }

  function hapusChat() { 
    document.getElementById('messages').innerHTML = ''; 
    document.getElementById('welcome').style.display = ''; 
    chatHistory = []; if ('speechSynthesis' in window) window.speechSynthesis.cancel();
  }

  function pilihGambar(e) {
    var f = e.target.files[0]; if (!f) return;
    var reader = new FileReader();
    reader.onload = function(ev) {
      pendingImage = ev.target.result;
      document.getElementById('preview-area').innerHTML = '<div class="preview-img"><img src="' + pendingImage + '"><button onclick="hapusGambar()">×</button></div>';
    };
    reader.readAsDataURL(f); e.target.value = '';
  }

  function hapusGambar() { pendingImage = null; document.getElementById('preview-area').innerHTML = ''; }

  window.onload = function() { gantiModel(); };
</script>
</body>
</html>
