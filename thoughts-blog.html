<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Thoughts I Should've Kept to Myself</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Abril+Fatface&family=Nunito:wght@400;700&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #ffffff;
      --bg2: #f5f5f3;
      --bg3: #eeede9;
      --text: #1a1a18;
      --text2: #5a5a56;
      --text3: #9a9a94;
      --border: rgba(0,0,0,0.12);
      --border2: rgba(0,0,0,0.22);
      --radius-md: 8px;
      --radius-lg: 12px;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #1c1c1a;
        --bg2: #262624;
        --bg3: #2e2e2b;
        --text: #f0efea;
        --text2: #a8a89e;
        --text3: #68685e;
        --border: rgba(255,255,255,0.1);
        --border2: rgba(255,255,255,0.2);
      }
    }

    body {
      font-family: 'Nunito', sans-serif;
      background: var(--bg3);
      color: var(--text);
      min-height: 100vh;
    }

    .page-wrap {
      max-width: 820px;
      margin: 0 auto;
      padding: 2.5rem 1.5rem 4rem;
    }

    /* HERO */
    .hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      margin-bottom: 3rem;
      gap: 0.5rem;
    }
    .hero svg { margin-bottom: 8px; animation: float 3s ease-in-out infinite; }
    @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }
    .hero-title {
      font-family: 'Abril Fatface', serif;
      font-size: clamp(28px, 6vw, 52px);
      font-weight: 400;
      line-height: 1.15;
      color: var(--text);
      letter-spacing: -0.5px;
    }
    .hero-subtitle {
      font-size: 15px;
      color: var(--text2);
      margin-top: 0.5rem;
      max-width: 380px;
      line-height: 1.6;
    }
    .squiggle { display: block; margin: 0.75rem auto 0; }

    /* SECTION ROW */
    .section-row { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1rem; }
    .section-label { font-size: 13px; font-weight: 700; text-transform: uppercase; letter-spacing: .08em; color: var(--text3); }

    /* BUTTONS */
    .btn-ghost {
      font-size: 12px; font-weight: 700; padding: 5px 14px;
      border-radius: 99px; border: 0.5px solid var(--border2);
      background: var(--bg2); color: var(--text2);
      cursor: pointer; display: inline-flex; align-items: center; gap: 6px;
      transition: all .12s; font-family: 'Nunito', sans-serif;
    }
    .btn-ghost:hover { border-color: var(--border2); color: var(--text); }
    .btn-ghost.active { background: #EEEDFE; color: #534AB7; border-color: #AFA9EC; }
    .btn-primary {
      background: #7F77DD; color: #EEEDFE; border: none; border-radius: 99px;
      padding: 10px 24px; font-size: 14px; font-weight: 700; cursor: pointer;
      display: inline-flex; align-items: center; gap: 8px;
      transition: background .15s; font-family: 'Nunito', sans-serif;
    }
    .btn-primary:hover { background: #534AB7; }
    .btn-cancel {
      background: none; border: 0.5px solid var(--border2); border-radius: 99px;
      padding: 10px 20px; font-size: 14px; font-weight: 700; cursor: pointer;
      color: var(--text2); display: none; font-family: 'Nunito', sans-serif;
      transition: all .12s;
    }
    .btn-cancel:hover { color: var(--text); border-color: var(--border2); }
    .btn-cancel.visible { display: inline-flex; }
    .btn-back {
      font-size: 13px; font-weight: 700; color: #534AB7; background: #EEEDFE;
      border: none; border-radius: 99px; padding: 7px 16px; cursor: pointer;
      margin-bottom: 1.5rem; font-family: 'Nunito', sans-serif;
    }
    .btn-back:hover { background: #CECBF6; }

    /* REORDER HINT */
    .reorder-hint {
      font-size: 12px; color: #534AB7; background: #EEEDFE;
      border-radius: var(--radius-md); padding: 8px 14px; margin-bottom: 1rem; display: none;
    }
    .reorder-hint.show { display: block; }

    /* POSTS GRID */
    .posts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1.25rem;
      margin-bottom: 2.5rem;
    }
    .post-card {
      background: var(--bg);
      border: 0.5px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 1.25rem 1.25rem 1rem;
      position: relative; overflow: hidden;
      transition: transform .15s, border-color .15s;
    }
    .post-card:not(.reorder-mode) { cursor: pointer; }
    .post-card:not(.reorder-mode):hover { transform: translateY(-3px); border-color: var(--border2); }
    .post-card.reorder-mode { cursor: grab; }
    .post-card.reorder-mode:hover { border-color: #AFA9EC; }
    .post-card.dragging { opacity: .5; cursor: grabbing; }
    .post-card.drag-over { border-color: #7F77DD; border-width: 1.5px; }
    .post-card::before {
      content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px;
      border-radius: var(--radius-lg) var(--radius-lg) 0 0;
    }
    .post-card.purple::before{background:#7F77DD}
    .post-card.coral::before{background:#D85A30}
    .post-card.teal::before{background:#1D9E75}
    .post-card.amber::before{background:#BA7517}
    .post-card.pink::before{background:#D4537E}
    .drag-handle { display: none; position: absolute; top: 10px; right: 10px; color: var(--text3); font-size: 18px; cursor: grab; }
    .reorder-mode .drag-handle { display: block; }

    .post-tag {
      display: inline-block; font-size: 11px; font-weight: 700;
      letter-spacing: .04em; text-transform: uppercase;
      padding: 3px 10px; border-radius: 99px; margin-bottom: 10px;
    }
    .tag-purple{background:#EEEDFE;color:#3C3489}
    .tag-coral{background:#FAECE7;color:#993C1D}
    .tag-teal{background:#E1F5EE;color:#0F6E56}
    .tag-amber{background:#FAEEDA;color:#854F0B}
    .tag-pink{background:#FBEAF0;color:#993556}

    .post-title {
      font-family: 'Abril Fatface', serif; font-size: 18px; font-weight: 400;
      line-height: 1.3; margin: 0 0 8px; color: var(--text);
    }
    .post-excerpt { font-size: 13px; color: var(--text2); line-height: 1.6; margin: 0 0 12px; }
    .post-meta { font-size: 12px; color: var(--text3); display: flex; align-items: center; gap: 6px; }
    .card-actions { margin-left: auto; display: flex; gap: 4px; }
    .card-btn {
      background: none; border: none; cursor: pointer; color: var(--text3);
      font-size: 15px; padding: 3px 5px; border-radius: 4px; transition: all .12s;
      line-height: 1;
    }
    .card-btn.edit-btn:hover { color: #534AB7; background: #EEEDFE; }
    .card-btn.del-btn:hover { color: #E24B4A; background: #FCEBEB; }

    /* EMPTY STATE */
    .empty-state {
      text-align: center; padding: 2.5rem 1rem; color: var(--text3); font-size: 14px;
      border: 0.5px dashed var(--border2); border-radius: var(--radius-lg); margin-bottom: 2rem;
    }

    /* EDITOR */
    .editor-section {
      background: var(--bg); border: 0.5px solid var(--border);
      border-radius: var(--radius-lg); padding: 1.5rem; margin-bottom: 2.5rem;
    }
    .editor-heading {
      font-family: 'Abril Fatface', serif; font-size: 20px; font-weight: 400;
      margin: 0 0 1.25rem; color: var(--text); display: flex; align-items: center; gap: 10px;
    }
    .editor-label {
      font-size: 12px; font-weight: 700; text-transform: uppercase;
      letter-spacing: .06em; color: var(--text3); margin-bottom: 6px; display: block;
    }
    .editor-row { margin-bottom: 12px; }
    input[type=text], textarea {
      width: 100%; background: var(--bg2); border: 0.5px solid var(--border);
      border-radius: var(--radius-md); padding: 8px 12px; font-size: 15px;
      color: var(--text); font-family: 'Nunito', sans-serif; outline: none;
      transition: border-color .15s;
    }
    input[type=text] { height: 38px; }
    textarea { min-height: 140px; resize: vertical; line-height: 1.7; }
    input[type=text]:focus, textarea:focus { border-color: #7F77DD; }

    .tag-select { display: flex; gap: 8px; flex-wrap: wrap; }
    .tag-btn {
      font-size: 12px; font-weight: 700; text-transform: uppercase; letter-spacing: .04em;
      padding: 5px 14px; border-radius: 99px; border: 0.5px solid var(--border2);
      background: var(--bg2); color: var(--text2); cursor: pointer; transition: all .12s;
      font-family: 'Nunito', sans-serif;
    }
    .tag-btn:hover { border-color: var(--border2); color: var(--text); }
    .tag-btn.active-purple{background:#EEEDFE;color:#3C3489;border-color:#AFA9EC}
    .tag-btn.active-coral{background:#FAECE7;color:#993C1D;border-color:#F0997B}
    .tag-btn.active-teal{background:#E1F5EE;color:#0F6E56;border-color:#5DCAA5}
    .tag-btn.active-amber{background:#FAEEDA;color:#854F0B;border-color:#EF9F27}
    .tag-btn.active-pink{background:#FBEAF0;color:#993556;border-color:#ED93B1}

    .btn-row { display: flex; gap: 10px; align-items: center; margin-top: 1.25rem; flex-wrap: wrap; }
    .save-indicator { font-size: 11px; color: var(--text3); margin-top: 8px; min-height: 16px; transition: opacity .3s; }

    .toast {
      display: none; border-radius: var(--radius-md); padding: 10px 16px;
      font-size: 14px; font-weight: 700; margin-top: 10px;
    }
    .toast.show { display: block; }
    .toast.success { background: #E1F5EE; color: #0F6E56; border: 0.5px solid #5DCAA5; }
    .toast.error { background: #FCEBEB; color: #A32D2D; border: 0.5px solid #F09595; }

    /* STORY VIEW */
    .story-view-page { display: none; }
    .story-card {
      background: var(--bg); border: 0.5px solid var(--border);
      border-radius: var(--radius-lg); padding: 1.75rem; margin-bottom: 2rem;
    }
    .story-card-title {
      font-family: 'Abril Fatface', serif; font-size: clamp(22px,4vw,30px); font-weight: 400;
      line-height: 1.2; margin: 0 0 12px; color: var(--text);
    }
    .story-card-body {
      font-size: 15px; color: var(--text2); line-height: 1.85;
      white-space: pre-wrap; margin-bottom: 1.25rem;
    }

    /* FOOTER */
    .footer-note { text-align: center; font-size: 13px; color: var(--text3); margin-top: 2rem; line-height: 1.6; }

    /* ICON FALLBACKS (simple unicode) */
    .ico { font-style: normal; }
  </style>
</head>
<body>
<div class="page-wrap">

  <!-- STORY VIEW PAGE -->
  <div class="story-view-page" id="story-view-page">
    <button class="btn-back" onclick="closeStory()">&#8592; Back to stories</button>
    <div class="story-card">
      <div id="sv-tag" style="margin-bottom:10px;"></div>
      <h2 class="story-card-title" id="sv-title"></h2>
      <div class="story-card-body" id="sv-body"></div>
      <div class="post-meta" id="sv-meta"></div>
    </div>
  </div>

  <!-- MAIN PAGE -->
  <div id="main-page">

    <div class="hero">
      <svg width="90" height="110" viewBox="0 0 90 110" xmlns="http://www.w3.org/2000/svg" aria-label="Black cat in a red and white top hat">
        <!-- hat brim -->
        <ellipse cx="45" cy="52" rx="28" ry="6" fill="#1a1a1a"/>
        <!-- hat body red -->
        <rect x="24" y="16" width="42" height="37" rx="3" fill="#cc2200"/>
        <!-- white stripes -->
        <rect x="24" y="22" width="42" height="6" fill="#ffffff"/>
        <rect x="24" y="34" width="42" height="6" fill="#ffffff"/>
        <!-- hat top -->
        <rect x="24" y="14" width="42" height="5" rx="2" fill="#1a1a1a"/>
        <!-- hat band -->
        <rect x="24" y="49" width="42" height="4" fill="#1a1a1a"/>
        <!-- cat head -->
        <ellipse cx="45" cy="74" rx="22" ry="20" fill="#1a1a1a"/>
        <!-- ears -->
        <polygon points="26,60 20,44 34,56" fill="#1a1a1a"/>
        <polygon points="64,60 70,44 56,56" fill="#1a1a1a"/>
        <polygon points="27,58 22,47 33,56" fill="#4a2a2a"/>
        <polygon points="63,58 68,47 57,56" fill="#4a2a2a"/>
        <!-- eyes -->
        <ellipse cx="37" cy="73" rx="5" ry="6" fill="#f5d000"/>
        <ellipse cx="53" cy="73" rx="5" ry="6" fill="#f5d000"/>
        <ellipse cx="37" cy="73" rx="2.5" ry="5" fill="#111111"/>
        <ellipse cx="53" cy="73" rx="2.5" ry="5" fill="#111111"/>
        <circle cx="39" cy="71" r="1.2" fill="#ffffff"/>
        <circle cx="55" cy="71" r="1.2" fill="#ffffff"/>
        <!-- nose + mouth -->
        <polygon points="45,80 42,77 48,77" fill="#cc6688"/>
        <path d="M42,81 Q45,85 48,81" fill="none" stroke="#cc6688" stroke-width="1.2" stroke-linecap="round"/>
        <!-- whiskers -->
        <line x1="23" y1="78" x2="40" y2="80" stroke="#888" stroke-width="0.8"/>
        <line x1="23" y1="82" x2="40" y2="81" stroke="#888" stroke-width="0.8"/>
        <line x1="67" y1="78" x2="50" y2="80" stroke="#888" stroke-width="0.8"/>
        <line x1="67" y1="82" x2="50" y2="81" stroke="#888" stroke-width="0.8"/>
        <!-- body + paws -->
        <ellipse cx="45" cy="100" rx="18" ry="12" fill="#1a1a1a"/>
        <ellipse cx="33" cy="108" rx="7" ry="4" fill="#1a1a1a"/>
        <ellipse cx="57" cy="108" rx="7" ry="4" fill="#1a1a1a"/>
      </svg>
      <h1 class="hero-title">Thoughts I Should've<br>Kept to Myself</h1>
      <p class="hero-subtitle">Stories from the imagination of a kid who probably thinks too much.</p>
      <svg class="squiggle" width="120" height="12" viewBox="0 0 120 12" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
        <path d="M0 6 Q10 0 20 6 Q30 12 40 6 Q50 0 60 6 Q70 12 80 6 Q90 0 100 6 Q110 12 120 6" stroke="#7F77DD" stroke-width="2.5" fill="none" stroke-linecap="round"/>
      </svg>
    </div>

    <div class="section-row">
      <p class="section-label">Stories</p>
      <button class="btn-ghost" id="reorder-toggle" onclick="toggleReorder()">&#8645; Reorder</button>
    </div>
    <div class="reorder-hint" id="reorder-hint">Drag cards to reorder — click "Done" when finished.</div>
    <div id="posts-container"></div>

    <div class="editor-section">
      <div class="editor-heading" id="editor-heading">
        <span style="font-size:22px;color:#7F77DD;" id="editor-icon">&#9998;</span>
        <span id="editor-title-text">Add a new story</span>
      </div>
      <div class="editor-row">
        <label class="editor-label" for="story-title">Story title</label>
        <input type="text" id="story-title" placeholder="Give it a great name...">
      </div>
      <div class="editor-row">
        <label class="editor-label" for="story-body">The story</label>
        <textarea id="story-body" placeholder="Once upon a time..."></textarea>
      </div>
      <div class="editor-row">
        <div class="editor-label">Genre tag</div>
        <div class="tag-select">
          <button class="tag-btn" data-tag="Adventure" data-color="purple" onclick="selectTag(this)">Adventure</button>
          <button class="tag-btn" data-tag="Sci-fi" data-color="coral" onclick="selectTag(this)">Sci-fi</button>
          <button class="tag-btn" data-tag="Comedy" data-color="teal" onclick="selectTag(this)">Comedy</button>
          <button class="tag-btn" data-tag="Mystery" data-color="amber" onclick="selectTag(this)">Mystery</button>
          <button class="tag-btn" data-tag="Feelings" data-color="pink" onclick="selectTag(this)">Feelings</button>
        </div>
      </div>
      <div class="btn-row">
        <button class="btn-primary" onclick="publishStory()">&#128218; <span id="publish-label">Publish story</span></button>
        <button class="btn-cancel" id="cancel-btn" onclick="cancelEdit()">Cancel</button>
      </div>
      <div class="save-indicator" id="save-indicator"></div>
      <div class="toast" id="toast"></div>
    </div>

  </div><!-- /main-page -->

  <div class="footer-note">Written by a kid. Typed up by a parent who tries to keep up.</div>
</div>

<script>
  const STORAGE_KEY = 'thoughtsblog-stories-v1';
  let stories = [], selectedTag = null, selectedColor = null, editingId = null, reorderMode = false, dragSrcId = null;

  function escHtml(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }
  function readTime(t){ return Math.max(1,Math.round(t.trim().split(/\s+/).length/200))+' min read'; }
  function fmtDate(){ return new Date().toLocaleDateString('en-US',{month:'short',day:'numeric',year:'numeric'}); }

  function loadStories(){
    try{ const raw=localStorage.getItem(STORAGE_KEY); stories=raw?JSON.parse(raw):[]; }
    catch(e){ stories=[]; }
    renderPosts();
  }

  function saveStories(){
    const ind=document.getElementById('save-indicator');
    ind.textContent='Saving...'; ind.style.opacity='1';
    try{
      localStorage.setItem(STORAGE_KEY, JSON.stringify(stories));
      ind.textContent='Saved!';
      setTimeout(()=>{ ind.style.opacity='0'; },1500);
    }catch(e){ ind.textContent='Could not save — storage may be full.'; }
  }

  function renderPosts(){
    const c=document.getElementById('posts-container');
    if(!stories.length){
      c.innerHTML='<div class="empty-state">No stories yet — write the first one below!</div>';
      return;
    }
    c.innerHTML='<div class="posts-grid">'+stories.map(s=>`
      <div class="post-card ${escHtml(s.color)}${reorderMode?' reorder-mode':''}" data-id="${s.id}"
        draggable="${reorderMode}"
        ondragstart="dragStart(event,${s.id})"
        ondragover="dragOver(event)"
        ondrop="dragDrop(event,${s.id})"
        ondragend="dragEnd()"
        onclick="cardClick(event,${s.id})">
        <span class="drag-handle" aria-hidden="true">&#8942;&#8942;</span>
        <span class="post-tag tag-${escHtml(s.color)}">${escHtml(s.tag)}</span>
        <h3 class="post-title">${escHtml(s.title)}</h3>
        <p class="post-excerpt">${escHtml(s.excerpt)}</p>
        <div class="post-meta">
          &#9202; ${readTime(s.body)}
          <div class="card-actions">
            <button class="card-btn edit-btn" onclick="startEdit(event,${s.id})" title="Edit story">&#9998;</button>
            <button class="card-btn del-btn" onclick="deleteStory(event,${s.id})" title="Delete story">&#128465;</button>
          </div>
        </div>
      </div>`).join('')+'</div>';
  }

  function cardClick(e,id){ if(reorderMode||e.target.closest('.card-btn'))return; openStory(id); }

  function selectTag(btn){
    document.querySelectorAll('.tag-btn').forEach(b=>b.className='tag-btn');
    selectedTag=btn.dataset.tag; selectedColor=btn.dataset.color;
    btn.classList.add('active-'+selectedColor);
  }

  function startEdit(e,id){
    e.stopPropagation();
    const s=stories.find(x=>x.id===id); if(!s)return;
    editingId=id;
    document.getElementById('story-title').value=s.title;
    document.getElementById('story-body').value=s.body;
    selectedTag=s.tag; selectedColor=s.color;
    document.querySelectorAll('.tag-btn').forEach(b=>{ b.className='tag-btn'; if(b.dataset.tag===s.tag) b.classList.add('active-'+s.color); });
    document.getElementById('editor-title-text').textContent='Edit story';
    document.getElementById('publish-label').textContent='Save changes';
    document.getElementById('cancel-btn').classList.add('visible');
    document.getElementById('editor-icon').style.color='#D85A30';
    document.getElementById('story-title').scrollIntoView({behavior:'smooth',block:'center'});
    document.getElementById('story-title').focus();
  }

  function cancelEdit(){
    editingId=null;
    document.getElementById('story-title').value='';
    document.getElementById('story-body').value='';
    selectedTag=null; selectedColor=null;
    document.querySelectorAll('.tag-btn').forEach(b=>b.className='tag-btn');
    document.getElementById('editor-title-text').textContent='Add a new story';
    document.getElementById('publish-label').textContent='Publish story';
    document.getElementById('cancel-btn').classList.remove('visible');
    document.getElementById('editor-icon').style.color='#7F77DD';
  }

  function publishStory(){
    const title=document.getElementById('story-title').value.trim();
    const body=document.getElementById('story-body').value.trim();
    if(!title||!body){ showToast('Please add a title and a story first!',true); return; }
    const tag=selectedTag||'Adventure', color=selectedColor||'purple';
    const excerpt=body.length>120?body.slice(0,117)+'...':body;
    if(editingId){
      stories=stories.map(s=>s.id===editingId?{...s,title,body,excerpt,tag,color}:s);
      showToast('Story updated!',false);
    }else{
      stories.unshift({id:Date.now(),title,excerpt,body,tag,color,date:fmtDate()});
      showToast('Story published and saved!',false);
    }
    renderPosts(); cancelEdit(); saveStories();
  }

  function deleteStory(e,id){
    e.stopPropagation();
    if(!confirm('Delete this story?')) return;
    stories=stories.filter(s=>s.id!==id);
    if(editingId===id) cancelEdit();
    renderPosts(); saveStories();
  }

  function toggleReorder(){
    reorderMode=!reorderMode;
    const btn=document.getElementById('reorder-toggle'), hint=document.getElementById('reorder-hint');
    if(reorderMode){ btn.textContent='✓ Done'; btn.classList.add('active'); hint.classList.add('show'); }
    else{ btn.innerHTML='&#8645; Reorder'; btn.classList.remove('active'); hint.classList.remove('show'); saveStories(); }
    renderPosts();
  }

  function dragStart(e,id){ dragSrcId=id; e.dataTransfer.effectAllowed='move'; setTimeout(()=>{ const el=document.querySelector(`[data-id="${id}"]`); if(el)el.classList.add('dragging'); },0); }
  function dragOver(e){ e.preventDefault(); e.dataTransfer.dropEffect='move'; document.querySelectorAll('.post-card').forEach(c=>c.classList.remove('drag-over')); e.currentTarget.classList.add('drag-over'); }
  function dragDrop(e,targetId){ e.preventDefault(); if(dragSrcId===targetId)return; const fi=stories.findIndex(s=>s.id===dragSrcId),ti=stories.findIndex(s=>s.id===targetId); if(fi<0||ti<0)return; const moved=stories.splice(fi,1)[0]; stories.splice(ti,0,moved); renderPosts(); }
  function dragEnd(){ dragSrcId=null; document.querySelectorAll('.post-card').forEach(c=>c.classList.remove('dragging','drag-over')); }

  function openStory(id){
    const s=stories.find(x=>x.id===id); if(!s)return;
    document.getElementById('sv-tag').innerHTML=`<span class="post-tag tag-${escHtml(s.color)}">${escHtml(s.tag)}</span>`;
    document.getElementById('sv-title').textContent=s.title;
    document.getElementById('sv-body').textContent=s.body;
    document.getElementById('sv-meta').textContent=`${s.date}  ·  ${readTime(s.body)}`;
    document.getElementById('story-view-page').style.display='block';
    document.getElementById('main-page').style.display='none';
    window.scrollTo(0,0);
  }

  function closeStory(){
    document.getElementById('story-view-page').style.display='none';
    document.getElementById('main-page').style.display='block';
  }

  function showToast(msg,isError){
    const t=document.getElementById('toast');
    t.textContent=msg; t.className='toast show '+(isError?'error':'success');
    setTimeout(()=>t.className='toast',2500);
  }

  loadStories();
</script>
</body>
</html>
