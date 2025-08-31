
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Henshaw's AI Chat — Upload Files</title>
  <style>
    :root{
      --bg1:#0f1724; /* deep navy */
      --bg2:#081226; /* near black blue */
      --glass: rgba(255,255,255,0.06);
      --glass-2: rgba(255,255,255,0.03);
      --accent-a:#7c5cff;
      --accent-b:#2bd4ff;
      --accent-c:#00ffa3;
      --text:#e6eef8;
      --muted:#99a3b2;
      --radius:16px;
      --shadow-lg: 0 10px 30px rgba(2,6,23,0.6);
    }
/* Default — desktops / large laptops (≥1200px) */
.card {
  grid-template-columns: 380px 1fr;
  height: 80vh;
}

/* Medium laptops & tablets (≤1200px) */
@media (max-width: 1200px) {
  .card {
    grid-template-columns: 320px 1fr;
    height: 85vh;
  }
  .left {
    padding: 20px;
  }
  .chat-header h2 {
    font-size: 18px;
  }
}

/* Tablets (≤768px, like iPad portrait) */
@media (max-width: 768px) {
  .card {
    grid-template-columns: 1fr;
    height: 90vh;
  }
  .left {
    order: 2; /* files below chat */
    padding: 16px;
  }
  .right {
    order: 1; /* chat on top */
  }
  .logo h1 {
    font-size: 15px;
  }
  .messages {
    font-size: 14px;
  }
}

