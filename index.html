<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>XJTLU Friend Square</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    background: #f5f7fb;
    color: #1f2937;
  }
  .app { min-height: 100vh; }
  .view { display: none; padding: 32px; max-width: 1100px; margin: 0 auto; }
  .view.active { display: block; }

  h1 { margin-bottom: 8px; }
  .sub { color: #6b7280; margin-bottom: 24px; }

  /* Profile */
  .profile-wrap { display: grid; grid-template-columns: 1fr 320px; gap: 24px; }
  .card {
    background: #fff;
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 4px 16px rgba(0,0,0,.05);
  }
  .type-row { display: flex; gap: 12px; margin-bottom: 18px; }
  .type-btn {
    flex: 1; padding: 14px; border: 2px solid #e5e7eb; border-radius: 12px;
    background: #fff; cursor: pointer; font-size: 15px;
  }
  .type-btn.sel-cn { border-color: #ef4444; background: #fef2f2; }
  .type-btn.sel-intl { border-color: #3b82f6; background: #eff6ff; }
  label { display: block; font-size: 14px; margin: 14px 0 6px; font-weight: 600; }
  input, select, textarea {
    width: 100%; padding: 10px 12px; border: 1px solid #d1d5db;
    border-radius: 10px; font-size: 14px;
  }
  .hobby-box { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; }
  .hobby-chip {
    padding: 6px 12px; border-radius: 999px; border: 1px solid #d1d5db;
    cursor: pointer; font-size: 13px; background: #fff;
  }
  .hobby-chip.on { background: #4f46e5; color: #fff; border-color: #4f46e5; }
  .preview-card {
    border-radius: 16px; padding: 24px; color: #fff;
    background: linear-gradient(135deg, #6366f1, #8b5cf6);
    position: sticky; top: 24px; height: fit-content;
  }
  .preview-card h3 { margin-bottom: 12px; }
  .tag {
    display: inline-block; background: rgba(255,255,255,.2);
    padding: 4px 10px; border-radius: 999px; margin: 4px 4px 0 0; font-size: 12px;
  }
  .primary-btn {
    margin-top: 20px; width: 100%; padding: 13px; border: none; border-radius: 12px;
    background: #4f46e5; color: #fff; font-size: 15px; font-weight: 700; cursor: pointer;
  }

  /* Square */
  .square-header { display: flex; justify-content: space-between; align-items: center; }
  .filter-bar {
    background: #fff; border-radius: 14px; padding: 14px; margin: 18px 0;
    display: flex; gap: 12px; flex-wrap: wrap; align-items: center;
  }
  .bubble-stage {
    position: relative;
    height: 560px;
    background: #fff;
    border-radius: 18px;
    overflow: hidden;
    box-shadow: 0 4px 16px rgba(0,0,0,.05);
  }
  .bubble {
    position: absolute;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    color: #fff; font-weight: 700; cursor: pointer;
    transition: transform .15s ease;
    user-select: none;
  }
  .bubble:hover { transform: scale(1.08); z-index: 5; }
  .bubble-label {
    position: absolute; bottom: -22px; left: 50%; transform: translateX(-50%);
    font-size: 12px; color: #4b5563; white-space: nowrap;
  }

  /* Modal */
  .mask {
    display: none; position: fixed; inset: 0; background: rgba(0,0,0,.4);
    z-index: 20; align-items: center; justify-content: center;
  }
  .mask.show { display: flex; }
  .modal {
    background: #fff; width: 420px; max-width: 92vw; border-radius: 18px; padding: 26px;
  }
  .avatar {
    width: 64px; height: 64px; border-radius: 50%; color: #fff;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px; font-weight: 700; margin-bottom: 12px;
  }
  .match-score { font-size: 22px; font-weight: 800; color: #f97316; margin: 8px 0; }
  .reason { background: #fff7ed; border-radius: 10px; padding: 10px 12px; margin: 10px 0; font-size: 13px; }
  .modal-btns { display: flex; gap: 10px; margin-top: 16px; }
  .modal-btns button { flex: 1; padding: 11px; border-radius: 10px; border: none; cursor: pointer; font-weight: 600; }
  .btn-chat { background: #4f46e5; color: #fff; }
  .btn-close { background: #e5e7eb; }

  /* Chat */
  .chat-wrap { max-width: 720px; margin: 0 auto; }
  .chat-head { display: flex; align-items: center; gap: 12px; margin-bottom: 16px; }
  .back { cursor: pointer; color: #4f46e5; font-size: 14px; }
  .msg-box {
    background: #fff; border-radius: 16px; padding: 18px; height: 420px;
    overflow-y: auto; display: flex; flex-direction: column; gap: 10px;
  }
  .msg { max-width: 70%; padding: 10px 14px; border-radius: 14px; font-size: 14px; }
  .msg.me { align-self: flex-end; background: #4f46e5; color: #fff; }
  .msg.other { align-self: flex-start; background: #f1f5f9; }
  .input-row { display: flex; gap: 10px; margin-top: 12px; }
  .input-row input { flex: 1; }
  .input-row button {
    padding: 0 18px; border: none; border-radius: 10px; background: #4f46e5; color: #fff; cursor: pointer;
  }
</style>
</head>
<body>
<div class="app">

  <!-- Profile -->
  <section id="view-profile" class="view active">
    <h1>Create your profile</h1>
    <p class="sub">Tell us about yourself, then enter the friend square.</p>
    <div class="profile-wrap">
      <div class="card">
        <div class="type-row">
          <button class="type-btn" id="typeCN" onclick="pickType('chinese')">Chinese student</button>
          <button class="type-btn" id="typeIntl" onclick="pickType('international')">International student</button>
        </div>

        <label>Nickname</label>
        <input id="fName" placeholder="Your name" />

        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
          <div>
            <label>Age</label>
            <input id="fAge" type="number" value="20" />
          </div>
          <div>
            <label>Gender</label>
            <select id="fGender">
              <option>Female</option>
              <option>Male</option>
              <option>Other</option>
            </select>
          </div>
        </div>

        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
          <div>
            <label>MBTI</label>
            <select id="fMbti">
              <option>ENFP</option><option>INTJ</option><option>INFP</option>
              <option>ESTJ</option><option>ISFP</option><option>ENTP</option>
            </select>
          </div>
          <div>
            <label>Zodiac</label>
            <select id="fZodiac">
              <option>Aries</option><option>Taurus</option><option>Gemini</option>
              <option>Cancer</option><option>Leo</option><option>Virgo</option>
              <option>Libra</option><option>Scorpio</option><option>Sagittarius</option>
              <option>Capricorn</option><option>Aquarius</option><option>Pisces</option>
            </select>
          </div>
        </div>

        <label>Hobbies</label>
        <div class="hobby-box" id="hobbyBox"></div>

        <label>What are you looking for?</label>
        <textarea id="fLooking" rows="3" placeholder="e.g. looking for a language partner and someone to explore Suzhou with"></textarea>

        <button class="primary-btn" onclick="enterSquare()">Enter Friend Square</button>
      </div>

      <div class="preview-card">
        <h3>Your live card</h3>
        <div id="previewName" style="font-size:20px;font-weight:700;">Your name</div>
        <div id="previewTags"></div>
      </div>
    </div>
  </section>

  <!-- Square -->
  <section id="view-square" class="view">
    <div class="square-header">
      <h1>Friend Square</h1>
      <span id="countText" class="sub"></span>
    </div>

    <div class="filter-bar">
      <select id="filterType" onchange="renderSquare()">
        <option value="">All students</option>
        <option value="chinese">Chinese students</option>
        <option value="international">International students</option>
      </select>
      <select id="filterHobby" onchange="renderSquare()">
        <option value="">All hobbies</option>
      </select>
      <button onclick="location.hash='profile'">Edit profile</button>
    </div>

    <div class="bubble-stage" id="bubbleStage"></div>
  </section>

  <!-- Chat -->
  <section id="view-chat" class="view">
    <div class="chat-wrap">
      <div class="chat-head">
        <span class="back" onclick="location.hash='square'">← Back to square</span>
      </div>
      <h2 id="chatTitle">Chat</h2>
      <div class="msg-box" id="msgBox"></div>
      <div class="input-row">
        <input id="chatInput" placeholder="Type a message..." onkeydown="if(event.key==='Enter')sendMsg()"/>
        <button onclick="sendMsg()">Send</button>
      </div>
    </div>
  </section>
</div>

<!-- Detail modal -->
<div class="mask" id="mask">
  <div class="modal">
    <div class="avatar" id="mAvatar"></div>
    <h3 id="mName"></h3>
    <div class="match-score" id="mScore"></div>
    <div id="mTags"></div>
    <div class="reason" id="mReason"></div>
    <p id="mDesc" style="font-size:14px;color:#4b5563;"></p>
    <div class="modal-btns">
      <button class="btn-close" onclick="closeModal()">Look around</button>
      <button class="btn-chat" onclick="startChat()">Start chat</button>
    </div>
  </div>
</div>

<script>
const HOBBIES = ["music","movie","reading","travel","photography","food","sport","gaming","cooking","art","hiking","language"];

const mockUsers = [
  {id:1, type:"international", name:"Emma", age:21, gender:"Female", mbti:"ENFP", zodiac:"Aries", hobbies:["music","travel","photography"], desc:"Looking for a language partner to practice Chinese and explore Suzhou."},
  {id:2, type:"chinese", name:"Siyuan", age:22, gender:"Male", mbti:"INTJ", zodiac:"Libra", hobbies:["reading","cooking","gaming"], desc:"Want to meet international friends and improve spoken English."},
  {id:3, type:"international", name:"Lucas", age:23, gender:"Male", mbti:"ISTP", zodiac:"Taurus", hobbies:["sport","hiking","food"], desc:"I love outdoor activities and trying local food."},
  {id:4, type:"chinese", name:"Yutong", age:20, gender:"Female", mbti:"INFP", zodiac:"Pisces", hobbies:["art","music","movie"], desc:"I enjoy quiet cafes, films and drawing."},
  {id:5, type:"international", name:"Aisha", age:21, gender:"Female", mbti:"ENFJ", zodiac:"Leo", hobbies:["cooking","language","reading"], desc:"Happy to share recipes and talk about different cultures."},
  {id:6, type:"chinese", name:"Zehang", age:23, gender:"Male", mbti:"ENTP", zodiac:"Gemini", hobbies:["gaming","technology","travel"], desc:"Always ready for a trip or a deep conversation."},
  {id:7, type:"international", name:"Noah", age:22, gender:"Male", mbti:"ISFJ", zodiac:"Cancer", hobbies:["movie","food","photography"], desc:"Looking for people to watch films and take photos around the city."},
  {id:8, type:"chinese", name:"Xinyi", age:21, gender:"Female", mbti:"ESFP", zodiac:"Sagittarius", hobbies:["hiking","music","sport"], desc:"Love live music and weekend hikes."}
];

let profile = JSON.parse(localStorage.getItem("myProfile") || "null");
let selectedType = profile ? profile.type : "";
let selectedHobbies = profile ? profile.hobbies : [];
let currentUserId = null;
let activeUserId = null;

// Build hobby chips
const hobbyBox = document.getElementById("hobbyBox");
HOBBIES.forEach(h => {
  const el = document.createElement("span");
  el.className = "hobby-chip" + (selectedHobbies.includes(h) ? " on" : "");
  el.textContent = h;
  el.onclick = () => {
    if (selectedHobbies.includes(h)) selectedHobbies = selectedHobbies.filter(x => x !== h);
    else selectedHobbies.push(h);
    el.classList.toggle("on");
    updatePreview();
  };
  hobbyBox.appendChild(el);
});

// Hobby filter options
const filterHobby = document.getElementById("filterHobby");
HOBBIES.forEach(h => {
  const o = document.createElement("option");
  o.value = h; o.textContent = h;
  filterHobby.appendChild(o);
});

function pickType(t) {
  selectedType = t;
  document.getElementById("typeCN").className = "type-btn" + (t === "chinese" ? " sel-cn" : "");
  document.getElementById("typeIntl").className = "type-btn" + (t === "international" ? " sel-intl" : "");
  updatePreview();
}

function updatePreview() {
  const name = document.getElementById("fName").value || "Your name";
  document.getElementById("previewName").textContent = name;
  const tags = [selectedType, document.getElementById("fMbti").value, document.getElementById("fZodiac").value, ...selectedHobbies.slice(0,5)];
  document.getElementById("previewTags").innerHTML = tags.filter(Boolean).map(t => `<span class="tag">${t}</span>`).join("");
}

["fName","fMbti","fZodiac"].forEach(id => document.getElementById(id).addEventListener("input", updatePreview));

function calcMatch(u) {
  if (!profile) return 60;
  let score = 48;
  const reasons = [];

  if (profile.type !== u.type) {
    score += 12;
    reasons.push("Different background — good for cultural exchange");
  } else {
    score += 5;
    reasons.push("Same student type");
  }

  const common = profile.hobbies.filter(h => u.hobbies.includes(h));
  score += common.length * 11;
  if (common.length) reasons.push("You both like: " + common.join(", "));

  if (profile.mbti === u.mbti) {
    score += 9;
    reasons.push("Same MBTI: " + u.mbti);
  }

  if (Math.abs(Number(profile.age) - u.age) <= 2) {
    score += 7;
    reasons.push("Similar age");
  }

  return { score: Math.min(98, score), reasons };
}

function enterSquare() {
  profile = {
    type: selectedType,
    name: document.getElementById("fName").value.trim(),
    age: Number(document.getElementById("fAge").value),
    gender: document.getElementById("fGender").value,
    mbti: document.getElementById("fMbti").value,
    zodiac: document.getElementById("fZodiac").value,
    hobbies: selectedHobbies,
    looking: document.getElementById("fLooking").value.trim()
  };
  if (!profile.type || !profile.name) {
    alert("Please choose student type and fill in your name.");
    return;
  }
  localStorage.setItem("myProfile", JSON.stringify(profile));
  location.hash = "square";
}

function renderSquare() {
  const typeFilter = document.getElementById("filterType").value;
  const hobbyFilter = document.getElementById("filterHobby").value;
  let list = mockUsers.filter(u => {
    if (typeFilter && u.type !== typeFilter) return false;
    if (hobbyFilter && !u.hobbies.includes(hobbyFilter)) return false;
    return true;
  });

  const stage = document.getElementById("bubbleStage");
  stage.innerHTML = "";
  document.getElementById("countText").textContent = list.length + " people";

  // Simple fixed positions, no flying nodes
  const positions = [
    [12,18],[32,12],[55,20],[76,14],
    [18,55],[42,48],[66,58],[84,52]
  ];

  list.forEach((u, i) => {
    const m = calcMatch(u);
    const size = 58 + m.score * 0.75;
    const opacity = 0.42 + (m.score / 100) * 0.58;
    const hue = m.score > 75 ? 28 : m.score > 60 ? 210 : 230;
    const pos = positions[i % positions.length];

    const b = document.createElement("div");
    b.className = "bubble";
    b.style.width = size + "px";
    b.style.height = size + "px";
    b.style.left = pos[0] + "%";
    b.style.top = pos[1] + "%";
    b.style.opacity = opacity;
    b.style.background = `hsl(${hue}, 70%, ${m.score > 75 ? 62 : 55}%)`;
    b.textContent = u.name.slice(0,1);
    b.innerHTML += `<span class="bubble-label">${u.name}</span>`;
    b.onclick = () => openModal(u.id);
    stage.appendChild(b);
  });
}

function openModal(id) {
  activeUserId = id;
  const u = mockUsers.find(x => x.id === id);
  const m = calcMatch(u);
  document.getElementById("mAvatar").textContent = u.name.slice(0,1);
  document.getElementById("mAvatar").style.background = u.type === "international" ? "#3b82f6" : "#ef4444";
  document.getElementById("mName").textContent = u.name;
  document.getElementById("mScore").textContent = "Match: " + m.score + "%";
  document.getElementById("mTags").innerHTML =
    [u.type, u.mbti, u.zodiac, u.age + " y/o", ...u.hobbies]
      .map(t => `<span class="tag" style="background:#eef2ff;color:#4338ca;">${t}</span>`).join("");
  document.getElementById("mReason").innerHTML = m.reasons.map(r => "• " + r).join("<br>");
  document.getElementById("mDesc").textContent = u.desc;
  document.getElementById("mask").classList.add("show");
}

function closeModal() {
  document.getElementById("mask").classList.remove("show");
}

function startChat() {
  currentUserId = activeUserId;
  closeModal();
  location.hash = "chat";
  renderChat();
}

function messagesOf(id) {
  const all = JSON.parse(localStorage.getItem("messages") || "{}");
  return all[id] || [];
}
function saveMessages(id, msgs) {
  const all = JSON.parse(localStorage.getItem("messages") || "{}");
  all[id] = msgs;
  localStorage.setItem("messages", JSON.stringify(all));
}

function renderChat() {
  const u = mockUsers.find(x => x.id === currentUserId);
  document.getElementById("chatTitle").textContent = "Chat with " + u.name;
  const box = document.getElementById("msgBox");
  const msgs = messagesOf(currentUserId);
  if (!msgs.length) {
    msgs.push({from:"other", text:"Hi! Nice to meet you 😊"});
    saveMessages(currentUserId, msgs);
  }
  box.innerHTML = msgs.map(m =>
    `<div class="msg ${m.from === "me" ? "me" : "other"}">${m.text}</div>`
  ).join("");
  box.scrollTop = box.scrollHeight;
}

function replyFor(text) {
  const u = mockUsers.find(x => x.id === currentUserId);
  if (/你好|hi|hello/i.test(text)) return "Hi! I was just looking for someone to chat with.";
  const common = profile.hobbies.find(h => text.toLowerCase().includes(h));
  if (common) return `That sounds fun, I also like ${common}! We should do it together sometime.`;
  if (/吃|food|canteen|dinner/.test(text)) return "There is a nice place near campus, I can show you around.";
  if (/语言|中文|english|口语/.test(text)) return "I'm happy to do a language exchange with you.";
  return "That's interesting, tell me more about it.";
}

function sendMsg() {
  const input = document.getElementById("chatInput");
  const text = input.value.trim();
  if (!text) return;
  const msgs = messagesOf(currentUserId);
  msgs.push({from:"me", text});
  saveMessages(currentUserId, msgs);
  input.value = "";
  renderChat();
  setTimeout(() => {
    msgs.push({from:"other", text: replyFor(text)});
    saveMessages(currentUserId, msgs);
    renderChat();
  }, 700);
}

// Router
function route() {
  const h = location.hash.replace("#", "") || "profile";
  document.querySelectorAll(".view").forEach(v => v.classList.remove("active"));
  document.getElementById("view-" + (h === "square" || h === "chat" ? h : "profile")).classList.add("active");
  if (h === "square") renderSquare();
  if (h === "profile" && profile) {
    pickType(profile.type);
    document.getElementById("fName").value = profile.name || "";
    document.getElementById("fAge").value = profile.age || 20;
    document.getElementById("fGender").value = profile.gender || "Female";
    document.getElementById("fMbti").value = profile.mbti || "ENFP";
    document.getElementById("fZodiac").value = profile.zodiac || "Aries";
    selectedHobbies = profile.hobbies || [];
    document.querySelectorAll(".hobby-chip").forEach(chip => {
      chip.classList.toggle("on", selectedHobbies.includes(chip.textContent));
    });
    updatePreview();
  }
}
window.addEventListener("hashchange", route);

pickType(selectedType);
updatePreview();
route();
</script>
</body>
</html>