/* Mobile (≤480px, Android & iPhone) */
@media (max-width: 480px) {
  body {
    padding: 10px;
  }
  .card {
    height: 95vh;
    border-radius: 14px;
  }
  .composer {
    padding: 10px;
    gap: 8px;
  }
  .input {
    padding: 10px;
    font-size: 14px;
  }
  .btn {
    padding: 6px 10px;
    font-size: 14px;
  }
  .bubble {
    max-width: 90%;
    font-size: 14px;
  }
  .file-item img {
    width: 40px;
    height: 40px;
  }
}

    /* Page background: glossy, subtle animated gradient */
    body{
      margin:0; min-height:100vh; font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      color:var(--text); background: radial-gradient(800px 400px at 10% 10%, rgba(124,92,255,0.12), transparent), radial-gradient(600px 300px at 90% 90%, rgba(43,212,255,0.06), transparent), linear-gradient(180deg,var(--bg1),var(--bg2));
      display:flex; align-items:center; justify-content:center; padding:40px; gap:24px; overflow:hidden;
    }

    /* glossy glass card */
    .card{
      width:100%; max-width:1100px; height:80vh; border-radius:22px; background: linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));
      box-shadow:var(--shadow-lg); backdrop-filter: blur(14px) saturate(120%); display:grid; grid-template-columns:380px 1fr; overflow:hidden; border:1px solid rgba(255,255,255,0.04);
    }

    /* left panel: upload + files */
    .left{
      padding:28px; background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); border-right:1px solid rgba(255,255,255,0.02);
      display:flex; flex-direction:column; gap:18px;
    }
    .logo{display:flex; gap:15px; align-items:center}
    .logo .mark{width:52px; height:48px; border-radius:12px; background: linear-gradient(135deg,var(--accent-a),var(--accent-b)); display:flex; align-items:center; justify-content:center; box-shadow: 0 6px 18px rgba(124,92,255,0.18);}
    .logo h1{font-size:18px;margin:0}
    .logo p{margin:0;color:var(--muted);font-size:12px}

    .upload-drop{
      border-radius:14px; padding:16px; border:1px dashed rgba(255,255,255,0.04); background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);
      display:flex; align-items:center; gap:12px; cursor:pointer; transition:transform .18s ease, box-shadow .18s ease; min-height:108px; flex-direction:column; justify-content:center;
    }
    .upload-drop.dragover{transform: translateY(-4px); box-shadow: 0 8px 30px rgba(0,0,0,0.45); border-color: rgba(123,200,255,0.28)}
    .hint{font-size:13px;color:var(--muted)}

    .file-list{flex:1; overflow:auto; padding-right:6px; display:flex; flex-direction:column; gap:10px}
    .file-item{display:flex; gap:10px; align-items:center; padding:8px; border-radius:10px; background: linear-gradient(90deg, rgba(255,255,255,0.016), rgba(255,255,255,0.006)); border:1px solid rgba(255,255,255,0.02)}
    .file-item img{width:48px; height:48px; object-fit:cover; border-radius:8px}
    .file-meta{flex:1}
    .file-meta b{display:block}
    .file-meta span{color:var(--muted); font-size:13px}
    .file-actions{display:flex; gap:8px}
    .btn{background:linear-gradient(90deg,var(--accent-a),var(--accent-b)); padding:8px 12px; border-radius:10px; border:none; color:white; font-weight:600; cursor:pointer}
    .btn.ghost{background:transparent; border:1px solid rgba(255,255,255,0.04); color:var(--text)}

    /* right: chat area */
    .right{display:flex; flex-direction:column}
    .chat-header{padding:22px; border-bottom:1px solid rgba(255,255,255,0.02); display:flex; align-items:center; justify-content:space-between}
    .chat-header .title{display:flex; flex-direction:column}
    .chat-header h2{margin:0}
    .chat-sub{color:var(--muted); font-size:13px}

    .messages{flex:1; padding:22px; overflow:auto; display:flex; flex-direction:column; gap:14px; background-image: radial-gradient(circle at 20% 10%, rgba(255,255,255,0.01), transparent);}

    .bubble{max-width:74%; padding:12px 14px; border-radius:14px; box-shadow: 0 6px 18px rgba(2,6,23,0.45)}
    .bubble.user{margin-left:auto; background: linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02)); border:1px solid rgba(255,255,255,0.03)}
    .bubble.ai{background: linear-gradient(90deg, rgba(124,92,255,0.14), rgba(43,212,255,0.06)); border:1px solid rgba(255,255,255,0.04)}

    .meta{font-size:12px;color:var(--muted); margin-top:6px}

    .composer{padding:18px; display:flex; gap:12px; align-items:center; border-top:1px solid rgba(255,255,255,0.02)}
    .input{flex:1; background:var(--glass); border-radius:12px; padding:12px 14px; border:1px solid rgba(255,255,255,0.03); color:var(--text); outline:none}
    .file-pill{display:inline-flex; gap:8px; align-items:center; padding:8px 10px; border-radius:999px; background:var(--glass-2); border:1px solid rgba(255,255,255,0.02); margin-right:8px}

    /* small screens */
    @media (max-width:900px){
      body{padding:20px}
      .card{grid-template-columns:1fr; height:92vh}
      .left{order:2}
      .right{order:1}
      .logo h1{font-size:16px}
    }

    /* subtle animations */
    .typing-dots{display:inline-block;margin-left:6px}
    .dot{display:inline-block;width:6px;height:6px;border-radius:50%;background:rgba(255,255,255,0.7);opacity:0.2;margin:0 2px;animation:blink 1s infinite}
    .dot:nth-child(2){animation-delay:0.12s}
    .dot:nth-child(3){animation-delay:0.24s}
    @keyframes blink{0%{opacity:0.2}50%{opacity:1}100%{opacity:0.2}}

  </style>
</head>
<body>
  <div class="card" role="region" aria-label="Henshaw's AI chat interface">
    <div class="left">
      <div class="logo">
        <div class="mark" aria-hidden>
  <!-- stylized "HA" icon -->
  <svg width="28" height="28" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="HA">
    <!-- H (single filled path) -->
    <path d="M2 4h3v7h4V4h3v16h-3v-7h-4v7H5V4H2z" fill="white" opacity="0.94"/>
    <!-- A left leg -->
    <path d="M13 20 L15 20 L18 8 L16 8 Z" fill="white" opacity="0.85"/>
    <!-- A right leg -->
    <path d="M19 20 L21 20 L18 8 L16 8 Z" fill="white" opacity="0.85"/>
    <!-- A crossbar -->
    <path d="M15 13 H21 V15 H15 Z" fill="white" opacity="0.7"/>
  </svg>
</div>
<div>
          <h1>Henshaw's AI</h1>
          <p>Upload files & chat with our AI</p>
        </div>
      </div>

      <div id="drop" class="upload-drop" tabindex="0">
        <svg width="48" height="48" viewBox="0 0 24 24" fill="none" aria-hidden><path d="M12 3L12 15" stroke="rgba(255,255,255,0.9)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M21 15V18C21 19.1046 20.1046 20 19 20H5C3.8954 20 3 19.1046 3 18V15" stroke="rgba(255,255,255,0.9)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
        <div class="hint">Drag & drop files here, or click to select<br><small class="muted">Images, PDFs, text files supported</small></div>
        <input id="fileInput" type="file" multiple style="display:none" />
      </div>

      <div class="file-list" id="fileList" aria-live="polite"></div>

      <div style="display:flex; gap:10px; align-items:center; justify-content:space-between;">
        <small class="hint">Files attached will be available to the AI during the chat.</small>
        <button id="clearFiles" class="btn ghost">Clear</button>
      </div>

    </div>

    <div class="right">
      <div class="chat-header">
        <div class="title">
          <h2>Chat with Henshaw's AI</h2>
          <div class="chat-sub">AI assistant • <span id="fileCount">0 files attached</span></div>
        </div>
        <div style="display:flex; gap:8px; align-items:center">
          <div style="font-size:13px;color:var(--muted)">Model: <b style="color:var(--accent-b)">Henshaw2025</b></div>
        </div>
      </div>

      <div class="messages" id="messages" role="log" aria-live="polite"></div>

      <div class="composer">
        <div id="attachedPills"></div>
        <input id="textIn" class="input" placeholder="Type a message..." />
        <button id="send" class="btn">Send</button>
      </div>
    </div>
  </div>

  <script>
    // Small utility functions
    const $ = (sel) => document.querySelector(sel);
    const $$ = (sel) => Array.from(document.querySelectorAll(sel));

    const drop = $('#drop');
    const fileInput = $('#fileInput');
    const fileListEl = $('#fileList');
    const messages = $('#messages');
    const sendBtn = $('#send');
    const textIn = $('#textIn');
    const fileCount = $('#fileCount');
    const clearBtn = $('#clearFiles');
    const attachedPills = $('#attachedPills');

    let files = []; // {file:File, id:string}

    function bytesToSize(bytes){
      const sizes = ['B','KB','MB','GB','TB']; if(bytes===0) return '0 B'; const i = parseInt(Math.floor(Math.log(bytes)/Math.log(1024)),10); return Math.round(bytes/Math.pow(1024,i)) + ' ' + sizes[i];
    }

    function refreshFileList(){
      fileListEl.innerHTML = '';
      files.forEach(fobj=>{
        const f = fobj.file;
        const item = document.createElement('div'); item.className='file-item';
        const thumb = document.createElement('div');
        if(f.type.startsWith('image/')){
          const img = document.createElement('img'); img.alt = f.name;
          const reader = new FileReader(); reader.onload = e=> img.src = e.target.result; reader.readAsDataURL(f);
          thumb.appendChild(img);
        } else {
          thumb.innerHTML = `<div style="width:48px;height:48px;display:flex;align-items:center;justify-content:center;border-radius:8px;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);font-weight:700;color:var(--muted)">${f.name.split('.').pop().toUpperCase()}</div>`;
        }
        const meta = document.createElement('div'); meta.className='file-meta'; meta.innerHTML = `<b>${f.name}</b><span>${bytesToSize(f.size)} • ${f.type || 'unknown'}</span>`;
        const actions = document.createElement('div'); actions.className='file-actions'; actions.innerHTML = `<button class="btn ghost" title="Remove">Remove</button>`;
        actions.querySelector('button').addEventListener('click', ()=>{ files = files.filter(x=>x.id!==fobj.id); refreshFileList(); refreshAttachedPills(); });
        item.appendChild(thumb); item.appendChild(meta); item.appendChild(actions);
        fileListEl.appendChild(item);
      });
      fileCount.textContent = files.length + (files.length===1? ' file attached' : ' files attached');
    }

    function refreshAttachedPills(){
      attachedPills.innerHTML = '';
      files.forEach(fobj=>{
        const pill = document.createElement('div'); pill.className='file-pill'; pill.title = fobj.file.name; pill.innerHTML = `${fobj.file.name} <button aria-label="remove" style="margin-left:8px;background:none;border:none;color:var(--muted);cursor:pointer">✕</button>`;
        pill.querySelector('button').addEventListener('click', ()=>{ files = files.filter(x=>x.id!==fobj.id); refreshFileList(); refreshAttachedPills(); });
        attachedPills.appendChild(pill);
      });
    }

    function handleFiles(list){
      const arr = Array.from(list);
      for(const f of arr){
        // small client-side restriction
        if(f.size > 30*1024*1024){ alert('File too large (30MB max): ' + f.name); continue; }
        files.push({file:f, id:Math.random().toString(36).slice(2,9)});
      }
      refreshFileList(); refreshAttachedPills();
    }

    // drag & drop
    ['dragenter','dragover'].forEach(ev=> drop.addEventListener(ev, e=>{ e.preventDefault(); drop.classList.add('dragover'); }));
    ['dragleave','drop'].forEach(ev=> drop.addEventListener(ev, e=>{ e.preventDefault(); drop.classList.remove('dragover'); }));
    drop.addEventListener('drop', e=>{ if(e.dataTransfer && e.dataTransfer.files) handleFiles(e.dataTransfer.files); });
    drop.addEventListener('click', ()=> fileInput.click());
    fileInput.addEventListener('change', ()=> handleFiles(fileInput.files));

    clearBtn.addEventListener('click', ()=>{ if(!files.length) return; if(confirm('Clear all files?')){ files = []; refreshFileList(); refreshAttachedPills(); }});

    // messages
    function appendMessage(who,text,opts={}){
      const wrap = document.createElement('div');
      const bubble = document.createElement('div'); bubble.className = 'bubble ' + (who==='user'?'user':'ai');
      bubble.innerHTML = text;
      wrap.appendChild(bubble);
      const meta = document.createElement('div'); meta.className='meta'; meta.textContent = (who==='user'? 'You' : 'Henshaw\'s AI') + ' • ' + new Date().toLocaleTimeString();
      wrap.appendChild(meta);
      messages.appendChild(wrap);
      messages.scrollTop = messages.scrollHeight;
      return wrap;
    }

    function simulateAIReply(userText){
      // create a typing bubble
      const typingWrap = document.createElement('div');
      const typing = document.createElement('div'); typing.className='bubble ai';
      typing.innerHTML = `<b>Thinking</b> <span class="typing-dots"><span class="dot"></span><span class="dot"></span><span class="dot"></span></span>`;
      typingWrap.appendChild(typing);
      messages.appendChild(typingWrap);
      messages.scrollTop = messages.scrollHeight;

      // simple heuristics: if user requests summary and files exist, pretend to read files
      const readTime = Math.min(2000 + files.length * 700, 7000);
      setTimeout(()=>{
        messages.removeChild(typingWrap);
        let reply = '';
        if(/summar/i.test(userText) && files.length){
          reply = `I reviewed ${files.length} attached file${files.length>1? 's':''}. Here are quick summaries:\n`;
          files.forEach((f,i)=>{ reply += `\n${i+1}. ${f.file.name} — ${f.file.type || 'unknown'}, ${Math.round(f.file.size/1024)} KB.`; });
          reply += '\n\nTell me which file you want a deeper summary for.';
        } else if(/analyz|extract|read|parse/i.test(userText) && files.length){
          reply = 'I can extract text, find entities, or summarize tables from the attached files. What would you like me to extract?';
        } else {
          // default playful AI reply
          reply = `Nice — you said: "${userText}". I can help with that. ${files.length? 'I also have access to your attached files.' : ''}`;
        }
        appendMessage('ai',reply.replace(/\n/g,'<br/>'));
      }, readTime);
    }

    sendBtn.addEventListener('click', ()=>{
      const text = textIn.value.trim(); if(!text && !files.length) return; // nothing to send
      if(text){ appendMessage('user', text.replace(/\n/g,'<br/>')); }
      // if files attached but no text, send a default
      if(!text && files.length) appendMessage('user','[Files attached]');
      textIn.value = '';
      simulateAIReply(text || '[Files attached]');
    });

    textIn.addEventListener('keydown', (e)=>{ if(e.key==='Enter' && !e.shiftKey){ e.preventDefault(); sendBtn.click(); } });

    // small demo seed message
    setTimeout(()=> appendMessage('ai','Welcome to <b>Henshaw\'s AI</b> — upload files on the left and ask me to summarize, extract or analyze them. Try: <i>Summarize the attached files</i>.'), 600);

    // accessibility: keyboard add files via Enter on drop area
    drop.addEventListener('keydown', (e)=>{ if(e.key==='Enter' || e.key===' ') { e.preventDefault(); fileInput.click(); } });

  </script>
</body>
</html>
