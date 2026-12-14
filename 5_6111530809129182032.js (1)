//!/usr/bin/env node
// lost gawd bot — multi token runner
// 13 bot instances run in parallel; every bot does the work, only one replies
// single-file deployment by design — no external state beyond state.json

const fs = require("fs");
const path = require("path");
const { execSync } = require("child_process");

// ==== LOST STATUS SERVER ====
// Render / kisi bhi host ke liye public status page. Bot isi process me chalta hai.
const http = require("http");

const STATUS_PORT = process.env.PORT || 3000;
const STATUS_START = Date.now();

function uptimeText() {
  const s = Math.floor((Date.now() - STATUS_START) / 1000);
  const d = Math.floor(s / 86400);
  const h = Math.floor((s % 86400) / 3600);
  const m = Math.floor((s % 3600) / 60);
  const sec = s % 60;
  return (d ? d + "d " : "") + (d || h ? h + "h " : "") + m + "m " + sec + "s";
}

function statusPage() {
  return `<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>LOST BOT ACTIVE</title>
<style>
  *{box-sizing:border-box}
  body{margin:0;min-height:100vh;display:flex;align-items:center;justify-content:center;
       background:#08080a;color:#fff;text-align:center;
       font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
  .box{padding:32px}
  .ring{width:64px;height:64px;margin:0 auto 28px;border-radius:50%;
        border:2px solid rgba(255,255,255,.12);border-top-color:#fff;animation:spin 1.6s linear infinite}
  @keyframes spin{to{transform:rotate(360deg)}}
  h1{font-size:clamp(26px,7vw,58px);margin:0;letter-spacing:2px;font-weight:800;
     text-shadow:0 0 30px rgba(255,255,255,.28)}
  .sub{margin:16px 0 0;opacity:.55;font-size:13px;letter-spacing:1px}
  .live{display:inline-flex;align-items:center;gap:8px;margin-top:26px;
        padding:8px 16px;border:1px solid rgba(255,255,255,.14);border-radius:999px;font-size:12px}
  .dot{width:8px;height:8px;border-radius:50%;background:#22c55e;box-shadow:0 0 10px #22c55e;
       animation:pulse 1.5s ease-in-out infinite}
  @keyframes pulse{0%,100%{opacity:1}50%{opacity:.25}}
</style>
</head>
<body>
  <div class="box">
    <div class="ring"></div>
    <h1>LOST BOT ACTIVE 🖤</h1>
    <div class="live"><span class="dot"></span>ONLINE &middot; ${uptimeText()}</div>
    <p class="sub">uptime refreshed on page load</p>
  </div>
</body>
</html>`;
}

function startStatusServer() {
  const server = http.createServer((req, res) => {
    const url = (req.url || "/").split("?")[0];
    if (url === "/health" || url === "/ping" || url === "/status") {
      res.writeHead(200, { "content-type": "application/json", "cache-control": "no-store" });
      return res.end(JSON.stringify({ status: "active", uptime: uptimeText(), pid: process.pid }));
    }
    res.writeHead(200, { "content-type": "text/html; charset=utf-8", "cache-control": "no-store" });
    res.end(statusPage());
  });

  server.on("error", (e) => {
    console.error("status server error: " + (e && e.message ? e.message : e));
  });

  server.listen(STATUS_PORT, "0.0.0.0", () => {
    console.log("🌐 status page live on port " + STATUS_PORT);
  });

  return server;
}

startStatusServer();

// ==== LOST AUTO PING ====
// Render free plan 15 min inactivity pe sleep karta hai. Ye khud ko ping karke jagta rakhta hai.
const SELF_URL =
  process.env.SELF_URL ||
  process.env.RENDER_EXTERNAL_URL ||
  "";
const PING_EVERY_MS = Number(process.env.PING_INTERVAL_MS || 10 * 60 * 1000); // default 10 min

function pingTarget() {
  if (SELF_URL) return SELF_URL.replace(/\/+$/, "") + "/health";
  return "http://127.0.0.1:" + STATUS_PORT + "/health";
}

function selfPing() {
  const target = pingTarget();
  let lib;
  try {
    lib = new URL(target).protocol === "https:" ? require("https") : require("http");
  } catch (e) {
    lib = require("http");
  }
  const req = lib.get(target, { timeout: 20000 }, (res) => {
    res.resume();
    console.log("🔁 self-ping " + res.statusCode + " " + target);
  });
  req.on("timeout", () => req.destroy());
  req.on("error", (e) => {
    console.log("self-ping fail: " + (e && e.message ? e.message : e));
  });
}

if (PING_EVERY_MS > 0) {
  setTimeout(selfPing, 30000); // pehla ping 30s baad, server up hone ke baad
  setInterval(selfPing, PING_EVERY_MS);
  console.log("⏱  auto ping on, every " + Math.round(PING_EVERY_MS / 1000) + "s -> " + pingTarget());
}
// ==== END LOST AUTO PING ====

// ==== END LOST STATUS SERVER ====


// agar package missing ho to khud install kar lo
function loadPkg(moduleName, pkgName) {
  try {
    return require(moduleName);
  } catch (e) {
    const pkg = pkgName || moduleName;
    console.log(`package missing: ${pkg}; installing...`);
    try {
      execSync(`npm install ${pkg} --no-audit --no-fund`, {
        stdio: "inherit",
        cwd: __dirname,
        timeout: 300000,
      });
      console.log(`${pkg} installed`);
      return require(moduleName);
    } catch (err) {
      console.error(`${pkg} install fail: ${err?.message || err}`);
      console.error(`khud kar lo: npm install ${pkg}`);
      process.exit(1);
    }
  }
}

// node-telegram-bot-api loader (classic 0.66 api)
const NTB_PKG = "node-telegram-bot-api";
const NTB_CLASSIC = "0.66.0";

function getBotClass() {
  let mod = null;
  try {
    mod = require(NTB_PKG);
  } catch (e) {
    console.log(`${NTB_PKG} unavailable; installing ${NTB_CLASSIC}...`);
    try {
      execSync(`npm install ${NTB_PKG}@${NTB_CLASSIC} --no-audit --no-fund`, {
        stdio: "inherit",
        cwd: __dirname,
        timeout: 300000,
      });
      mod = require(NTB_PKG);
    } catch (err) {
      console.error(`${NTB_PKG} install fail:`, err?.message || err);
      process.exit(1);
    }
  }

  const isClassic = (m) =>
    typeof m === "function" || (m && typeof m.TelegramBot === "function");

  if (!isClassic(mod)) {
    let ver = "unknown";
    try {
      ver = require(`${NTB_PKG}/package.json`).version;
    } catch (e) {}
    console.log(
      `⚠️ Installed ${NTB_PKG}@${ver} is not the classic API; installing ${NTB_CLASSIC}...`
    );
    try {
      execSync(`npm install ${NTB_PKG}@${NTB_CLASSIC} --no-audit --no-fund`, {
        stdio: "inherit",
        cwd: __dirname,
        timeout: 300000,
      });
      delete require.cache[require.resolve(NTB_PKG)];
      mod = require(NTB_PKG);
      console.log(`✅ ${NTB_PKG}@${NTB_CLASSIC} installed`);
    } catch (err) {
      console.error(`❌ downgrade failed:`, err?.message || err);
    }
  }

  const Ctor =
    typeof mod === "function" ? mod : mod && (mod.TelegramBot || mod.default);
  if (typeof Ctor !== "function") {
    console.error("❌ classic node-telegram-bot-api load fail. Export keys:", Object.keys(mod || {}));
    process.exit(1);
  }
  return Ctor;
}

const TelegramBot = getBotClass();

const _gttsModule = loadPkg("gtts");
const gTTS =
  typeof _gttsModule === "function"
    ? _gttsModule
    : _gttsModule.default || _gttsModule.gTTS || _gttsModule;

// basic config
const STATE_FILE = "state.json";
const TOKENS_FILE = "tokens.txt";
const MAX_BOTS = 20;
const START_TIME = Date.now(); // !uptime ke liye

// state file (admins, delay, nc/spam data)
let chatState = fs.existsSync(STATE_FILE)
  ? JSON.parse(fs.readFileSync(STATE_FILE))
  : {
      admins: [5596271938],
      delay: { raid: 2000, nc: 2000, vn: 2000 },
    };

// tokens seedhe yahi daal diye
const TOKENS = [
  "9060393238:AAFjxKFqWL-4MNPmDjgRSDs5M7tKjC6hzws",
    "9179743931:AAGURN7FbqC5salzqdqGz_3vjkPaTCXPRnE",
    "9055659998:AAFCE2ayUQc-Zba-OGhUbm3tec2k2d7y5gQ",
    "9148391265:AAEB05H1s0_wxTruIsXbBFzk924XRBNyGA8",
    "9245035605:AAFm2PEssaTXnMbN-VNHE7SaKPN3ITgdyV0",
];

// tokens.txt overrides the embedded token list when present
let BOT_TOKENS = TOKENS.slice(0, MAX_BOTS);
try {
  if (fs.existsSync(TOKENS_FILE)) {
    const fileTokens = fs.readFileSync(TOKENS_FILE, "utf8")
      .split(/\r?\n/)
      .map((l) => l.trim())
      .filter(Boolean)
      .slice(0, MAX_BOTS);
    if (fileTokens.length) {
      BOT_TOKENS = fileTokens;
      console.log(`🔑 ${fileTokens.length} tokens loaded from ${TOKENS_FILE}`);
    }
  }
} catch (e) {
  console.warn("tokens.txt unreadable; using embedded tokens");
}
// ==== ENV TOKENS ====
// Host ke Environment tab se tokens: BOT_TOKENS="token1,token2,token3"
// Ye sabse upar hai — embedded list aur tokens.txt dono ko override karta hai.
const ENV_TOKENS = String(process.env.BOT_TOKENS || "")
  .split(/[\s,]+/)
  .map((t) => t.trim())
  .filter(Boolean)
  .slice(0, MAX_BOTS);

if (ENV_TOKENS.length) {
  BOT_TOKENS = ENV_TOKENS;
  console.log(`🔑 ${ENV_TOKENS.length} tokens loaded from BOT_TOKENS env`);
} else {
  console.log(`🔑 ${BOT_TOKENS.length} embedded/file tokens ready`);
}
// ==== END ENV TOKENS ====

// help panel sections
const SECTIONS = {
  nc: {
    title: "👑 NC",
    lines: [
      "{prefix}nc text1 | text2   — custom title loop",
      "{prefix}kengnc Target      — keng NC mode",
      "{prefix}lostnc Target      — lost NC mode",
      "{prefix}spmnc Target       — NC + spam combo",
      "{prefix}dspmnc             — stop spmnc",
      "{prefix}lordnc Target      — lord NC mode",
      "{prefix}baapnc Target      — baap NC mode",
      "{prefix}crashnc Target     — crash NC mode",
      "{prefix}gawdnc Target      — gawd NC mode",
      "{prefix}fastnc Target      — fast NC mode",
      "{prefix}addnewnc name| {emoji} {target} text — add NC mode",
      "{prefix}delnewnc name       — remove NC mode",
      "{prefix}listnc               — list NC modes",
      "{prefix}addnewspam name| {target} {emoji} text — add spam",
      "{prefix}delnewspam name       — remove spam",
      "{prefix}listnewspam           — list spam commands",
      "{prefix}dnc                — stop NC loop",
      "{prefix}gkengnc Target     — keng NC, all chats",
      "{prefix}glostnc Target     — lost NC, all chats",
      "{prefix}glordnc Target     — lord NC, all chats",
      "{prefix}gcrashnc Target    — crash NC, all chats",
      "{prefix}ggawdnc Target     — gawd NC, all chats",
      "{prefix}gfastnc Target     — fast NC, all chats",
      "{prefix}gspmnc Target      — spmnc, all chats",
      "{prefix}gdspmnc            — stop spmnc, all chats",
    ],
  },
  spam: {
    title: "💥 SPAM",
    lines: [
      "{prefix}cfspam (reply)     — forward spam, all bots",
      "{prefix}dcfspam            — stop forward spam",
      "{prefix}lostspam Target    — Lost spam loop",
      "{prefix}kengspam Target    — Keng spam loop",
      "{prefix}pollspam Target    — random poll spam",
      "{prefix}dpollspam          — stop poll spam",
      "{prefix}pollstop           — stop poll spam",
      "{prefix}pollspamnc Target  — poll + lordnc combo",
      "{prefix}dpollspamnc        — stop pollspamnc",
      "{prefix}gpollspam Target   — poll spam, all chats",
      "{prefix}gdpollspam         — stop poll spam, all chats",
      "{prefix}gpollspamnc Target — pollspamnc, all chats",
      "{prefix}gdpollspamnc       — stop pollspamnc, all chats",
      "{prefix}glostspam Target   — lost spam, all chats",
      "{prefix}gkengspam Target   — keng spam, all chats",
      "{prefix}raid Target        — reply-raid on target",
      "{prefix}draid              — stop raid",
      "{prefix}dspam              — stop spam loops",
    ],
  },
  mods: {
    title: "🔨 MOD",
    lines: [
      "{prefix}promote <reply/id/@user>  — grant admin rights",
      "{prefix}demote <reply/id/@user>   — revoke rights",
      "{prefix}promoteall                — promote all sudo users",
      "{prefix}promotebots               — promote all bots",
      "{prefix}promoteme                 — promote owner",
      "{prefix}upall                     — promote all bots",
      "{prefix}nuke                      — stop this chat",
      "{prefix}dall                      — stop all chats",
    ],
  },
  tools: {
    title: "🛠 TOOLS",
    lines: [
      "{prefix}start                — welcome panel",
      "{prefix}h                    — welcome panel",
      "{prefix}help                 — section panel",
      "{prefix}menu                 — full command list",
      "{prefix}ping                 — latency check",
      "{prefix}uptime               — runtime",
      "{prefix}status               — system status",
      "{prefix}test                 — diagnostics",
      "{prefix}check                — diagnostics",
      "{prefix}bots                 — list bots",
      "{prefix}group                — list saved chats",
      "{prefix}groups               — list saved chats",
      "{prefix}link                 — this chat invite link",
      "{prefix}glink                — all chats invite links",
      "{prefix}save (reply)         — store media",
      "{prefix}gsave (reply)        — store media, all chats",
      "{prefix}clear                — clear stored media",
      "{prefix}gclear               — clear media, all chats",
      "{prefix}setmenupic (reply)   — panel media",
      "{prefix}resetmenupic         — clear panel media",
      "{prefix}pfp                  — pfp control panel",
      "{prefix}gpfp                 — pfp control, all chats",
      "{prefix}dpfp                 — stop pfp loop",
      "{prefix}gdpfp                — stop pfp loop, all chats",
      "{prefix}setbotname <name>    — bot name + emoji",
      "{prefix}reversebotname       — restore bot name",
      "{prefix}setbotabout <text>   — bot about",
      "{prefix}reversebotabout      — restore bot about",
      "{prefix}setbotdesc <text>    — bot description",
      "{prefix}reversebotdesc       — restore bot description",
      "{prefix}setbotpfp (reply)    — bot profile photo",
      "{prefix}reversebotpfp        — restore bot photo",
    ],
  },
  leave: {
    title: "🚪 LEAVE",
    lines: [
      "{prefix}leave   — all bots leave this chat",
      "{prefix}gleave  — all bots leave all chats",
    ],
  },
  global: {
    title: "🌐 GLOBAL ",
    lines: [
      "{prefix}gkengnc Target   — keng NC, all chats",
      "{prefix}glostnc Target   — lost NC, all chats",
      "{prefix}glordnc Target   — lord NC, all chats",
      "{prefix}gcrashnc Target  — crash NC, all chats",
      "{prefix}ggawdnc Target   — gawd NC, all chats",
      "{prefix}gfastnc Target   — fast NC, all chats",
      "{prefix}gspmnc Target    — spmnc, all chats",
      "{prefix}gdspmnc          — stop spmnc, all chats",
      "{prefix}glostspam Target — lost spam, all chats",
      "{prefix}gkengspam Target — keng spam, all chats",
      "{prefix}gpromote Target  — promote, all chats",
      "{prefix}gdemote Target   — demote, all chats",
      "{prefix}gstopall         — stop everything, all chats",
    ],
  },
  settings: {
    title: "⏳ SETTINGS",
    lines: [
      "{prefix}delay <raid|nc|vn|cf> <ms|s> — set loop speed",
      "{prefix}sudo <reply/id/@user>   — add sudo",
      "{prefix}rmsudo <reply/id/@user> — remove sudo",
      "{prefix}listsudo                — sudo list with names",
      "{prefix}sudolist                — sudo list with names",
      "{prefix}prefix <char>           — set default prefix",
      "{prefix}setprefix <char>        — set default prefix",
      "{prefix}o                       — optimize and persist",
      "{prefix}optimize                — optimize and persist",
      "{prefix}vn <text>               — voice note loop",
      "{prefix}dvn                     — stop voice loop",
    ],
  },
};

const PANEL_TEXT =
  "🕸️ *LOST GAWD — COMMAND PANEL* 🕸️\n"

// small-caps glyph map used by every outgoing string
// italic glyphs — first letter of every word is uppercase, the rest lowercase
const IT_UP = "𝐴𝐵𝐶𝐷𝐸𝐹𝐺𝐻𝐼𝐽𝐾𝐿𝑀𝑁𝑂𝑃𝑄𝑅𝑆𝑇𝑈𝑉𝑊𝑋𝑌𝑍";
const IT_LOW = "𝑎𝑏𝑐𝑑𝑒𝑓𝑔ℎ𝑖𝑗𝑘𝑙𝑚𝑛𝑜𝑝𝑞𝑟𝑠𝑡𝑢𝑣𝑤𝑥𝑦𝑧";

function sc(text) {
  return String(text).replace(/[A-Za-z]+/g, (word) => {
    const upper = [...IT_UP];
    const lower = [...IT_LOW];
    let out = upper[word[0].toLowerCase().charCodeAt(0) - 97] || word[0];
    for (let i = 1; i < word.length; i++) {
      const c = word[i].toLowerCase().charCodeAt(0) - 97;
      out += c >= 0 && c < 26 ? lower[c] : word[i];
    }
    return out;
  });
}

// convert to small caps while leaving commands, links, tags and code untouched
function fontText(text) {
  if (typeof text !== "string" || !text) return text;
  const keep = [];
  const stash = (m) => {
    keep.push(m);
    return `\u0001${keep.length - 1}\u0001`;
  };

  // {prefix} placeholder -> default prefix
  let src = text.split("{prefix}").join(defaultPrefix());

  let out = src
    .replace(/<[^<>]*>/g, stash)                       // html tags
    .replace(/```[\s\S]*?```/g, stash)                 // code blocks
    .replace(/`[^`]*`/g, stash)                        // inline code
    .replace(/\[[^\]]*\]\([^)]*\)/g, stash)           // markdown links
    .replace(/https?:\/\/[^\s)]+/g, stash)              // urls
    .replace(/tg:\/\/[^\s)]+/g, stash)                 // tg links
    // command tokens are rewritten with the active prefix
    .replace(/(^|[\s(>"'])([!.\-~√/+$])([a-zA-Z]\w*)/g, (m, pre, _pfx, name) =>
      pre + stash(defaultPrefix() + name)
    )
    .replace(/@\w+/g, stash);                           // @usernames

  out = sc(out);
  return out.replace(/\u0001(\d+)\u0001/g, (_, i) => keep[Number(i)]);
}

function mainKb() {
  const rows = [];
  const entries = Object.entries(SECTIONS);
  for (let i = 0; i < entries.length; i += 2) {
    const row = entries.slice(i, i + 2).map(([key, sec]) => ({
      text: sc(sec.title),
      callback_data: `sec:${key}`,
    }));
    rows.push(row);
  }
  rows.push([{ text: "❌ ᴄʟᴏꜱᴇ", callback_data: "close" }]);
  return rows;
}

// wrap command in backticks — one tap copies it
function codeLine(line) {
  const idx = line.indexOf("—");
  if (idx === -1) return "`" + line.trim() + "`";
  const cmd = line.slice(0, idx).trim();
  const desc = line.slice(idx).trim();
  return "`" + cmd + "`  " + desc;
}

// full status report — every subsystem, every tracked chat, every loop
function statusChunks(limit = 3000) {
  const ids = chatIds();
  const data = ids.map((id) => ({ id, cs: chatState[id] || {} }));
  const groups = data.filter((c) => c.cs.type === "group" || c.cs.type === "supergroup").length;
  const channels = data.filter((c) => c.cs.type === "channel").length;

  const botsLive = BOTS.filter((b) => b.botInfo?.username).length;
  const botsFlooded = BOTS.filter((b) => ids.some((id) => isFlooded(b, id))).length;

  const count = (fn) => data.filter(fn).length;
  const ncChats = count((c) => c.cs.nc?.texts?.length || c.cs.nc?.mode);
  const spamChats = count((c) => c.cs.spam?.texts?.length);
  const raidChats = count((c) => c.cs.raid);
  const vnChats = count((c) => c.cs.vn?.text);
  const pollspamChats = count((c) => c.cs.pollspam?.active);
  const pollspamncChats = count((c) => c.cs.pollspamnc?.active);
  const spmncChats = count((c) => c.cs.spmnc?.active);
  const cfspamChats = count((c) => c.cs.cfspam?.active);
  const pfpChats = count((c) => c.cs.pfp?.active);

  const ncModes = Object.keys(customModes());
  const spamCmds = Object.keys(customSpams());
  const sudoIds = Array.isArray(chatState.sudo) ? chatState.sudo : [];
  const delay = chatState.delay || {};
  const ms = (v, d) => `${Number(v) || d}ms`;

  const taskLabel = (cs) => {
    const t = [];
    if (cs.nc?.texts?.length || cs.nc?.mode) t.push("Nc");
    if (cs.spam?.texts?.length) t.push("Spam");
    if (cs.raid) t.push("Raid");
    if (cs.vn?.text) t.push("Vn");
    if (cs.pollspam?.active) t.push("Pollspam");
    if (cs.pollspamnc?.active) t.push("Pollspamnc");
    if (cs.spmnc?.active) t.push("Spmnc");
    if (cs.cfspam?.active) t.push("Cfspam");
    if (cs.pfp?.active) t.push("Pfp");
    return t.length ? t.join(", ") : "—";
  };

  const lines = [];
  lines.push("🕸️ *STATUS* 🕸️");
  lines.push("──────────────────");
  lines.push(`🤖 Bots: ${BOTS.length} | Live: ${botsLive} | Flooded: ${botsFlooded}`);
  lines.push(`👥 Chats: ${ids.length} | Groups: ${groups} | Channels: ${channels}`);
  lines.push(`⏱ Uptime: ${formatUptime()}`);
  lines.push("");
  lines.push("🤖 *BOTS*");
  lines.push("──────────────────");
  for (const b of BOTS) {
    const handle = b.botInfo?.username ? `@${b.botInfo.username}` : `Bot ${b.botIndexId}`;
    const flood = ids.some((id) => isFlooded(b, id)) ? "Flooded" : "Active";
    lines.push(`• ${b.botIndexId}: ${handle} | ${flood}`);
  }
  lines.push("");
  lines.push("⚡ *ACTIVE TASKS*");
  lines.push("──────────────────");
  lines.push(`NC: ${ncChats} | Spam: ${spamChats} | Raid: ${raidChats} | VN: ${vnChats}`);
  lines.push(`Pollspam: ${pollspamChats} | PollspamNC: ${pollspamncChats}`);
  lines.push(`SpmNC: ${spmncChats} | CFSpam: ${cfspamChats} | PFP: ${pfpChats}`);
  lines.push("");
  lines.push("📋 *CHATS*");
  lines.push("──────────────────");
  for (const c of data) {
    const kind = c.cs.type === "channel" ? "Channel" : "Group";
    lines.push(`• ${c.id} (${kind}) — ${taskLabel(c.cs)}`);
  }
  lines.push("");
  lines.push("🛠 *CUSTOM*");
  lines.push("──────────────────");
  lines.push(`NC modes: ${ncModes.length}/${CUSTOMNC_LIMIT}${ncModes.length ? " (" + ncModes.slice(0, 6).join(", ") + ")" : ""}`);
  lines.push(`Spam cmds: ${spamCmds.length}${spamCmds.length ? " (" + spamCmds.slice(0, 6).join(", ") + ")" : ""}`);
  lines.push("");
  lines.push("⏱ *DELAYS*");
  lines.push("──────────────────");
  lines.push(`Raid: ${ms(delay.raid, 2000)} | Nc: ${ms(delay.nc, 2000)} | Ncfast: ${ms(delay.ncfast, 80)}`);
  lines.push(`Vn: ${ms(delay.vn, 2000)} | Cf: ${ms(delay.cf, 1000)} | Pfp: ${ms(delay.pfp, 10000)}`);
  lines.push("");
  lines.push(`👑 Owner: ${ownerId()} | Sudo: ${sudoIds.length}`);
  lines.push("");
  lines.push(`↩️ _${sc("back")}: Back button_`);

  // italic glyphs double the width of ASCII letters — chunk against that size
  const expanded = (str) => str.length + (str.match(/[A-Za-z]/g) || []).length;

  const chunks = [];
  let buf = "";
  for (const line of lines) {
    if (buf && expanded(buf + line) > limit) { chunks.push(buf.trimEnd()); buf = ""; }
    buf += line + "\n";
  }
  if (buf.trim()) chunks.push(buf.trimEnd());

  // keep every follow-up page readable
  if (chunks.length > 1) {
    for (let i = 1; i < chunks.length; i++) {
      chunks[i] = `🕸️ *STATUS* (cont.)\n──────────────────\n${chunks[i]}`;
    }
  }
  return chunks;
}

function secText(key) {
  const sec = SECTIONS[key];
  if (!sec) return null;
  const pfx = defaultPrefix();
  let body = sec.lines.map((l) => `➪ ${codeLine(l)}`).join("\n");
  // user-defined NC and spam commands are appended to their sections automatically
  if (key === "nc") {
    for (const line of customModeLines()) body += `\n➪ ${line}`;
  }
  if (key === "spam") {
    for (const line of customSpamLines()) body += `\n➪ ${line}`;
  }
  return withPrefix(
    `*${sc(sec.title)}*\n──────────────────\n${body}\n\n↩️ _${sc("back")}: Back button_`
  );
}

function allCmds() {
  const parts = ["🕸️ *LOST GAWD — FULL COMMAND LIST* 🕸️"];
  for (const sec of Object.values(SECTIONS)) {
    parts.push("");
    parts.push(`*${sec.title}*`);
    parts.push("──────────────────");
    for (const line of sec.lines) parts.push(`➪ ${codeLine(line)}`);
    if (sec === SECTIONS.nc) {
      for (const line of customModeLines()) parts.push(`➪ ${line}`);
    }
    if (sec === SECTIONS.spam) {
      for (const line of customSpamLines()) parts.push(`➪ ${line}`);
    }
  }
  return withPrefix(parts.join("\n"));
}

function allCmdChunks(limit = 3000) {
  const text = allCmds();
  const chunks = [];
  let buf = "";
  for (const line of text.split("\n")) {
    if ((buf + line + "\n").length > limit) {
      chunks.push(buf.trimEnd());
      buf = "";
    }
    buf += line + "\n";
  }
  if (buf.trim()) chunks.push(buf.trimEnd());
  return chunks;
}

function backKb() {
  return [[{ text: "⬅ ʙᴀᴄᴋ", callback_data: "back" }]];
}



// title-mode text banks
const KENGNC_EMOJIS = ["🌟","💫","✨","🌈","🦋","🌸","🎀","🕊️","🌺","🌷","🌠","☄️","👾","💢","🕸️","🗿","💸","🔮","📿","🚬","🫪","🔥","🥀","💀","🖤","👑","🕸️","🥀","⚔️","🩸","🌪️","🎭","🔮","⛓️","💣","🦇","🪓","👁️","🛸","❄️","🪐","❄️","🐠","🧊","🐊","☃️","☀️","🌬️","💨","🌫️","","🥶","🧊","🌨️","🌤️","🌍"];
const KENGNC_WORDS = ["𝐅ꫀꫀ𝗟 𝐘ꪮꪊ𝗥 𝐂ꫝᴜ𝗗ᴀɪ"];
const KENGNC_PATTERN = "⪻{emoji}⪼ {target} {word} ⪻{emoji}⪼ " + "𒐫𒐫𒐫𒐫💙".repeat(80);

const LOSTNC_EMOJIS = ["🎀", "👑", "😂", "🤪", "👻", "❤️", "🌺", "🧊", "✅", "😹", "😻", "💦", "🤍", "🖤", "🤎", "💜", "💙", "❤️", "🧡", "💛", "💚", "💦", "🧑🏻‍✈️", "👮🏻", "🧑🏻‍🎓", "🦋", "🐳", "🎚️", "💸", "🕯️", "❔", "❌", "⚕️", "➿", "✖️", "➰", "™️", "💠", "♻️", "🈲", "🈹", "🈵", "🈴", "㊗️", "‼️", "??", "🍧", "🍭", "🐙", "🍃", "🤸🏻", "🤷🏻", "😱", "🤣", "👾", "💤", "💢", "♥️", "💟", "❄️", "🐕", "🕸️", "🍥", "🚙", "🚗", "🚐", "🚚", "🚜", "🚌", "🔫", "🎛️", "🪙", "🖱️", "🪢"];
const LOSTNC_WORDS = ["ƝƊ ƲƝƘЄ ӇƠⱮƖЄƧ ƘƖ Ɱƛ ƦƝƊƖ"];
const LOSTNC_PATTERN = "𓏲 ๋࣭ ࣪˖{target}  {word} " + "𒄡{emoji}".repeat(28);

const SPMNC_EMOJIS = ["🎀", "👑", "😂", "🤪", "👻", "❤️", "🌺", "🧊", "✅", "😹", "😻", "💦", "🤍", "🖤", "🤎", "💜", "💙", "❤️", "🧡", "💛", "💚", "💦", "🧑🏻‍✈️", "👮🏻", "🧑🏻‍🎓", "🦋", "🐳", "🎚️", "💸", "🕯️", "❔", "❌", "⚕️", "➿", "✖️", "➰", "™️", "💠", "♻️", "🈲", "🈹", "🈵", "🈴", "㊗️", "‼️", "🍡", "🍧", "🍭", "🐙", "🍃", "🤸🏻", "🤷🏻", "😱", "🤣", "👾", "💤", "💢", "♥️", "💟", "❄️", "🐕", "🕸️", "🍥", "🚙", "🚗", "🚐", "🚚", "🚜", "🚌", "🔫", "🎛️", "🪙", "🖱️", "🪢"];
const SPMNC_WORDS = [" ƲƬӇ ƤƛƖƦ ƤƘƊ ӇƲⱮƛƦE","ƝƳ ƝƳ ⱮE ƘƲƇӇ ƝƳ JƛƝƬƛ ƁƧ  ƘƖ Ɱƛ ƦƝƊƳ EƳ"," ƲƬӇ ƘE ƁƛƖƬӇ ƦƝƊƘ"," ƬEƦƖ Ɱƛ ƘƖ ƇӇƲƬ ⱮE ƛƛƓ ʟƛƓƛ ƊƲƝƓƛ ⱮƇ"," ƬEƦƖ ⱮƠⱮ ƦƝƊƳ"," ƬEƦƖ Ɱƛ ƘƠ ƇӇƠƊƲƝ"," JӇƛƬƲ ƧƛʟE ƁƛƛƤ ʟƠƓ ƧE ʟƛƊӇEƓƛ?"];
const SPMNC_PATTERN = "{emoji} {target} {word} {emoji}";

// spam line templates
const KENG_LINE = "𓆩{emoji}𓆪 {target} 𝗖ʜᴜᴘ 𝗥ɴᴅʏᴋ 𝗞ᴏɴᴇ 𝗠ᴇɪɴ 𝗕ᴀɪᴛʜ 𓆩{emoji}𓆪";
const LOST_LINE = " 𓊈 {emoji} 𓊉 {target} #ₜₑᵣᵢ #ₘₐₐ #CₕₒDₖₑ #Gₐₜₐᵣ #Bₐₙₐ #DᵢYₐ  𓊈 {emoji} 𓊉";

const KENGSPAM_TEXTS = [Array(10).fill(KENG_LINE).join("\n\n\n\n")];
const LOSTSPAM_TEXTS = [Array(40).fill(LOST_LINE).join("\n\n\n\n")];

// lord nc — fixed text, {target} + lambe repeat
const LORDNC_EMOJIS = ["🎀", "👑", "😂", "🤪", "👻", "❤️", "🌺", "🧊", "✅", "😹", "😻", "💦", "🤍", "🖤", "🤎", "💜", "💙", "❤️", "🧡", "💛", "💚", "💦", "🧑🏻‍✈️", "👮🏻", "🧑🏻‍🎓", "🦋", "🐳", "🎚️", "💸", "🕯️", "❔", "❌", "⚕️", "➿", "✖️", "➰", "™️", "💠", "♻️", "🈲", "🈹", "🈵", "🈴", "㊗️", "‼️", "??", "🍧", "🍭", "🐙", "🍃", "🤸🏻", "🤷🏻", "😱", "🤣", "👾", "💤", "💢", "♥️", "💟", "❄️", "🐕", "🕸️", "🍥", "🚙", "🚗", "🚐", "🚚", "🚜", "🚌", "🔫", "🎛️", "🪙", "🖱️", "🪢"];
const LORDNC_WORDS = ["ƲƬӇ ƤƛƖƦ ƤƘƊ ӇƲⱮƛƦƐ"];
const LORDNC_TAIL = "𒐫👑".repeat(30) + "VI" + "𒐫👻".repeat(30);
const LORDNC_PATTERN = "{emoji} {target} {word} {emoji} " + LORDNC_TAIL;

// baap nc — 〘emoji〙target 𝐂𝐇𝐔𝐏 𝐑𝐔𝐍𝐃𝐘𝐊𝐄 + lambe repeat
const BAAPNC_EMOJIS = ["👑", "🔥", "💀", "⚡", "🩸", "🕸️", "🥀", "🌪️", "💥", "🖤"];
const BAAPNC_WORDS = ["𝘊𝘏𝘜𝘗 𝘙𝘕𝘋𝘐𝘒𝘌"];
const BAAPNC_TAIL = "𒈙𒈙𒈙👑".repeat(30);
const BAAPNC_PATTERN = "{emoji} {target} {word} " + BAAPNC_TAIL;

// crash nc — target + heart emoji ka lamba repeat
const CRASHNC_EMOJIS = ["❤", "🧡", "💛", "💚", "💙", "💜", "🖤", "🤍", "🤎"];
const CRASHNC_WORDS = ["crash"];
const CRASHNC_PATTERN =
  "{target}" +
  "{emoji}꧅".repeat(25) +
  "\n" +
  "꧅{emoji}".repeat(16) +
  "꧅";

// gawd nc — heart emoji + fixed line + lambe repeat
const GAWDNC_EMOJIS = ["❤", "🧡", "💛", "💚", "💙", "💜", "🖤", "🤍", "🤎"];
const GAWDNC_WORDS = ["gawd"];
const GAWDNC_PATTERN =
  "{emoji} {target} ʙᴀᴀᴘ ʙɴᴀᴋᴇ ʜᴏꜱᴛ ᴋʀᴡᴀᴇɢᴀ ᶜʰᵘᵈ ᵗᵐᵏᶜ 👻 " +
  "𒈙𒈙𒈙👾𒈙𒈙𒈙👻".repeat(11);

// fast nc — 𝙈𝙄𝙇𝙀 𝘼𝙆𝙀𝙇𝙄 𝙅𝙐𝙏𝙀 ... + 🐤 blocks
const FASTNC_EMOJIS = ["❤", "🧡", "💛", "💚", "💙", "💜", "🖤", "🤍", "🤎"];
const FASTNC_WORDS = ["fast"];
const FASTNC_PATTERN =
  "{emoji} {target} 𝙈𝙄𝙇𝙀 𝘼𝙆𝙀𝙇𝙄 𝙅𝙐𝙏𝙀 𝙈𝘼𝘼𝙍𝙊 𝘿𝘼𝙄𝙇𝙔🐤" + "𒈙𒈙𒈙🐤".repeat(18);

// render target in bold unicode
const BOLD_UP = "𝐀𝐁𝐂𝐃𝐄𝐅𝐆𝐇𝐈𝐉𝐊𝐋𝐌𝐍𝐎𝐏𝐐𝐑𝐒𝐓𝐔𝐕𝐖𝐗𝐘𝐙";
const BOLD_LOW = "𝐚𝐛𝐜𝐝𝐞𝐟𝐠𝐡𝐢𝐣𝐤𝐥𝐦𝐧𝐨𝐩𝐪𝐫𝐬𝐭𝐮𝐯𝐰𝐱𝐲𝐳";
const BOLD_NUM = "𝟎𝟏𝟐𝟑𝟒𝟓𝟔𝟕𝟖𝟗";

function boldUnicode(text) {
  return String(text || "")
    .split("")
    .map((ch) => {
      const c = ch.charCodeAt(0);
      if (c >= 65 && c <= 90) return [...BOLD_UP][c - 65];
      if (c >= 97 && c <= 122) return [...BOLD_LOW][c - 97];
      if (c >= 48 && c <= 57) return [...BOLD_NUM][c - 48];
      return ch;
    })
    .join("");
}


const SPMNC_LONG_LINES = [
  "NAME ƲƬӇ ƤƛƖƦ ƤƘƊ ӇƲⱮƛƦE",
  "ƝƳ ƝƳ ⱮE ƘƲƇӇ ƝƳ JƛƝƬƛ ƁƧ NAME ƘƖ Ɱƛ ƦƝƊƳ EƳ",
  "NAME ƲƬӇ ƘE ƁƛƖƬӇ ƦƝƊƘ",
  "NAME ƬEƦƖ Ɱƛ ƘƖ ƇӇƲƬ ⱮE ƛƛƓ ʟƛƓƛ ƊƲƝƓƛ ⱮƇ",
  "NAME ƬEƦƖ ⱮƠⱮ ƦƝƊƳ",
  "NAME ƬEƦƖ Ɱƛ ƘƠ ƇӇƠƊƲƝ",
  "NAME JӇƛƬƲ ƧƛʟE ƁƛƛƤ ʟƠƓ ƧE ʟƛƊӇEƓƛ?",
];

const SPMNC_LONG = SPMNC_LONG_LINES.map((line) =>
  Array(40).fill(line).join("\n\n\n\n\n\n")
);

const POLLSPAM_QUESTIONS_LIST = [
  "ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?",
];

const POLLSPAM_OPTIONS_LIST = [
  "ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?", "ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?","ᴛᴇʀɪ ᴍᴀᴀ sᴀᴛʀᴀɴɢɪ ʀᴜɴᴅʏ?",
  
];

const POLLSPAM_EMOJI_LIST = ["🎀", "👑", "😂", "🤪", "👻", "❤️", "🌺", "🧊", "✅", "😹", "😻", "💦", "🤍", "🖤", "🤎", "💜", "💙", "❤️", "🧡", "💛", "💚", "💦", "🧑🏻‍✈️", "👮🏻", "🧑🏻‍🎓", "🦋", "🐳", "🎚️", "💸", "🕯️", "❔", "❌", "⚕️", "➿", "✖️", "➰", "™️", "💠", "♻️", "🈲", "🈹", "🈵", "🈴", "㊗️", "‼️", "??", "🍧", "🍭", "🐙", "🍃", "🤸🏻", "🤷🏻", "😱", "🤣", "👾", "💤", "💢", "♥️", "💟", "❄️", "🐕", "🕸️", "🍥", "🚙", "🚗", "🚐", "🚚", "🚜", "🚌", "🔫", "🎛️", "🪙", "🖱️", "🪢"];

const POLLSPAM_QUESTION_STYLE = "{target} {q} {emoji}";
const POLLSPAM_OPTION_STYLE = "{target} {o} {emoji}";

// Telegram limits: 10 options, 300-char question, 100-char option
const POLL_MAX_OPTIONS = 10;
const POLL_ANONYMOUS = true;   // poll anonymous rahega
const POLL_MULTIPLE = false;   // ek hi option choose hoga

function pickOne(list) {
  return list[Math.floor(Math.random() * list.length)];
}

function cut(text, max) {
  return text.length <= max ? text : text.slice(0, max);
}

// build one poll from random question and options
function makePoll(target) {
  // target is rendered in small caps
  const t = sc(target || "Target");
  const fill = (style, word) =>
    style
      .split("{target}").join(t)
      .split("{q}").join(word)
      .split("{o}").join(word)
      .split("{emoji}").join(pickOne(POLLSPAM_EMOJI_LIST));

  const question = cut(fill(POLLSPAM_QUESTION_STYLE, pickOne(POLLSPAM_QUESTIONS_LIST)), 300);

  const pool = [...POLLSPAM_OPTIONS_LIST];
  const options = [];
  const used = new Set();
  const want = Math.min(20, POLL_MAX_OPTIONS, Math.max(pool.length, 10));

  for (let i = 0; i < want; i++) {
    let word = pool.length ? pool.splice(Math.floor(Math.random() * pool.length), 1)[0] : "option";
    let opt = cut(fill(POLLSPAM_OPTION_STYLE, word), 100);

    // Telegram rejects duplicate options — force uniqueness
    let n = 1;
    while (used.has(opt)) {
      n++;
      opt = cut(fill(POLLSPAM_OPTION_STYLE, word) + ` ${n}`, 100);
    }
    used.add(opt);
    options.push(opt);
  }
  return { question, options };
}



function modeTexts(emojis, words, target, pattern, count = 8) {
  const out = [];
  for (let i = 0; i < count; i++) {
    const e = emojis[i % emojis.length] || "";
    const w = words[i % words.length] || "";
    const raw = (pattern || "{target} {word} {emoji}")
      .split("{target}").join(target)
      .split("{word}").join(w)
      .split("{emoji}").join(e);
    out.push(raw);
  }
  return out;
}

// fresh random emoji and word each call
function randModeText(emojis, words, target, pattern) {
  const e = pickOne(emojis) || "";
  const w = pickOne(words) || "";
  const raw = (pattern || "{target} {word} {emoji}")
    .split("{target}").join(target)
    .split("{word}").join(w)
    .split("{emoji}").join(e);
  return raw;
}

// pfp selection state per chat
const pfpSel = new Map();

// pfp control keyboard: per-bot toggles plus bulk actions
// panel media attached to start/help
function menuPic() {
  return chatState.menupic || null;
}

async function sendPanel(bot, chatId, text, kb, replyTo) {
  const pic = menuPic();
  if (!pic?.file) {
    return send(bot, chatId, text, replyTo, { reply_markup: { inline_keyboard: kb } });
  }
  const opts = {
    caption: text,
    parse_mode: "Markdown",
    reply_markup: { inline_keyboard: kb },
    disable_web_page_preview: true,
  };
  try {
    if (pic.kind === "video") return await bot.sendVideo(chatId, pic.file, opts);
    if (pic.kind === "animation") return await bot.sendAnimation(chatId, pic.file, opts);
    return await bot.sendPhoto(chatId, pic.file, opts);
  } catch (e) {
    return send(bot, chatId, text, replyTo, { reply_markup: { inline_keyboard: kb } });
  }
}

function pfpKeyboard(chatId, prefix = "pfp") {
  const sel = pfpSel.get(chatId) || new Set();
  const rows = [];
  BOTS.forEach((b, i) => {
    const name = b.botInfo?.username ? "@" + b.botInfo.username : `bot ${i + 1}`;
    const mark = sel.has(i) ? "✅" : "▫️";
    rows.push([{ text: `${mark} ${name}`, callback_data: `${prefix}:s:${i}` }]);
  });
  rows.push([
    { text: "☑️ SELECT ALL", callback_data: `${prefix}:a` },
    { text: "⬜ NONE", callback_data: `${prefix}:n` },
  ]);
  rows.push([
    { text: "🚀 LAUNCH", callback_data: `${prefix}:g` },
    { text: "🛑 STOP", callback_data: `${prefix}:x` },
  ]);
  return rows;
}

function pfpPanelText(chatId) {
  const isGlobal = chatId === "global";
  const cs = isGlobal
    ? {
        pfpFile: chatIds().some((id) => chatState[id]?.pfpFile),
        pfp: { active: chatIds().some((id) => chatState[id]?.pfp?.active) },
      }
    : chatState[chatId] || {};
  const sel = pfpSel.get(chatId) || new Set();
  const saved = cs.pfpFile ? "saved ✅" : "stored ❌";
  return (
    `🖼 PFP LOOP${isGlobal ? " — ALL CHATS" : ""}\n` +
    `pic: ${saved}\n` +
    `selected bots: ${sel.size}/${BOTS.length}\n` +
    `loop: ${cs.pfp?.active ? "on" : "off"}\n\n` +
    "Select targets, then launch."
  );
}

// groups and channels only — private chats are never targeted
function isGroupOrChannel(id, cs) {
  const type = cs && cs.type;
  if (type) return type === "group" || type === "supergroup" || type === "channel";
  return Number(id) < 0;
}

function chatIds() {
  return Object.keys(chatState)
    .filter(
      (k) =>
        !["admins", "delay", "sudo", "sudoNames", "prefix"].includes(k) &&
        /^-?\d+$/.test(k)
    )
    .filter((k) => isGroupOrChannel(k, chatState[k]))
    .map(Number);
}

// 20 unique emoji rotating arrays for multi-bot identification
const EMOJIS = [
  ["😹","🕸️","😁","🧊","🌊"], ["🤩","✨","🙀","💦","😩"], ["🫣","🌪️","👻","👽","🌀"],
  ["🌬️","⚡","🌠","🕷️","🦋"], ["❤️","💙","💚","💛","💜"], ["🍻","🦖","🦅","🐉","🪼"],
  ["🌍","🌎","🌏","🌌","🪐"], ["🍕","🍔","🍟","🌭","🥪"], ["🎧","🎸","🥃","🍺","🥤"],
  ["🚀","✈️","🚁","🤧","😈"], ["🪄","🧿","🔮","✨","🌟"], ["🦄","🌈","🎠","🧸","💫"],
  ["🐱","🐶","🐼","🦊","🦁"], ["🍩","🍪","🍰","🧁","🍫"], ["📚","📝","🧠","🔖","📖"],
  ["🏀","⚽","🏈","🎯","🥊"], ["💻","🖱️","⌨️","🧩","📡"], ["🌿","🍃","🌸","🌺","🌼"],
  ["🏝️","🗺️","🏔️","🌋","🏕️"], ["🎮","🕹️","👾","🧩","🛸"]
];

// All 45 original high-velocity string tracks
const RAID_LINES = [
  "𝙇𝙐𝙉𝘿 𝘾𝙃𝙐𝙎  🥶➿🩵 𝙈𝘼𝘿𝘼𝙍𝘾𝙃𝙊𝘿 ",
    "Sawal mt puch tery ma k bosda 😹🖕🏻",
    "Are try maa ka bosda 🤢᭄᭄᭄ 🌟 𝙇𝙐𝙉𝘿 𝘾𝙃𝙐𝙎 🤪᭄᭄",
    "fyter bnege langde madarchod 😂💥",
    "𝟏𝐱 𝐀ɴ𝐘 𝐂ʜ𝐋 𝐏ɪʟʟ𝐄 𝐍ᴏᴛ𝐈 𝐂ʟᴀɪ𝐌 𝐊ᴀ𝐑 🩷🩵🩶",
    "try maa > Mia Khalifa 🥵💯",
    "baap se fyt krega 😂😂 ?",
    "ATMKBFJ 🥀",
    "Mᴀᴀ Kᴇ Sᴀᴛʜ bhen ᗷᕼI ᥴᕼꪊ໓ ᭙ꫝꪶi 🤢🔥",
    "Teri maa ko Gachar Gachar codunga 😹❌🔥",
    "रंडीꪻ ♡︎ 🎀",
    "𝐓𝐆 𝐅𝐘𝐓𝐄𝐑 𝐁𝐍𝐄𝐆𝐀 ?? 𝐂𝐇𝐎𝐃𝐔 𝐓𝐄𝐑𝐈 𝐌𝐀𝐀 😂😂",
    "𝐓𝐎𝐓𝐋𝐄 𝐓𝐌𝐊𝐂 𝐌𝐄 𝐁𝐎𝐌𝐁 𝐅𝐄𝐊𝐃𝐔 💣💥",
    "Ｔᴏʜᴀʀ Ｍᴀɪʏᴀ Ｃʜᴀɪʏᴀ Ｃʜᴀɪʏᴀ 🤢🔥🤢🔥",
    " 𝙏𝙚𝙧𝙞 𝙢𝙖𝙖 𝙠𝙚 𝙗𝙝𝙤𝙨𝙙𝙚 𝙢𝙚 𝙡𝙖𝙩 𝙥𝙙𝙚𝙣𝙜𝙚 𝙗𝙝𝙤𝙩 𝙩𝙚𝙯 👻💥",
    "🦅🔥 Tᴇʀɪ 🦅🔥 Mᴀᴀ 🦅🔥 Rɴᴅɪ 🦅🔥",
    "कि बेहन 𝗧𝗔𝗞𝗟𝗜 💙",
    "𝗚𝗨𝗟𝗔𝗠 🥱👞",
    "ʙꪊʟʟꪗ केन्द्र ᥫ😂᭄",
    "तेरी माँ कि 𝘾ʜᴜᴛ में જ⁀➴🧨᭄",
    "𝘙𝘈𝘕𝘋 𝘽𝙃𝙀𝙀𝙆 𝙈𝘼𝙉𝙂 😹😹",
    "𝙎𝙐𝙋𝙋𝙊𝙍𝙏 𝙇𝘼 🤲🏿",
    "Bol ＬＯＳＴ  ᴅꫝᴅᴅꪗ ❤‍🩹",
    "༆🤮꧂तेरी मांँ 売春婦 ᥫ😆᭄",
    "𝘽𝘼𝙐𝙉𝙀 मादरचोद ꧁🤮꧂",
    "𝐓𝐌𝐊𝐁 😹🔥😹🔥",
];

const BOTS = [];

// Full absolute permission block configuration for admin calls
const DEMOTE_RIGHTS = {
  can_change_info: false, can_delete_messages: false, can_invite_users: false,
  can_restrict_members: false, can_pin_messages: false, can_promote_members: false,
};

// per-bot emoji used by setbotname
const BOTNAME_EMOJIS = ["❤", "🧡", "💛", "💚", "💙", "💜", "🖤", "🤍", "🤎", "❤‍🔥"];

// palette for user-defined NC modes
// maximum number of user-defined NC modes
const CUSTOMNC_LIMIT = 50;

const CUSTOMNC_EMOJIS = ["❤", "🧡", "💛", "💚", "💙", "💜", "🖤", "🤍", "🤎"];

const FULL_RIGHTS = {
  can_manage_chat: true, can_post_messages: false, can_edit_messages: false,
  can_delete_messages: true, can_manage_video_chats: true, can_restrict_members: true,
  can_promote_members: true, can_change_info: true, can_invite_users: true,
  can_pin_messages: true, can_manage_topics: true
};


// rights the bot itself holds in this chat — never request more than that
async function ownRights(bot, chatId) {
  try {
    const me = await bot.getChatMember(chatId, bot.botInfo.id);
    if (!me) return null;
    if (me.status === "creator") {
      return { ...FULL_RIGHTS, can_post_messages: true, can_edit_messages: true };
    }
    if (me.status !== "administrator") return null;
    if (!me.can_promote_members) return null;

    const rights = {};
    for (const key of Object.keys(FULL_RIGHTS)) {
      if (me[key] === true) rights[key] = true;
    }
    return Object.keys(rights).length ? rights : null;
  } catch (e) {
    return null;
  }
}

// promote with the bot's own rights; falls back to FULL_RIGHTS if lookup fails
async function promoteWithOwnRights(bot, chatId, userId, fallback = FULL_RIGHTS) {
  const rights = (await ownRights(bot, chatId)) || fallback;
  await bot.promoteChatMember(chatId, userId, rights);
  return rights;
}
// internals & engine helpers
// prune stale state
function optimizeState() {
  const before = process.memoryUsage().heapUsed;
  let cleaned = 0;

  // dedupe sudo ids and drop invalid entries
  if (Array.isArray(chatState.sudo)) {
    const uniq = [];
    for (const id of chatState.sudo) {
      const n = Number(id);
      if (Number.isFinite(n) && !uniq.includes(n)) uniq.push(n);
      else cleaned++;
    }
    chatState.sudo = uniq;
  }

  // drop cached names whose id left the sudo list
  if (chatState.sudoNames) {
    const keep = new Set(chatState.sudo || []);
    for (const key of Object.keys(chatState.sudoNames)) {
      if (!keep.has(Number(key))) {
        delete chatState.sudoNames[key];
        cleaned++;
      }
    }
  }

  // drop chats with no active task
  for (const key of Object.keys(chatState)) {
    if (["admins", "delay", "sudo", "sudoNames", "prefix", "menupic", "botprofile", "customnc", "customspam"].includes(key)) continue;
    const cs = chatState[key];
    if (!cs || typeof cs !== "object") {
      delete chatState[key];
      cleaned++;
      continue;
    }
    const empty =
      !cs.nc?.texts?.length &&
      !cs.spam?.texts?.length &&
      !cs.raid &&
      !cs.vn?.text &&
      !cs.pollspam?.active &&
      !cs.pollspamnc?.active &&
      !cs.spmnc?.active &&
      !cs.cfspam?.active &&
      !cs.pfp?.active;
    if (empty && Object.keys(cs).length === 0) {
      delete chatState[key];
      cleaned++;
    }
  }

  saveState();

  if (global.gc) {
    try { global.gc(); } catch (e) {}
  }

  const after = process.memoryUsage().heapUsed;
  return {
    cleaned,
    before: Math.round(before / 1048576),
    after: Math.round(after / 1048576),
    chats: chatIds().length,
    bots: BOTS.length,
  };
}

// active prefix shown across menus
// registry of implemented commands
const KNOWN_CMDS = new Set([
  "!bots",
  "!addnewnc",
  "!delnewnc",
  "!addnewspam",
  "!delnewspam",
  "!listnewspam",
  "!listnc",
  "!check",
  "!dall",
  "!delay",
  "!demote",
  "!dnc",
  "!dpollspam",
  "!dpollspamnc",
  "!draid",
  "!dspam",
  "!dspmnc",
  "!dvn",
  "!gdemote",
  "!gdpollspam",
  "!gdpollspamnc",
  "!gdspmnc",
  "!gkengnc",
  "!gkengspam",
  "!gleave",
  "!glink",
  "!glordnc",
  "!glostnc",
  "!glostspam",
  "!gpollspam",
  "!gpollspamnc",
  "!gpromote",
  "!group",
  "!groups",
  "!gspmnc",
  "!gstopall",
  "!h",
  "!help",
  "!baapnc",
  "!crashnc",
  "!gawdnc",
  "!fastnc",
  "!gfastnc",
  "!ggawdnc",
  "!gcrashnc",
  "!save",
  "!setmenupic",
  "!setbotname",
  "!reversebotname",
  "!setbotpfp",
  "!reversebotpfp",
  "!setbotabout",
  "!reversebotabout",
  "!setbotdesc",
  "!reversebotdesc",
  "!resetmenupic",
  "!gsave",
  "!gpfp",
  "!gdpfp",
  "!gclear",
  "!pfp",
  "!dpfp",
  "!clear",
  "!gbaapnc",
  "!kengnc",
  "!kengspam",
  "!leave",
  "!link",
  "!listsudo",
  "!lordnc",
  "!lostnc",
  "!lostspam",
  "!cfspam",
  "!dcfspam",
  "!menu",
  "!nc",
  "!nuke",
  "!o",
  "!optimize",
  "!ping",
  "!pollspam",
  "!pollspamnc",
  "!pollstop",
  "!prefix",
  "!promote",
  "!promoteall",
  "!promoteme",
  "!promotebots",
  "!raid",
  "!rmsudo",
  "!setprefix",
  "!spmnc",
  "!start",
  "!status",
  "!sudo",
  "!sudolist",
  "!test",
  "!upall",
  "!uptime",
  "!vn"
]);

// ── user-defined NC modes ────────────────────────────────
// stored as: chatState.customnc = { party: { pattern } }
function customModes() {
  return chatState.customnc || {};
}

// resolve a typed command to a stored custom mode name
// (both "party" and "partync" work for a mode registered as either)
function resolveCustomName(cmd) {
  const name = String(cmd).replace(/^!/, "").toLowerCase();
  const modes = customModes();
  if (Object.prototype.hasOwnProperty.call(modes, name)) return name;
  if (name.endsWith("nc") && Object.prototype.hasOwnProperty.call(modes, name.slice(0, -2))) {
    return name.slice(0, -2);
  }
  if (Object.prototype.hasOwnProperty.call(modes, name + "nc")) return name + "nc";
  return null;
}

function isCustomMode(cmd) {
  return resolveCustomName(cmd) !== null;
}

// custom templates can be long — keep titles inside Telegram's 128-char limit
function fitTitle(text, limit = 128) {
  const t = String(text || "");
  if (t.length <= limit) return t;
  let out = t.slice(0, limit);
  // never cut in the middle of an emoji
  const last = out.charCodeAt(out.length - 1);
  if (last >= 0xd800 && last <= 0xdbff) out = out.slice(0, -1);
  return out;
}

// NC state for a custom mode inside one chat
function customNcState(name, target, pattern) {
  return {
    texts: modeTexts(CUSTOMNC_EMOJIS, [name], target, pattern),
    mode: {
      emojis: CUSTOMNC_EMOJIS,
      words: [name],
      target,
      pattern,
      round: null,
      step: 0,
      custom: true,
    },
  };
}

// start a custom NC mode in the current chat
async function startCustomMode(bot, chatId, cmd, args, msg) {
  const name = resolveCustomName(cmd);
  const mode = name && customModes()[name];
  if (!mode?.pattern) return false;

  const target = args.join(" ").trim() || "Target";
  chatState[chatId].nc = customNcState(name, target, mode.pattern);
  saveState();
  await send(bot, chatId, `✅ ${name.toUpperCase()} started on ${escapeMarkdown(target)}`, msg);
  return true;
}

// start a custom NC mode across every tracked chat
async function startCustomModeGlobal(bot, chatId, cmd, args, msg) {
  const name = resolveCustomName(cmd);
  const mode = name && customModes()[name];
  if (!mode?.pattern) return false;

  const target = args.join(" ").trim() || "Target";
  const ids = chatIds();
  for (const id of ids) {
    chatState[id] = chatState[id] || {};
    chatState[id].nc = customNcState(name, target, mode.pattern);
  }
  saveState();
  await send(bot, chatId, `✅ ${name.toUpperCase()} in ${ids.length} chats`, msg);
  return true;
}

// help lines for every custom mode, local and global
function customModeLines() {
  const pfx = defaultPrefix();
  const lines = [];
  for (const [name, mode] of Object.entries(customModes())) {
    const label = name.endsWith("nc") ? name : name + "nc";
    lines.push("`" + `${pfx}${label} Target` + "`  — Custom Nc Mode");
    lines.push("`" + `${pfx}g${label} Target` + "`  — Custom Nc Mode, All Chats");
  }
  return lines;
}
// help lines for every custom mode, local and global
function customModeLines() {
  const pfx = defaultPrefix();
  const lines = [];
  for (const [name, mode] of Object.entries(customModes())) {
    const label = name.endsWith("nc") ? name : name + "nc";
    lines.push("`" + `${pfx}${label} Target` + "`  — Custom Nc Mode");
    lines.push("`" + `${pfx}g${label} Target` + "`  — Custom Nc Mode, All Chats");
  }
  return lines;
}

// ── user-defined spam commands ───────────────────────────
// stored as: chatState.customspam = { mms|{target} {emoji} text }
function customSpams() {
  return chatState.customspam || {};
}

// resolve a typed command to a stored spam name ("mms" or "mmsspam")
function resolveSpamName(cmd) {
  const name = String(cmd).replace(/^!/, "").toLowerCase();
  const spams = customSpams();
  if (Object.prototype.hasOwnProperty.call(spams, name)) return name;
  if (name.endsWith("spam") && Object.prototype.hasOwnProperty.call(spams, name.slice(0, -4))) {
    return name.slice(0, -4);
  }
  if (Object.prototype.hasOwnProperty.call(spams, name + "spam")) return name + "spam";
  return null;
}

function isCustomSpam(cmd) {
  return resolveSpamName(cmd) !== null;
}

// build the spam text bank: 40 copies of the line, trimmed to stay sendable
function customSpamTexts(line) {
  const sep = "\n\n\n\n \n\n\n";
  const maxLen = 4000;
  const repeats = Math.max(1, Math.min(40, Math.floor(maxLen / (line.length + sep.length))));
  return [Array(repeats).fill(line).join(sep)];
}

// start a custom spam command in the current chat
async function startCustomSpam(bot, chatId, cmd, args, msg) {
  const name = resolveSpamName(cmd);
  const spam = name && customSpams()[name];
  if (!spam?.line) return false;

  const target = args.join(" ").trim() || "Target";
  const line = spam.line.split("{target}").join(target);
  chatState[chatId].spam = { texts: customSpamTexts(line), target };
  saveState();
  await send(bot, chatId, `✅ ${name.toUpperCase()} SPAM STARTED`, msg);
  return true;
}

// start a custom spam command across every tracked chat
async function startCustomSpamGlobal(bot, chatId, cmd, args, msg) {
  const name = resolveSpamName(cmd);
  const spam = name && customSpams()[name];
  if (!spam?.line) return false;

  const target = args.join(" ").trim() || "Target";
  const line = spam.line.split("{target}").join(target);
  const ids = chatIds();
  for (const id of ids) {
    chatState[id] = chatState[id] || {};
    chatState[id].spam = { texts: customSpamTexts(line), target };
  }
  saveState();
  await send(bot, chatId, `✅ ${name.toUpperCase()} SPAM IN ${ids.length} CHATS`, msg);
  return true;
}

// help lines for every custom spam command, local and global
function customSpamLines() {
  const pfx = defaultPrefix();
  const lines = [];
  for (const [name, spam] of Object.entries(customSpams())) {
    lines.push("`" + `${pfx}${name}spam` + "`  — Custom Spam");
    lines.push("`" + `${pfx}g${name}spam` + "`  — Custom Spam, All Chats");
    void spam;
  }
  return lines;
}

function defaultPrefix() {
  return chatState.prefix || "!";
}

// apply the active prefix to menu text
function withPrefix(text) {
  const p = defaultPrefix();
  if (!text || p === "!") return text;
  return String(text).replace(/(^|[\s(])!(?=[a-zA-Z])/g, (m, pre) => pre + p);
}

function saveState() {
  try { fs.writeFileSync(STATE_FILE, JSON.stringify(chatState, null, 2)); } catch (e) {}
}

// dedupe so one update triggers a single blast
const raidFired = new Map();

// auth messages
// non-sudo reply — har baar alag emoji
const NON_SUDO_BODY =
  "𝐎ɴʟʏ ʟᴏsᴛ ɢᴏᴅ \n 𝐇ᴀꜱ 𝐀ᴜᴛʜᴏʀɪᴛʏ 𝐓ᴏ 𝐅ᴜᴄᴋ 𝐘ᴏᴜʀ 𝐌ᴏᴍ";

// pick a random emoji from the palette
// profile photo upload — bytes must be re-uploaded, file_id cannot be reused
async function fetchFileBuffer(bt, fileId) {
  const link = await bt.getFileLink(fileId);
  const res = await fetch(link);
  if (!res.ok) throw new Error("download failed");
  return Buffer.from(await res.arrayBuffer());
}

async function uploadProfilePhoto(bt, buffer, kind) {
  const fd = new FormData();
  if (kind === "animated") {
    fd.append("photo", JSON.stringify({ type: "animated", animation: "attach://animation" }));
    fd.append("animation", new Blob([buffer], { type: "video/mp4" }), "photo.mp4");
  } else {
    fd.append("photo", JSON.stringify({ type: "static", photo: "attach://photo" }));
    fd.append("photo", new Blob([buffer], { type: "image/jpeg" }), "photo.jpg");
  }
  const res = await fetch(`https://api.telegram.org/bot${bt.token}/setMyProfilePhoto`, {
    method: "POST",
    body: fd,
  });
  const json = await res.json().catch(() => ({}));
  if (!json.ok) throw new Error(json.description || `http ${res.status}`);
  return true;
}

function randomEmoji() {
  return BOTNAME_EMOJIS[Math.floor(Math.random() * BOTNAME_EMOJIS.length)];
}

function nonSudoMsg() {
  const emoji = BOTNAME_EMOJIS[Math.floor(Math.random() * BOTNAME_EMOJIS.length)];
  return `${NON_SUDO_BODY} 𓆩${emoji}𓆪`;
}

const NON_OWNER_MSG = "🚫 ᴏɴʟʏ ꜱᴇʀᴠᴇʀ ᴏᴡɴᴇʀ ᴄᴀɴ ᴜꜱᴇ ᴛꜱ ꜱʜʏᴛ ¡!";

// owner = chatState.admins[0] (hardcoded 5596271938)
function ownerId() {
  return Number((chatState.admins && chatState.admins[0]) || 5596271938);
}

function isOwner(userId) {
  return !!userId && Number(userId) === ownerId();
}

function isAdmin(userId) {
  if (!userId) return false;
  return !!((chatState.admins && chatState.admins.includes(Number(userId))) || (chatState.sudo && chatState.sudo.includes(Number(userId))));
}

function mentionFromUserObj(user) {
  if (!user) return "User";
  const exactName = [user.first_name, user.last_name].filter(Boolean).join(" ") || user.username || "User";
  return `[${escapeMarkdown(exactName)}](tg://user?id=${user.id})`;
}

function escapeMarkdown(text) {
  return String(text).replace(/([_\*\[\]\(\)\~\>\<\#\+\-\=\|\{\}\.\!`])/g, "\\$1");
}

function parseUserRefArg(arg) {
  if (!arg) return null;
  const md = arg.match(/^\[(.+?)\]\(tg:\/\/user\?id=(\d+)\)$/);
  if (md) return { id: Number(md[2]), nameText: md[1] };
  if (/^\d+$/.test(arg)) return { id: Number(arg), nameText: null };
  if (arg.startsWith("@")) return { id: null, nameText: arg };
  return null;
}

async function send(bot, chatId, text, replyToMsg, opts = {}) {
  const options = Object.assign({ parse_mode: "Markdown" }, opts);
  try {
    if (replyToMsg?.message_id) options.reply_to_message_id = replyToMsg.message_id;
    return await bot.sendMessage(chatId, text, options);
  } catch (err) {
    try {
      const { reply_to_message_id, ...fallback } = options;
      return await bot.sendMessage(chatId, text, fallback);
    } catch (e) {}
  }
}

// entity safety: never let a malformed tag reach the API
const OK_TAG =
  /<\/?(b|strong|i|em|u|ins|s|strike|del|code|pre|a|tg-spoiler|blockquote)(\s[^<>]*)?>/gi;

function isHtml(pm) {
  return !!pm && String(pm).toLowerCase() === "html";
}

function fixHtml(text) {
  if (typeof text !== "string" || !text) return text;
  const tags = [];
  let out = text.replace(OK_TAG, (m) => {
    tags.push(m);
    return `\u0000${tags.length - 1}\u0000`;
  });
  out = out
    .replace(/&(?!(amp|lt|gt|quot|#\d+);)/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
  return out.replace(/\u0000(\d+)\u0000/g, (_, i) => tags[Number(i)]);
}

const TAG_RE = /<\/?[a-zA-Z][^<>]{0,40}>/g;

// neutralise tags so Markdown mode cannot 400 either
function cleanTags(text) {
  if (typeof text !== "string" || !text) return text;
  const tags = [];
  let out = text.replace(OK_TAG, (m) => {
    tags.push(m);
    return `\u0000${tags.length - 1}\u0000`;
  });
  out = out.replace(TAG_RE, (m) => m.slice(1, -1));
  out = out.replace(/\u0000(\d+)\u0000/g, (_, i) => tags[Number(i)]);
  return out;
}

function plainText(text) {
  if (typeof text !== "string") return text;
  return text.replace(/<[^<>]*>/g, "");
}

function isEntityErr(err) {
  return /can't parse entities|unsupported start tag|can't find end tag|parse entities/i.test(
    String(err?.message || err?.description || "")
  );
}

// wrap every send/edit method
// guard the send/edit surface of each bot instance
// an unescaped display name otherwise triggers a 400
// sudo target nikaalo — reply > id > @username
async function resolveSudoTarget(bot, msg, args, chatId) {
  const replied = msg.reply_to_message?.from;
  if (replied) {
    const name = [replied.first_name, replied.last_name].filter(Boolean).join(" ") ||
      (replied.username ? "@" + replied.username : String(replied.id));
    return { id: Number(replied.id), name };
  }
  const raw = (args[0] || "").trim();
  if (!raw) return null;
  if (/^-?\d+$/.test(raw)) {
    const id = Number(raw);
    let name = String(id);
    try {
      const chat = await bot.getChat(id);
      name = [chat.first_name, chat.last_name].filter(Boolean).join(" ") ||
        (chat.username ? "@" + chat.username : String(id));
    } catch (e) {}
    return { id, name };
  }
  if (raw.startsWith("@")) {
    try {
      const chat = await bot.getChat(raw);
      const id = Number(chat.id);
      if (!Number.isFinite(id)) return null;
      const name = [chat.first_name, chat.last_name].filter(Boolean).join(" ") || raw;
      return { id, name };
    } catch (e) {
      return null;
    }
  }
  return null;
}

// ── flood guard ──────────────────────────────────────────
// per bot ek queue + min gap, aur 429 aane par retry_after ka wait
const BOT_MIN_GAP = 40;          // ek bot se max ~25 calls/sec
const chatFloodUntil = new Map(); // "botId:chatId" -> timestamp

function botKey(bot) {
  return String(bot?.botInfo?.id || bot?.token || "bot");
}

function floodKey(bot, chatId) {
  return `${botKey(bot)}:${String(chatId)}`;
}

// is this bot rate-limited in this chat?
function isFlooded(bot, chatId) {
  const until = chatFloodUntil.get(floodKey(bot, chatId));
  return !!until && Date.now() < until;
}

// find a bot that is not rate-limited for this chat
function pickFreeBot(chatId, startIdx = 0) {
  for (let n = 0; n < BOTS.length; n++) {
    const bt = BOTS[(startIdx + n) % BOTS.length];
    if (!isFlooded(bt, chatId)) return { bot: bt, index: (startIdx + n) % BOTS.length };
  }
  return null;
}

function floodDelay(err) {
  const d = String(err?.message || err?.description || "");
  const m = d.match(/retry after (\d+)/i) || d.match(/"retry_after":(\d+)/);
  if (m) return Number(m[1]) * 1000;
  if (/429|too many requests|flood/i.test(d)) return 5000;
  return 0;
}


// serialise calls per bot
function paceBot(bot) {
  if (!bot.__pace) {
    bot.__pace = { chain: Promise.resolve(), last: 0 };
  }
  const p = bot.__pace;
  p.chain = p.chain.then(async () => {
    const gap = Date.now() - p.last;
    if (gap < BOT_MIN_GAP) {
      await new Promise((r) => setTimeout(r, BOT_MIN_GAP - gap));
    }
    p.last = Date.now();
  });
  return p.chain;
}

// run the call, honour retry_after on 429, then retry once
async function floodSafe(bot, chatId, fn) {
  if (chatId && isFlooded(bot, chatId)) return null;

  for (let attempt = 0; attempt < 2; attempt++) {
    try {
      await paceBot(bot);
      return await fn();
    } catch (e) {
      const wait = floodDelay(e);
      if (!wait) throw e;
      if (chatId) chatFloodUntil.set(floodKey(bot, chatId), Date.now() + wait);
      if (attempt === 0) {
        await new Promise((r) => setTimeout(r, Math.min(wait, 3000)));
      } else {
        return null;
      }
    }
  }
  return null;
}

function patchBot(bot) {
  if (!bot || bot.__hardened) return bot;
  bot.__hardened = true;

  const METHODS = [
    "sendMessage", "editMessageText", "editMessageCaption", "editMessageReplyMarkup",
    "sendPhoto", "sendVideo", "sendDocument", "sendAnimation",
    "sendAudio", "sendVoice", "sendSticker", "copyMessage",
    "setChatDescription", "pinChatMessage", "forwardMessage",
  ];

  // the first string argument of these methods is a file id or url — leave it untouched
  const MEDIA_METHODS = new Set([
    "sendPhoto", "sendVideo", "sendDocument", "sendAnimation",
    "sendAudio", "sendVoice", "sendSticker", "copyMessage",
  ]);

  for (const name of METHODS) {
    const orig = bot[name];
    if (typeof orig !== "function") continue;

    bot[name] = async function (...args) {
      const opts = args.find(
        (a) => a && typeof a === "object" && !Array.isArray(a) && !Buffer.isBuffer(a)
      );
      // escape in HTML mode, strip tags otherwise
      const html = opts && isHtml(opts.parse_mode);
      const isMedia = MEDIA_METHODS.has(name);

      // 1) entity safety, 2) small caps font
      for (let i = 0; i < args.length; i++) {
        if (typeof args[i] !== "string") continue;
        // never rewrite file ids, urls or paths
        if (isMedia && i === 1) continue;
        if (isMedia && /^(https?:|file:|attach:|\/|\w+:\/\/|[\w-]{10,})/i.test(args[i]) && i <= 2) continue;
        args[i] = html ? fixHtml(args[i]) : cleanTags(args[i]);
        args[i] = fontText(args[i]);
      }
      if (opts && typeof opts.caption === "string") {
        opts.caption = html ? fixHtml(opts.caption) : cleanTags(opts.caption);
        opts.caption = fontText(opts.caption);
      }

      try {
        return await floodSafe(bot, typeof args[0] === "number" || typeof args[0] === "string" ? args[0] : null, () =>
          orig.apply(bot, args)
        );
      } catch (err) {
        if (!isEntityErr(err)) throw err;
        // on a parse failure, resend as plain text
        console.log("Parse failure, retrying as plain text:", name);
        if (opts) {
          delete opts.parse_mode;
          if (typeof opts.caption === "string") opts.caption = plainText(opts.caption);
        }
        for (let i = 0; i < args.length; i++) {
          if (typeof args[i] !== "string") continue;
          if (isMedia && i === 1) continue;
          args[i] = plainText(args[i]);
        }
        return await floodSafe(bot, typeof args[0] === "number" || typeof args[0] === "string" ? args[0] : null, () =>
          orig.apply(bot, args)
        );
      }
    };
  }

  // transport layer — every API call passes through here
  if (typeof bot._request === "function" && !bot.__transportHardened) {
    bot.__transportHardened = true;
    const origRequest = bot._request.bind(bot);

    const fix = (opts, mode) => {
      if (!opts) return;
      for (const k of ["form", "json", "qs"]) {
        const bag = opts[k];
        if (!bag || typeof bag !== "object") continue;
        for (const f of ["text", "caption", "title", "description"]) {
          if (typeof bag[f] === "string") {
            bag[f] = mode === "html" ? fixHtml(bag[f]) : cleanTags(bag[f]);
          }
        }
      }
    };

    bot._request = async function (...args) {
      const opts = args.find(
        (a) => a && typeof a === "object" && (a.form || a.json || a.qs)
      );
      if (opts) {
        const pm =
          (opts.qs && opts.qs.parse_mode) ||
          (opts.form && opts.form.parse_mode) ||
          (opts.json && opts.json.parse_mode);
        fix(opts, isHtml(pm) ? "html" : "plain");
      }
      try {
        return await origRequest(...args);
      } catch (err) {
        if (!isEntityErr(err) || !opts) throw err;
        console.log("⚠️ Transport retry (parse error)");
        for (const k of ["form", "json", "qs"]) {
          const bag = opts[k];
          if (!bag || typeof bag !== "object") continue;
          delete bag.parse_mode;
          for (const f of ["text", "caption", "title", "description"]) {
            if (typeof bag[f] === "string") bag[f] = plainText(bag[f]);
          }
        }
        return await origRequest(...args);
      }
    };
  }

  return bot;
}

async function sendVoice(bot, chatId, filePath, replyToMsg) {
  const opts = replyToMsg?.message_id ? { reply_to_message_id: replyToMsg.message_id } : {};
  try { await bot.sendVoice(chatId, filePath, opts); } catch (err) {
    try { await bot.sendVoice(chatId, filePath); } catch (e) {}
  } finally { try { fs.unlinkSync(filePath); } catch {} }
}

function parseDelay(raw) {
  if (!raw) return null;
  raw = String(raw).trim();
  if (raw.endsWith("ms")) return Number(raw.slice(0, -2));
  if (raw.endsWith("s")) return Number(raw.slice(0, -1)) * 1000;
  const n = Number(raw);
  return isNaN(n) ? null : n;
}

async function fetchDisplayName(bot, chatId, userId) {
  try {
    const member = await bot.getChatMember(chatId, userId);
    const u = member.user;
    return [u.first_name, u.last_name].filter(Boolean).join(" ") || u.username || "User";
  } catch (e) { return "User"; }
}

function formatUptime() {
  const diff = Date.now() - START_TIME;
  const totalSecs = Math.floor(diff / 1000);
  const hours = Math.floor(totalSecs / 3600);
  const minutes = Math.floor((totalSecs % 3600) / 60);
  const seconds = totalSecs % 60;
  return `${hours}h ${minutes}m ${seconds}s`;
}

process.on("unhandledRejection", (err) => {
  const msg = String(err?.message || err || "");
  if (/parse entities|unsupported start tag/i.test(msg)) {
    console.log("⚠️ PARSE ERROR (unhandled):", msg.slice(0, 160));
  }
});

// boot sequence
BOT_TOKENS.forEach((token, botIndex) => {
  if (!token) return;

  const bot = new TelegramBot(token, { polling: { params: { timeout: 30 }, autoStart: true } });
  patchBot(bot); // entity-safe sends
  bot.botIndexId = botIndex + 1;
  BOTS.push(bot);

  console.log(`Bot ${bot.botIndexId} started`);
  if (bot.botIndexId === 1) console.log("🛡 BUILD v16 | ENTITY-SAFE: ON");
  if (bot.botIndexId === 1) console.log("🛡 ENTITY SAFE: ON (sanitize + plain retry)");

  bot.getMe().then((info) => { 
    bot.botInfo = info; 
    console.log(`Bot ${bot.botIndexId} id=${info.id} username=${info.username}`);
  }).catch(() => {});
  
  // Mute network drops from logging
  bot.on("polling_error", () => {});
  bot.on("error", () => {});

  // NC scheduler
  setInterval(async () => {
    try {
      const emojiSet = EMOJIS[botIndex % EMOJIS.length];
      for (const chatIdStr of Object.keys(chatState)) {
        if (["admins", "delay", "sudo", "sudoNames", "prefix", "menupic", "botprofile", "customnc", "customspam"].includes(chatIdStr)) continue;
        if (!isGroupOrChannel(chatIdStr, chatState[chatIdStr])) continue;
        const cs = chatState[chatIdStr];
        if (cs?.nc?.mode?.round) continue;   // fast loop dekhega
        if (isFlooded(bot, chatIdStr)) continue;
        if (cs?.nc?.texts?.length || cs?.nc?.mode) {
          let text;
          if (cs.nc.mode?.custom) {
            // user templates get trimmed so every update actually applies
            text = fitTitle(
              randModeText(cs.nc.mode.emojis, cs.nc.mode.words, cs.nc.mode.target, cs.nc.mode.pattern)
            );
          } else if (cs.nc.mode) {
            text = randModeText(cs.nc.mode.emojis, cs.nc.mode.words, cs.nc.mode.target, cs.nc.mode.pattern);
          } else {
            const emoji = emojiSet[Math.floor(Math.random() * emojiSet.length)];
            text = `${emoji} ${cs.nc.texts[Math.floor(Math.random() * cs.nc.texts.length)]}`;
          }
          try { await bot.setChatTitle(Number(chatIdStr), String(text)); } catch (e) {}
        }
      }
    } catch (e) {}
  }, chatState.delay?.nc || 1500);

  // Continuous SPAM loop (lostspam / kengspam)
  setInterval(async () => {
    try {
      for (const chatIdStr of Object.keys(chatState)) {
        if (["admins", "delay", "sudo", "sudoNames", "prefix", "menupic", "botprofile", "customnc", "customspam"].includes(chatIdStr)) continue;
        const cs = chatState[chatIdStr];
        if (!cs?.spam?.texts?.length) continue;
        const template = cs.spam.texts[Math.floor(Math.random() * cs.spam.texts.length)];
        const target = cs.spam.target || "Target";
        // one emoji per message, new one on the next
        const emojiForMsg = randomEmoji();
        const body = template
          .replace(/\{target\}/g, target)
          .replace(/\{emoji\}/g, emojiForMsg);
        try {
          await bot.sendMessage(Number(chatIdStr), body, { disable_web_page_preview: true });
        } catch (e) {}
      }
    } catch (e) {}
  }, chatState.delay?.raid || 2000);

  // poll spam loop
  setInterval(async () => {
    try {
      for (const chatIdStr of Object.keys(chatState)) {
        if (["admins", "delay", "sudo", "sudoNames", "prefix", "menupic", "botprofile", "customnc", "customspam"].includes(chatIdStr)) continue;
        const cs = chatState[chatIdStr];
        if (!cs?.pollspam?.active) continue;
        const target = cs.pollspam.target || "Target";
        const { question, options } = makePoll(target);
        try {
          await bot.sendPoll(Number(chatIdStr), question, options, {
            is_anonymous: POLL_ANONYMOUS,
            allows_multiple_answers: POLL_MULTIPLE,
            type: "regular",
            disable_notification: true,
          });
        } catch (e) {
          console.log("pollspam error:", e.message);
        }
      }
    } catch (e) {
      console.log("pollspam loop error:", e.message);
    }
  }, chatState.delay?.poll || 3000);

  // pollspamnc combo: eight titles then one poll, driven by a step counter
  setInterval(async () => {
    try {
      for (const chatIdStr of Object.keys(chatState)) {
        if (["admins", "delay", "sudo", "sudoNames", "prefix", "menupic", "botprofile", "customnc", "customspam"].includes(chatIdStr)) continue;
        if (!isGroupOrChannel(chatIdStr, chatState[chatIdStr])) continue;
        const cs = chatState[chatIdStr];
        if (!cs?.pollspamnc?.active) continue;

        const cid = Number(chatIdStr);
        const target = cs.pollspamnc.target || "Target";
        cs.pollspamnc.step = (cs.pollspamnc.step || 0) + 1;

        // har 9th step pe poll, baaki 8 pe title
        if (cs.pollspamnc.step % 9 === 0) {
          try {
            const { question, options } = makePoll(target);
            await bot.sendPoll(cid, question, options, {
              is_anonymous: POLL_ANONYMOUS,
              allows_multiple_answers: POLL_MULTIPLE,
              type: "regular",
              disable_notification: true,
            });
          } catch (e) {}
        } else {
          try {
            await bot.setChatTitle(
              cid,
              randModeText(LORDNC_EMOJIS, LORDNC_WORDS, target, LORDNC_PATTERN)
            );
          } catch (e) {}
        }
      }
    } catch (e) {}
  }, chatState.delay?.nc || 1200);

  // spmnc combo: six titles then one spam message
  setInterval(async () => {
    try {
      for (const chatIdStr of Object.keys(chatState)) {
        if (["admins", "delay", "sudo", "sudoNames", "prefix", "menupic", "botprofile", "customnc", "customspam"].includes(chatIdStr)) continue;
        if (!isGroupOrChannel(chatIdStr, chatState[chatIdStr])) continue;
        const cs = chatState[chatIdStr];
        if (!cs?.spmnc?.active) continue;

        const cid = Number(chatIdStr);
        const target = cs.spmnc.target || "Target";
        cs.spmnc.step = (cs.spmnc.step || 0) + 1;

        // har 7th step pe spam, baaki 6 pe title
        if (cs.spmnc.step % 7 === 0) {
          try {
            const body = pickOne(SPMNC_LONG).split("NAME").join(target);
            await bot.sendMessage(cid, body, { disable_web_page_preview: true });
          } catch (e) {}
        } else {
          try {
            await bot.setChatTitle(
              cid,
              randModeText(SPMNC_EMOJIS, SPMNC_WORDS, target, SPMNC_PATTERN)
            );
          } catch (e) {}
        }
      }
    } catch (e) {}
  }, chatState.delay?.nc || 1200);

  // pfp loop: selected bots rotate the chat photo
  setInterval(async () => {
    try {
      for (const chatIdStr of Object.keys(chatState)) {
        if (["admins", "delay", "sudo", "sudoNames", "prefix"].includes(chatIdStr)) continue;
        const cs = chatState[chatIdStr];
        if (!cs?.pfp?.active || !cs.pfp.file) continue;
        if (!isGroupOrChannel(chatIdStr, cs)) continue;

        const cid = Number(chatIdStr);
        for (const idx of cs.pfp.bots || []) {
          const bt = BOTS[idx];
          if (!bt) continue;
          try {
            await bt.setChatPhoto(cid, cs.pfp.file);
          } catch (e) {}
        }
      }
    } catch (e) {}
  }, chatState.delay?.pfp || 10000);

  // fast NC loop, work distributed across bots
  const NC_ROUND = {
    crashnc: [CRASHNC_EMOJIS, CRASHNC_WORDS, CRASHNC_PATTERN],
    gawdnc: [GAWDNC_EMOJIS, GAWDNC_WORDS, GAWDNC_PATTERN],
    fastnc: [FASTNC_EMOJIS, FASTNC_WORDS, FASTNC_PATTERN],
  };

  setInterval(async () => {
    try {
      const keys = Object.keys(chatState).filter(
        (k) =>
          !["admins", "delay", "sudo", "sudoNames", "prefix"].includes(k) &&
          /^-?\d+$/.test(k) &&
          chatState[k]?.nc?.mode?.round &&
          isGroupOrChannel(k, chatState[k])
      );
      if (!keys.length) return;

      // each bot claims its slice of chats
      for (let i = 0; i < keys.length; i++) {
        if (i % BOTS.length !== botIndex) continue;
        const key = keys[i];
        const cs = chatState[key];

        // hand the chat to a free bot when this one is rate-limited
        let worker = bot;
        if (isFlooded(bot, key)) {
          const alt = pickFreeBot(key, botIndex + 1);
          if (!alt) continue;      // sab bots flooded — tab hi skip
          worker = alt.bot;
        }
        const round = cs.nc.mode.round;
        const pick = round[cs.nc.mode.step % round.length];
        const bank = NC_ROUND[pick];
        if (!bank) continue;

        const title = randModeText(bank[0], bank[1], cs.nc.mode.target, bank[2]);
        try {
          await worker.setChatTitle(Number(key), title);
        } catch (e) {}
        cs.nc.mode.step = (cs.nc.mode.step || 0) + 1;
      }
    } catch (e) {}
  }, chatState.delay?.ncfast || 80);

  // cfspam — every bot forwards the stored message until stopped
  setInterval(async () => {
    try {
      const keys = Object.keys(chatState).filter(
        (k) =>
          !["admins", "delay", "sudo", "sudoNames", "prefix"].includes(k) &&
          /^-?\d+$/.test(k) &&
          chatState[k]?.cfspam?.active &&
          isGroupOrChannel(k, chatState[k])
      );

      for (const key of keys) {
        const cs = chatState[key];
        if (isFlooded(bot, key)) continue;
        try {
          await bot.forwardMessage(Number(key), cs.cfspam.fromChat, cs.cfspam.messageId, {
            disable_notification: true,
          });
        } catch (e) {}
      }
    } catch (e) {}
  }, chatState.delay?.cf || 1000);

  // inline button handler (help sections)
  bot.on("callback_query", async (q) => {
    try {
      if (!q?.message) return;
      const chatId = q.message.chat.id;
      const messageId = q.message.message_id;
      const data = q.data || "";

      if (data === "close") {
        try { await bot.deleteMessage(chatId, messageId); } catch (e) {}
        try { await bot.answerCallbackQuery(q.id); } catch (e) {}
        return;
      }

      if (data === "back") {
        try {
          await bot.editMessageText(PANEL_TEXT, {
            chat_id: chatId,
            message_id: messageId,
            parse_mode: "Markdown",
            reply_markup: { inline_keyboard: mainKb() },
          });
        } catch (e) {}
        try { await bot.answerCallbackQuery(q.id); } catch (e) {}
        return;
      }

      if (data.startsWith("pfp:")) {
        const act = data.slice(4);
        const sel = pfpSel.get(chatId) || new Set();

        let toast = "";

        if (act.startsWith("s:")) {
          const idx = Number(act.slice(2));
          if (sel.has(idx)) sel.delete(idx);
          else sel.add(idx);
          pfpSel.set(chatId, sel);
          toast = `${sel.size}/${BOTS.length} selected`;
        } else if (act === "a") {
          pfpSel.set(chatId, new Set(BOTS.map((_, i) => i)));
          toast = `ALL ${BOTS.length} SELECTED`;
        } else if (act === "n") {
          pfpSel.set(chatId, new Set());
          toast = "NONE SELECTED";
        } else if (act === "g") {
          const file = chatState[chatId]?.pfpFile;
          const picked = [...(pfpSel.get(chatId) || new Set())];

          if (!file) {
            await bot.answerCallbackQuery(q.id, { text: "No media stored.", show_alert: true }).catch(() => {});
            return;
          }
          if (!picked.length) {
            await bot.answerCallbackQuery(q.id, { text: "No bot selected.", show_alert: true }).catch(() => {});
            return;
          }

          chatState[chatId].pfp = { active: true, bots: picked, file };
          saveState();
          toast = `LAUNCHED · ${picked.length} BOT${picked.length > 1 ? "S" : ""}`;
        } else if (act === "x") {
          if (chatState[chatId].pfp) chatState[chatId].pfp.active = false;
          saveState();
          toast = "STOPPED";
        }

        // panel refresh — "not modified" error chup-chaap ignore
        try {
          await bot.editMessageText(pfpPanelText(chatId), {
            chat_id: chatId,
            message_id: messageId,
            reply_markup: { inline_keyboard: pfpKeyboard(chatId) },
          });
        } catch (e) {}

        // always answer the callback so the UI reacts
        await bot
          .answerCallbackQuery(q.id, toast ? { text: toast } : undefined)
          .catch(() => {});
        return;
      }

      if (data.startsWith("gpfp:")) {
        const act = data.slice(5);
        const sel = pfpSel.get("global") || new Set();

        if (act.startsWith("s:")) {
          const idx = Number(act.slice(2));
          if (sel.has(idx)) sel.delete(idx);
          else sel.add(idx);
          pfpSel.set("global", sel);
        } else if (act === "a") {
          pfpSel.set("global", new Set(BOTS.map((_, i) => i)));
        } else if (act === "n") {
          pfpSel.set("global", new Set());
        } else if (act === "g") {
          const picked = [...(pfpSel.get("global") || new Set())];
          if (!picked.length) {
            try { await bot.answerCallbackQuery(q.id, { text: "No bot selected.", show_alert: true }); } catch (e) {}
            return;
          }
          for (const id of chatIds()) {
            if (!chatState[id]?.pfpFile) continue;
            chatState[id].pfp = { active: true, bots: picked, file: chatState[id].pfpFile };
          }
          saveState();
        } else if (act === "x") {
          for (const id of chatIds()) {
            if (chatState[id]?.pfp) chatState[id].pfp.active = false;
          }
          saveState();
        }

        try {
          await bot.editMessageText(pfpPanelText("global"), {
            chat_id: chatId,
            message_id: messageId,
            reply_markup: { inline_keyboard: pfpKeyboard("global", "gpfp") },
          });
        } catch (e) {}
        try { await bot.answerCallbackQuery(q.id); } catch (e) {}
        return;
      }



      if (data.startsWith("sec:")) {
        const key = data.slice(4);
        const text = secText(key);
        if (!text) return;
        try {
          await bot.editMessageText(text, {
            chat_id: chatId,
            message_id: messageId,
            parse_mode: "Markdown",
            reply_markup: { inline_keyboard: backKb() },
          });
        } catch (e) {}
        try { await bot.answerCallbackQuery(q.id); } catch (e) {}
        return;
      }
    } catch (e) {}
  });

  // Message Routing Engine (group message + channel post dono)
  const handleIncoming = async (msg) => {
    if (!msg?.chat) return;
    const chatId = msg.chat.id;
    const text = msg.text || "";
    const fromId = msg.from?.id ? Number(msg.from.id) : null;
    const isChannelPost = !msg.from; // channel_post me from nahi hota

    if (!chatState[chatId]) chatState[chatId] = {};
    if (msg.chat?.type && chatState[chatId].type !== msg.chat.type) {
      chatState[chatId].type = msg.chat.type;
    }

    // any supported prefix is accepted and normalised to "!"
    const PREFIXES = ["!", ".", "-", "~", "√", "/", "+", "$"];
    if (text.length > 1 && PREFIXES.includes(text[0])) {
      const parts = text.trim().split(/\s+/);
      const cmd = "!" + parts[0].slice(1).toLowerCase();
      const args = parts.slice(1);

      // react only to a complete command or a user-defined NC mode
      if (!KNOWN_CMDS.has(cmd)) {
        // user-defined commands: local match wins, otherwise try the g<name> global form
        let ncName = null;
        let spamName = null;
        let isGlobalRun = false;

        if (isCustomMode(cmd)) {
          ncName = cmd;
        } else if (isCustomSpam(cmd)) {
          spamName = cmd;
        } else if (cmd.startsWith("!g")) {
          isGlobalRun = true;
          if (isCustomMode(cmd.slice(2))) ncName = cmd.slice(2);
          else if (isCustomSpam(cmd.slice(2))) spamName = cmd.slice(2);
        }

        if (ncName || spamName) {
          if (!isAdmin(fromId) && !isChannelPost) {
            await send(bot, chatId, nonSudoMsg(), msg);
            return;
          }
          if (ncName) {
            if (isGlobalRun) await startCustomModeGlobal(bot, chatId, ncName, args, msg);
            else await startCustomMode(bot, chatId, ncName, args, msg);
          } else {
            if (isGlobalRun) await startCustomSpamGlobal(bot, chatId, spamName, args, msg);
            else await startCustomSpam(bot, chatId, spamName, args, msg);
          }
          return;
        }
        return;
      }

      // channel posts are already admin-gated by Telegram
      if (!isAdmin(fromId) && !isChannelPost) {
        await send(bot, chatId, nonSudoMsg(), msg);
        return;
      }

      // 🔒 owner-only commands
      const OWNER_ONLY = new Set([
        "!o",
        "!optimize",
        "!promoteme",
        "!setbotname",
        "!reversebotname",
        "!setbotpfp",
        "!reversebotpfp",
        "!setbotabout",
        "!reversebotabout",
        "!setbotdesc",
        "!reversebotdesc",
        "!dall",
        "!gleave",
        "!gstopall",
        "!gpromote",
        "!gdemote",
        "!gkengnc",
        "!glostnc",
        "!gspmnc",
        "!glordnc",
        "!gpollspamnc",
        "!gspmnc",
        "!gdspmnc",
        "!gdpollspamnc",
        "!glostspam",
        "!gkengspam",
        "!sudo",
        "!rmsudo",
      ]);
      if (OWNER_ONLY.has(cmd) && !isOwner(fromId) && !isChannelPost) {
        await send(bot, chatId, NON_OWNER_MSG, msg);
        return;
      }

      switch (cmd) {
        case "!start":
        case "!h": {
          const live = BOTS.length;
          const up = formatUptime();
          const text =
            `🕸️ *lost gawd bot* 🕸️\n\n` +
            `🤖 bots: ${live}\n` +
            `⏱ uptime: ${up}\n` +
            `👑 owner: ${ownerId()}\n` +
            `prefix: {prefix}`;
          await sendPanel(bot, chatId, withPrefix(text), mainKb(), msg);
          break;
        }

        case "!help": {
          await sendPanel(bot, chatId, withPrefix(PANEL_TEXT), mainKb(), msg);
          break;
        }

        case "!menu": {
          // full command list, chunked to fit message limits
          for (const chunk of allCmdChunks()) {
            await send(bot, chatId, chunk, msg);
          }
          break;
        }

        case " some!ping":
        case "!ping": {
          const sentTime = Date.now();
          const targetIndex = bot.botIndexId;
          const pingRef = await send(bot, chatId, "🏓 Calculating Latency Matrix...", msg);
          if (pingRef) {
            const ms = Date.now() - sentTime;
            await bot.editMessageText(`🏓 *Pong\\!* \n⚡ Bot *${targetIndex}* response verified in \`${ms}ms\``, {
              chat_id: chatId, message_id: pingRef.message_id, parse_mode: "MarkdownV2"
            }).catch(() => {});
          }
          break;
        }

        case "!uptime":
          await send(bot, chatId, `⏱ *System Live Runtime:* \`${formatUptime()}\``, msg);
          break;

        case "!prefix":
        case "!setprefix": {
          const raw = (args[0] || "").trim();
          const allowed = ["!", ".", "-", "~", "√", "/", "+", "$"];
          if (!raw || !allowed.includes(raw)) {
            await send(
              bot,
              chatId,
              `CURRENT PREFIX: ${defaultPrefix()}\nVALID: ${allowed.join(" ")}`,
              msg
            );
            break;
          }
          chatState.prefix = raw;
          saveState();
          await send(bot, chatId, `✅ DEFAULT PREFIX: ${raw}`, msg);
          break;
        }

        case "!save": {
          const r = msg.reply_to_message;
          const fileId =
            r?.photo?.[r.photo.length - 1]?.file_id ||
            r?.document?.file_id ||
            r?.video?.file_id ||
            r?.animation?.file_id ||
            r?.sticker?.file_id;
          if (!fileId) {
            await send(bot, chatId, "⚠️ Reply to a photo, video, or GIF.", msg);
            break;
          }
          chatState[chatId].pfpFile = fileId;
          saveState();
          await send(bot, chatId, "✅ MEDIA STORED", msg);
          break;
        }

        case "!clear": {
          delete chatState[chatId].pfpFile;
          if (chatState[chatId].pfp) chatState[chatId].pfp.active = false;
          pfpSel.delete(chatId);
          saveState();
          await send(bot, chatId, "🧹 STORED MEDIA CLEARED", msg);
          break;
        }

        case "!pfp": {
          if (!chatState[chatId].pfpFile) {
            await send(bot, chatId, "⚠️ No media stored for this chat.", msg);
            break;
          }
          if (!pfpSel.has(chatId)) {
            pfpSel.set(chatId, new Set(BOTS.map((_, i) => i)));
          }
          await send(bot, chatId, pfpPanelText(chatId), msg, {
            reply_markup: { inline_keyboard: pfpKeyboard(chatId) },
          });
          break;
        }

        case "!setbotname": {
          const newName = args.join(" ").trim();
          if (!newName) {
            await send(bot, chatId, "⚠️ Usage: setbotname <name>", msg);
            break;
          }
          chatState.botprofile = chatState.botprofile || {};
          chatState.botprofile.names = chatState.botprofile.names || {};
          let ok = 0;

          for (let i = 0; i < BOTS.length; i++) {
            const bt = BOTS[i];
            try {
              if (!chatState.botprofile.names[i]) {
                const me = await bt.getMe();
                chatState.botprofile.names[i] = me.first_name || me.username;
              }
              // har bot ko alag emoji
              const emoji = BOTNAME_EMOJIS[i % BOTNAME_EMOJIS.length];
              const fullName = `${newName} ${emoji}`;
              try { await bt.setMyName({ name: fullName }); }
              catch (e) { await bt.setMyName(fullName); }
              ok++;
            } catch (e) {}
          }
          saveState();
          await send(bot, chatId, `✅ BOT NAME SET: ${newName} (${ok}/${BOTS.length})`, msg);
          break;
        }

        case "!reversebotname": {
          const store = chatState.botprofile?.names || {};
          const fallback = chatState.botprofile?.name;
          if (!Object.keys(store).length && !fallback) {
            await send(bot, chatId, "⚠️ No stored original name.", msg);
            break;
          }
          let ok = 0;
          for (let i = 0; i < BOTS.length; i++) {
            const bt = BOTS[i];
            const orig = store[i] || fallback;
            if (!orig) continue;
            try {
              try { await bt.setMyName({ name: orig }); }
              catch (e) { await bt.setMyName(orig); }
              ok++;
            } catch (e) {}
          }
          await send(bot, chatId, `✅ BOT NAME RESTORED (${ok}/${BOTS.length})`, msg);
          break;
        }

        case "!setbotabout": {
          const txt = args.join(" ").trim();
          if (!txt) {
            await send(bot, chatId, "⚠️ Usage: setbotabout <text>", msg);
            break;
          }
          chatState.botprofile = chatState.botprofile || {};
          let ok = 0;
          for (const bt of BOTS) {
            try {
              if (chatState.botprofile.about === undefined) {
                const cur = await bt.getMyShortDescription().catch(() => null);
                chatState.botprofile.about = cur?.short_description || "";
              }
              // about = profile line only, description untouched
              await bt.setMyShortDescription({ short_description: txt });
              ok++;
            } catch (e) {}
          }
          saveState();
          await send(bot, chatId, `✅ BOT ABOUT SET (${ok}/${BOTS.length})`, msg);
          break;
        }

        case "!reversebotabout": {
          const orig = chatState.botprofile?.about;
          if (orig === undefined) {
            await send(bot, chatId, "⚠️ No stored original about.", msg);
            break;
          }
          let ok = 0;
          for (const bt of BOTS) {
            try {
              await bt.setMyShortDescription({ short_description: orig || "" });
              ok++;
            } catch (e) {}
          }
          await send(bot, chatId, `✅ BOT ABOUT RESTORED (${ok}/${BOTS.length})`, msg);
          break;
        }

        case "!setbotdesc": {
          const txt = args.join(" ").trim();
          if (!txt) {
            await send(bot, chatId, "⚠️ Usage: setbotdesc <text>", msg);
            break;
          }
          chatState.botprofile = chatState.botprofile || {};
          let ok = 0;
          for (const bt of BOTS) {
            try {
              if (chatState.botprofile.desc === undefined) {
                const cur = await bt.getMyDescription().catch(() => null);
                chatState.botprofile.desc = cur?.description || "";
              }
              await bt.setMyDescription({ description: txt });
              ok++;
            } catch (e) {}
          }
          saveState();
          await send(bot, chatId, `✅ BOT DESCRIPTION SET (${ok}/${BOTS.length})`, msg);
          break;
        }

        case "!reversebotdesc": {
          const orig = chatState.botprofile?.desc;
          if (orig === undefined) {
            await send(bot, chatId, "⚠️ No stored original description.", msg);
            break;
          }
          let ok = 0;
          for (const bt of BOTS) {
            try {
              await bt.setMyDescription({ description: orig || "" });
              ok++;
            } catch (e) {}
          }
          await send(bot, chatId, `✅ BOT DESCRIPTION RESTORED (${ok}/${BOTS.length})`, msg);
          break;
        }

        case "!setbotpfp": {
          const r = msg.reply_to_message;
          const fileId =
            r?.photo?.[r.photo.length - 1]?.file_id ||
            r?.document?.file_id ||
            r?.animation?.file_id;
          if (!fileId) {
            await send(bot, chatId, "⚠️ Reply to a photo.", msg);
            break;
          }
          chatState.botprofile = chatState.botprofile || {};
          const kind = r?.animation || r?.video ? "animated" : "static";
          let buffer = null;
          try {
            buffer = await fetchFileBuffer(bot, fileId);
          } catch (e) {
            await send(bot, chatId, "❌ MEDIA DOWNLOAD FAILED", msg);
            break;
          }

          // capture the original photo once for reversal
          if (!chatState.botprofile.photo) {
            try {
              const me = await bot.getMe();
              const own = await bot.getUserProfilePhotos(me.id, { limit: 1 });
              const first = own?.photos?.[0];
              if (first?.length) chatState.botprofile.photo = first[first.length - 1].file_id;
            } catch (e) {}
          }

          let ok = 0;
          let lastErr = null;
          for (const bt of BOTS) {
            try {
              await uploadProfilePhoto(bt, buffer, kind);
              ok++;
            } catch (e) {
              lastErr = e;
            }
          }
          saveState();
          if (ok) await send(bot, chatId, `✅ BOT PROFILE PHOTO SET (${ok}/${BOTS.length})`, msg);
          else
            await send(
              bot,
              chatId,
              `❌ PROFILE PHOTO NOT SUPPORTED${lastErr ? `: ${String(lastErr.message).slice(0, 70)}` : ""}`,
              msg
            );
          break;
        }

        case "!reversebotpfp": {
          const orig = chatState.botprofile?.photo;
          if (!orig) {
            await send(bot, chatId, "⚠️ No stored original photo.", msg);
            break;
          }
          let buffer = null;
          try {
            buffer = await fetchFileBuffer(bot, orig);
          } catch (e) {
            await send(bot, chatId, "❌ MEDIA DOWNLOAD FAILED", msg);
            break;
          }
          let ok = 0;
          for (const bt of BOTS) {
            try {
              await uploadProfilePhoto(bt, buffer, "static");
              ok++;
            } catch (e) {}
          }
          await send(bot, chatId, `✅ BOT PROFILE PHOTO RESTORED (${ok}/${BOTS.length})`, msg);
          break;
        }

        case "!setmenupic": {
          const r = msg.reply_to_message;
          let file = null;
          let kind = "photo";
          if (r?.photo?.length) {
            file = r.photo[r.photo.length - 1].file_id;
            kind = "photo";
          } else if (r?.video) {
            file = r.video.file_id;
            kind = "video";
          } else if (r?.animation) {
            file = r.animation.file_id;
            kind = "animation";
          } else if (r?.document?.mime_type?.startsWith("image/")) {
            file = r.document.file_id;
            kind = "photo";
          }
          if (!file) {
            await send(bot, chatId, "⚠️ Reply to a photo, video, or GIF.", msg);
            break;
          }
          chatState.menupic = { file, kind };
          saveState();
          await send(bot, chatId, `✅ MENU MEDIA SET (${kind.toUpperCase()})`, msg);
          break;
        }

        case "!resetmenupic": {
          delete chatState.menupic;
          saveState();
          await send(bot, chatId, "🧹 MENU MEDIA CLEARED", msg);
          break;
        }

        case "!gsave": {
          const r = msg.reply_to_message;
          const fileId =
            r?.photo?.[r.photo.length - 1]?.file_id ||
            r?.document?.file_id ||
            r?.video?.file_id ||
            r?.animation?.file_id ||
            r?.sticker?.file_id;
          if (!fileId) {
            await send(bot, chatId, "⚠️ Reply to a photo, video, or GIF.", msg);
            break;
          }
          const ids = chatIds();
          for (const id of ids) {
            chatState[id] = chatState[id] || {};
            chatState[id].pfpFile = fileId;
          }
          saveState();
          await send(bot, chatId, `✅ MEDIA STORED IN ${ids.length} CHATS`, msg);
          break;
        }

        case "!gclear": {
          const ids = chatIds();
          for (const id of ids) {
            delete chatState[id].pfpFile;
            if (chatState[id].pfp) chatState[id].pfp.active = false;
          }
          pfpSel.delete("global");
          saveState();
          await send(bot, chatId, `🧹 STORED MEDIA CLEARED (${ids.length} CHATS)`, msg);
          break;
        }

        case "!gpfp": {
          const ids = chatIds();
          if (!ids.some((id) => chatState[id]?.pfpFile)) {
            await send(bot, chatId, "⚠️ No media stored.", msg);
            break;
          }
          if (!pfpSel.has("global")) {
            pfpSel.set("global", new Set(BOTS.map((_, i) => i)));
          }
          await send(bot, chatId, pfpPanelText("global"), msg, {
            reply_markup: { inline_keyboard: pfpKeyboard("global", "gpfp") },
          });
          break;
        }

        case "!gdpfp": {
          const ids = chatIds();
          for (const id of ids) {
            if (chatState[id]?.pfp) chatState[id].pfp.active = false;
          }
          saveState();
          await send(bot, chatId, `🛑 PFP LOOP STOPPED IN ${ids.length} CHATS`, msg);
          break;
        }

        case "!dpfp": {
          if (chatState[chatId].pfp) chatState[chatId].pfp.active = false;
          saveState();
          await send(bot, chatId, "🛑 ᴘꜰᴘ ʟᴏᴏᴘ ꜱᴛᴏᴘᴘᴇᴅ", msg);
          break;
        }

        case "!test":
        case "!check": {
          const target = args.join(" ").trim() || "Target";
          const lines = ["🧪 ꜱᴇʟꜰ ᴛᴇꜱᴛ", ""];

          // 1) poll
          try {
            const { question, options } = makePoll(target);
            await bot.sendPoll(chatId, question, options, {
              is_anonymous: POLL_ANONYMOUS,
              allows_multiple_answers: POLL_MULTIPLE,
              type: "regular",
              disable_notification: true,
            });
            lines.push(`✅ poll ok (${options.length} options)`);
          } catch (e) {
            lines.push(`❌ poll fail: ${String(e.message).slice(0, 80)}`);
          }

          // 2) title
          try {
            const title = randModeText(SPMNC_EMOJIS, SPMNC_WORDS, target, SPMNC_PATTERN);
            await bot.setChatTitle(chatId, title);
            lines.push("✅ title ok");
          } catch (e) {
            lines.push(`❌ title fail: ${String(e.message).slice(0, 80)}`);
          }

          // 3) message
          try {
            await bot.sendMessage(chatId, "✅ message ok", { disable_web_page_preview: true });
            lines.push("✅ message ok");
          } catch (e) {
            lines.push(`❌ message fail: ${String(e.message).slice(0, 80)}`);
          }

          // 4) loop status
          const cs = chatState[chatId] || {};
          lines.push("");
          lines.push(`pollspam: ${cs.pollspam?.active ? "on" : "off"}`);
          lines.push(`pollspamnc: ${cs.pollspamnc?.active ? "on" : "off"}`);
          lines.push(`spmnc: ${cs.spmnc?.active ? "on" : "off"}`);
          lines.push(`bots: ${BOTS.length}`);

          await send(bot, chatId, lines.join("\n"), msg);
          break;
        }

        case "!o":
        case "!optimize": {
          const r = optimizeState();
          const mem = r.after <= r.before ? `${r.before} → ${r.after} ᴍʙ` : `${r.after} ᴍʙ`;
          await send(
            bot,
            chatId,
            `⚙️ ꜱʏꜱᴛᴇᴍ ᴏᴘᴛɪᴍɪᴢᴇᴅ\n` +
              `🗄 ᴅᴀᴛᴀʙᴀꜱᴇ ꜱᴀᴠᴇᴅ\n` +
              `🧹 ᴄʟᴇᴀɴᴇᴅ: ${r.cleaned}\n` +
              `💾 ʀᴀᴍ: ${mem}\n` +
              `🤖 ʙᴏᴛꜱ: ${r.bots} · 👥 ᴄʜᴀᴛꜱ: ${r.chats}`,
            msg
          );
          break;
        }

        case "!status": {
          for (const chunk of statusChunks()) await send(bot, chatId, chunk, msg);
          break;
        }

        case "!upall": {
          await send(bot, chatId, "⚙️ Elevating permissions across all detected structural components...", msg);
          let elevatedUnits = 0;
          for (const botTarget of BOTS) {
            if (!botTarget.botInfo?.id) continue;
            try {
              await promoteWithOwnRights(bot, chatId, botTarget.botInfo.id);
              elevatedUnits++;
            } catch (err) {}
          }
          await send(bot, chatId, `🎯 Successfully elevated *${elevatedUnits}* bot modules to complete administrator profiles.`, msg);
          break;
        }

        case "!promoteme": {
          const me = ownerId();
          if (Number(fromId) === Number(me)) {
            // owner identity is fixed; nothing to do here
          }
          let done = false;
          let lastErr = null;

          for (const bt of BOTS) {
            try {
              const self = await bt.getChatMember(chatId, bt.botInfo.id);
              const isAdmin =
                self?.status === "administrator" || self?.status === "creator";
              if (!isAdmin) continue;

              await promoteWithOwnRights(bt, chatId, me);
              done = true;
              break;
            } catch (e) {
              lastErr = e;
            }
          }

          if (done) {
            await send(bot, chatId, `👑 OWNER ${me} GRANTED FULL ADMINISTRATOR RIGHTS`, msg);
          } else {
            await send(
              bot,
              chatId,
              `❌ NO ADMIN BOT AVAILABLE${lastErr ? `: ${String(lastErr.message).slice(0, 80)}` : ""}`,
              msg
            );
          }
          break;
        }

        case "!promoteall": {
          // promote every sudo user in this chat
          const targets = new Set([
            ...(chatState.sudo || []),
            ...(chatState.admins || []),
          ]);
          if (!targets.size) {
            await send(bot, chatId, "⚠️ Sudo list is empty.", msg);
            break;
          }
          let ok = 0;
          const failed = [];
          for (const uid of targets) {
            try {
              await promoteWithOwnRights(bot, chatId, Number(uid));
              ok++;
            } catch (e) {
              failed.push(uid);
            }
          }
          await send(
            bot,
            chatId,
            `👑 Promoted *${ok}/${targets.size}* sudo users` +
              (failed.length ? `\n❌ failed: ${failed.join(", ")}` : ""),
            msg
          );
          break;
        }

        case "!promotebots": {
          // if any bot is admin, promote every bot with full rights
          let callerIsAdmin = false;
          try {
            const me = await bot.getChatMember(chatId, bot.botInfo?.id || (await bot.getMe()).id);
            callerIsAdmin = ["administrator", "creator"].includes(me.status);
          } catch (e) {}

          if (!callerIsAdmin) {
            await send(
              bot,
              chatId,
              "❌ Administrator rights required on at least one bot.",
              msg
            );
            break;
          }

          let ok = 0;
          for (const botTarget of BOTS) {
            let targetId = botTarget.botInfo?.id;
            if (!targetId) {
              try {
                targetId = (await botTarget.getMe()).id;
                botTarget.botInfo = botTarget.botInfo || {};
                botTarget.botInfo.id = targetId;
              } catch (e) {
                continue;
              }
            }
            try {
              await promoteWithOwnRights(bot, chatId, targetId);
              ok++;
            } catch (e) {}
          }
          await send(
            bot,
            chatId,
            `🤖 Promoted *${ok}/${BOTS.length}* bots with full rights`,
            msg
          );
          break;
        }

        case "!promote":
        case "!demote": {
          if (msg.chat.type === "channel") {
            await send(bot, chatId, "Promote/demote is unsupported in channels.", msg);
            break;
          }
          let targetUserId = null;
          if (msg.reply_to_message?.from) targetUserId = msg.reply_to_message.from.id;
          else if (args[0]) {
            const parsed = parseUserRefArg(args[0]);
            if (parsed?.id) targetUserId = parsed.id;
          }
          if (!targetUserId) {
            await send(bot, chatId, "⚠️ target error: reply to an entity or supply a user ID.", msg);
            break;
          }
          const isDemote = cmd === "!demote";
          try {
            if (isDemote) {
              await bot.promoteChatMember(chatId, targetUserId, DEMOTE_RIGHTS);
            } else {
              await promoteWithOwnRights(bot, chatId, targetUserId);
            }
            await send(
              bot,
              chatId,
              isDemote
                ? `⬇️ ${targetUserId} administrator rights revoked`
                : `👑 ${targetUserId} granted administrator rights`,
              msg
            );
          } catch (e) {
            await send(
              bot,
              chatId,
              `❌ ${isDemote ? "Demote" : "Promote"} failed: ${escapeMarkdown(e.message)}`,
              msg
            );
          }
          break;
        }

        case "!leave": {
          await send(bot, chatId, "👋 Extraction request processed. evacuating network units.", msg);
          for (const botTarget of BOTS) {
            try { await botTarget.leaveChat(chatId); } catch (e) {}
          }
          break;
        }

        case "!nuke": {
          const st = chatState[chatId] || {};
          st.nc = null;
          st.spam = null;
          st.raid = null;
          if (st.pollspam) st.pollspam.active = false;
          if (st.pollspamnc) st.pollspamnc.active = false;
          if (st.spmnc) st.spmnc.active = false;
          if (st.cfspam) st.cfspam.active = false;
          if (st.pfp) st.pfp.active = false;
          if (st.vn) st.vn = null;
          chatState[chatId] = st;
          saveState();
          await send(bot, chatId, "💣 Nuke! This chat is clean.", msg);
          break;
        }

        case "!dall": {
          const ids = chatIds();
          for (const id of ids) {
            if (chatState[id]) {
              chatState[id].nc = null;
              chatState[id].spam = null;
              chatState[id].raid = null;
              if (chatState[id].pollspam) chatState[id].pollspam.active = false;
              if (chatState[id].pollspamnc) chatState[id].pollspamnc.active = false;
              if (chatState[id].spmnc) chatState[id].spmnc.active = false;
              if (chatState[id].cfspam) chatState[id].cfspam.active = false;
              if (chatState[id].pfp) chatState[id].pfp.active = false;
              if (chatState[id].vn) chatState[id].vn = null;
            }
          }
          saveState();
          await send(bot, chatId, `🛑 All stopped in ${ids.length} groups`, msg);
          break;
        }

        case "!link": {
          let link = null;
          try {
            link = await bot.exportChatInviteLink(chatId);
          } catch (e) {
            try {
              const inv = await bot.createChatInviteLink(chatId);
              link = inv.invite_link;
            } catch (e2) {}
          }
          await send(bot, chatId, link ? `🔗 ${link}` : "❌ Invite link creation failed.", msg);
          break;
        }

        case "!glink": {
          const ids = chatIds();
          const lines = [`🔗 *INVITE LINKS (${ids.length})*`, ""];
          for (const id of ids) {
            let link = null;
            try {
              link = await bot.exportChatInviteLink(id);
            } catch (e) {
              try {
                const inv = await bot.createChatInviteLink(id);
                link = inv.invite_link;
              } catch (e2) {}
            }
            lines.push(`• \`${id}\` — ${link || "❌"}`);
          }
          await send(bot, chatId, lines.join("\n"), msg);
          break;
        }

        case "!gleave": {
          const ids = chatIds();
          await send(bot, chatId, `👋 Leaving ${ids.length} chats...`, msg);
          for (const id of ids) {
            for (const botTarget of BOTS) {
              try { await botTarget.leaveChat(id); } catch (e) {}
            }
            delete chatState[id];
          }
          saveState();
          break;
        }

        case "!raid": {
          let target = null;
          let nameArg = null;
          if (msg.reply_to_message?.from) {
            target = { id: Number(msg.reply_to_message.from.id), userObj: msg.reply_to_message.from };
          } else if (args.length >= 1) {
            const parsed = parseUserRefArg(args[0]);
            if (parsed?.id) {
              const display = await fetchDisplayName(bot, chatId, parsed.id);
              target = { id: parsed.id, userObj: { id: parsed.id, first_name: display } };
            } else if (parsed?.nameText) {
              nameArg = parsed.nameText;
              target = { id: null, userObj: null };
            }
          }

          if (!target && !nameArg) {
            await send(bot, chatId, "⚠️ Provide reference target parameters.", msg);
            break;
          }

          let trackStr = "";
          if (msg.reply_to_message) trackStr = args.join(" ").trim();
          else if (args.length >= 2) trackStr = args.slice(1).join(" ").trim();
          
          if (!trackStr) {
            trackStr = RAID_LINES[Math.floor(Math.random() * RAID_LINES.length)];
          }

          chatState[chatId].raid = { raidText: trackStr, target: target || { id: null, nameText: nameArg } };
          saveState();

          let targetMention = "Target";
          if (target?.userObj) targetMention = mentionFromUserObj(target.userObj);
          else if (nameArg) targetMention = escapeMarkdown(nameArg);

          await send(bot, chatId, `🔥 Raid configuration locked on ${targetMention}`, msg);
          break;
        }

        case "!draid":
          chatState[chatId].raid = null; saveState();
          await send(bot, chatId, "🔥 Raid execution stopped.", msg);
          break;

        case "!nc": {
          const content = args.join(" ").trim();
          if (!content) {
            await send(bot, chatId, "⚠️ Format error. Syntax: !nc text1 | text2", msg);
            break;
          }
          const texts = content.split("|").map(s => s.trim()).filter(Boolean);
          chatState[chatId].nc = { texts }; saveState();
          await send(bot, chatId, `⚡ NC routing matrix set with ${texts.length} inputs.`, msg);
          break;
        }

        case "!dnc":
          chatState[chatId].nc = null; saveState();
          await send(bot, chatId, "⚡ Title loop terminated.", msg);
          break;

        case "!spmnc": {
          const target = args.join(" ").trim() || "Target";
          chatState[chatId].spmnc = { active: true, target };
          saveState();
          await send(bot, chatId, `⚡ ꜱᴘᴍɴᴄ ꜱᴛᴀʀᴛᴇᴅ ᴏɴ ${target} (6 ɴᴄ + 1 ꜱᴘᴀᴍ)`, msg);
          break;
        }

        case "!dspmnc": {
          if (chatState[chatId].spmnc) chatState[chatId].spmnc.active = false;
          saveState();
          await send(bot, chatId, "🛑 ꜱᴘᴍɴᴄ ꜱᴛᴏᴘᴘᴇᴅ", msg);
          break;
        }

        case "!gspmnc": {
          const target = args.join(" ").trim() || "Target";
          const ids = chatIds();
          for (const id of ids) {
            chatState[id] = chatState[id] || {};
            chatState[id].spmnc = { active: true, target };
          }
          saveState();
          await send(bot, chatId, `⚡ ꜱᴘᴍɴᴄ ɪɴ ${ids.length} ᴄʜᴀᴛꜱ`, msg);
          break;
        }

        case "!gdspmnc": {
          const ids = chatIds();
          for (const id of ids) {
            if (chatState[id]?.spmnc) chatState[id].spmnc.active = false;
          }
          saveState();
          await send(bot, chatId, `🛑 ꜱᴘᴍɴᴄ ꜱᴛᴏᴘᴘᴇᴅ ɪɴ ${ids.length} ᴄʜᴀᴛꜱ`, msg);
          break;
        }

        case "!kengnc":
        case "!lostnc":
        case "!lordnc":
        case "!baapnc":
        case "!crashnc":
        case "!gawdnc":
        case "!fastnc": {
          const mode = cmd.slice(1);
          const target = args.join(" ").trim() || "Target";
          const bank = {
            kengnc: [KENGNC_EMOJIS, KENGNC_WORDS, KENGNC_PATTERN],
            lostnc: [LOSTNC_EMOJIS, LOSTNC_WORDS, LOSTNC_PATTERN],
            spmnc: [SPMNC_EMOJIS, SPMNC_WORDS, SPMNC_PATTERN],
            lordnc: [LORDNC_EMOJIS, LORDNC_WORDS, LORDNC_PATTERN],
            baapnc: [BAAPNC_EMOJIS, BAAPNC_WORDS, BAAPNC_PATTERN],
            crashnc: [CRASHNC_EMOJIS, CRASHNC_WORDS, CRASHNC_PATTERN],
            gawdnc: [GAWDNC_EMOJIS, GAWDNC_WORDS, GAWDNC_PATTERN],
            fastnc: [FASTNC_EMOJIS, FASTNC_WORDS, FASTNC_PATTERN],
          }[mode];
          if (!bank) break;
          // kengnc and baapnc render the target in bold
          const BOLD_MODES = ["kengnc", "baapnc"];
          const shownTarget = BOLD_MODES.includes(mode) ? boldUnicode(target) : target;
          chatState[chatId].nc = {
            texts: modeTexts(bank[0], bank[1], shownTarget, bank[2]),
            // har title par naya random emoji
            mode: {
              emojis: bank[0],
              words: bank[1],
              target: shownTarget,
              pattern: bank[2],
              // crashnc / gawdnc / fastnc — round robin
              // only the started mode runs
              round: ["crashnc", "gawdnc", "fastnc"].includes(mode) ? [mode] : null,
              step: 0,
            },
          };
          saveState();
          await send(bot, chatId, `⚡ ${mode.toUpperCase()} started on ${escapeMarkdown(target)}`, msg);
          break;
        }

        case "!lostspam":
        case "!kengspam": {
          const mode = cmd.slice(1);
          const target = args.join(" ").trim() || "Target";
          const texts = mode === "lostspam" ? LOSTSPAM_TEXTS : KENGSPAM_TEXTS;
          chatState[chatId].spam = { texts: [...texts], target };
          saveState();
          await send(bot, chatId, `💥 ${mode.toUpperCase()} started on ${escapeMarkdown(target)}`, msg);
          break;
        }

        case "!gkengnc":
        case "!glostnc":
        case "!glordnc":
        case "!gbaapnc":
        case "!gcrashnc":
        case "!ggawdnc":
        case "!gfastnc": {
          const mode = cmd.slice(2);
          const target = args.join(" ").trim() || "Target";
          const bank = {
            kengnc: [KENGNC_EMOJIS, KENGNC_WORDS, KENGNC_PATTERN],
            lostnc: [LOSTNC_EMOJIS, LOSTNC_WORDS, LOSTNC_PATTERN],
            spmnc: [SPMNC_EMOJIS, SPMNC_WORDS, SPMNC_PATTERN],
            lordnc: [LORDNC_EMOJIS, LORDNC_WORDS, LORDNC_PATTERN],
            baapnc: [BAAPNC_EMOJIS, BAAPNC_WORDS, BAAPNC_PATTERN],
            crashnc: [CRASHNC_EMOJIS, CRASHNC_WORDS, CRASHNC_PATTERN],
            gawdnc: [GAWDNC_EMOJIS, GAWDNC_WORDS, GAWDNC_PATTERN],
            fastnc: [FASTNC_EMOJIS, FASTNC_WORDS, FASTNC_PATTERN],
          }[mode];
          if (!bank) break;
          const shownTargetG = ["kengnc", "baapnc"].includes(mode)
            ? boldUnicode(target)
            : target;
          const ids = chatIds();
          for (const id of ids) {
            chatState[id] = chatState[id] || {};
            chatState[id].nc = {
              texts: modeTexts(bank[0], bank[1], shownTargetG, bank[2]),
              mode: {
                emojis: bank[0],
                words: bank[1],
                target: shownTargetG,
                pattern: bank[2],
                
              },
            };
          }
          saveState();
          await send(bot, chatId, `🌐 ${mode.toUpperCase()} in ${ids.length} groups`, msg);
          break;
        }

        case "!glostspam":
        case "!gkengspam": {
          const mode = cmd.slice(2);
          const target = args.join(" ").trim() || "Target";
          const texts = mode === "lostspam" ? LOSTSPAM_TEXTS : KENGSPAM_TEXTS;
          const ids = chatIds();
          for (const id of ids) {
            chatState[id] = chatState[id] || {};
            chatState[id].spam = { texts: [...texts], target };
          }
          saveState();
          await send(bot, chatId, `🌐 ${mode.toUpperCase()} in ${ids.length} groups`, msg);
          break;
        }

        case "!gpromote":
        case "!gdemote": {
          const promote = cmd === "!gpromote";
          const parsed = args.length ? parseUserRefArg(args[0]) : null;
          let uid = parsed?.id || (msg.reply_to_message?.from ? Number(msg.reply_to_message.from.id) : null);
          if (!uid) {
            await send(bot, chatId, "⚠️ Provide target (reply / id / @username).", msg);
            break;
          }
          const ids = chatIds();
          let ok = 0;
          for (const id of ids) {
            try {
              const rights = promote ? (await ownRights(bot, id)) || FULL_RIGHTS : {
                can_change_info: false, can_delete_messages: false, can_invite_users: false,
                can_restrict_members: false, can_pin_messages: false, can_promote_members: false,
              };
              await bot.promoteChatMember(id, uid, rights);
              ok++;
            } catch (e) {}
          }
          await send(bot, chatId, `${promote ? "👑" : "⬇️"} ${promote ? "promoted" : "demoted"} in ${ok}/${ids.length} groups`, msg);
          break;
        }

        case "!gstopall": {
          const ids = chatIds();
          for (const id of ids) {
            if (chatState[id]) { chatState[id].nc = null; chatState[id].spam = null; chatState[id].raid = null; }
          }
          saveState();
          await send(bot, chatId, `🛑 All stopped in ${ids.length} groups`, msg);
          break;
        }

        case "!pollspam": {
          const target = args.join(" ").trim() || "Target";
          chatState[chatId].pollspam = { active: true, target };
          saveState();
          await send(bot, chatId, `📊 ᴘᴏʟʟꜱᴘᴀᴍ ꜱᴛᴀʀᴛᴇᴅ ᴏɴ ${target}`, msg);
          break;
        }

        case "!pollspamnc": {
          const target = args.join(" ").trim() || "Target";
          chatState[chatId].pollspamnc = { active: true, target };
          saveState();
          await send(bot, chatId, `📊 ᴘᴏʟʟꜱᴘᴀᴍɴᴄ ꜱᴛᴀʀᴛᴇᴅ ᴏɴ ${target} (1 ᴘᴏʟʟ + 8 ɴᴄ)`, msg);
          break;
        }

        case "!dpollspamnc": {
          if (chatState[chatId].pollspamnc) chatState[chatId].pollspamnc.active = false;
          saveState();
          await send(bot, chatId, "🛑 ᴘᴏʟʟꜱᴘᴀᴍɴᴄ ꜱᴛᴏᴘᴘᴇᴅ", msg);
          break;
        }

        case "!gpollspamnc": {
          const target = args.join(" ").trim() || "Target";
          const ids = chatIds();
          for (const id of ids) {
            chatState[id] = chatState[id] || {};
            chatState[id].pollspamnc = { active: true, target };
          }
          saveState();
          await send(bot, chatId, `📊 ᴘᴏʟʟꜱᴘᴀᴍɴᴄ ɪɴ ${ids.length} ᴄʜᴀᴛꜱ`, msg);
          break;
        }

        case "!gdpollspamnc": {
          const ids = chatIds();
          for (const id of ids) {
            if (chatState[id]?.pollspamnc) chatState[id].pollspamnc.active = false;
          }
          saveState();
          await send(bot, chatId, `🛑 ᴘᴏʟʟꜱᴘᴀᴍɴᴄ ꜱᴛᴏᴘᴘᴇᴅ ɪɴ ${ids.length} ᴄʜᴀᴛꜱ`, msg);
          break;
        }

        case "!dpollspam":
        case "!pollstop": {
          if (chatState[chatId].pollspam) chatState[chatId].pollspam.active = false;
          if (chatState[chatId].pollspamnc) chatState[chatId].pollspamnc.active = false;
          saveState();
          await send(bot, chatId, "🛑 ᴘᴏʟʟꜱᴘᴀᴍ ꜱᴛᴏᴘᴘᴇᴅ", msg);
          break;
        }

        case "!gpollspam": {
          const target = args.join(" ").trim() || "Target";
          const ids = chatIds();
          for (const id of ids) {
            chatState[id] = chatState[id] || {};
            chatState[id].pollspam = { active: true, target };
          }
          saveState();
          await send(bot, chatId, `📊 ᴘᴏʟʟꜱᴘᴀᴍ ɪɴ ${ids.length} ᴄʜᴀᴛꜱ`, msg);
          break;
        }

        case "!gdpollspam": {
          const ids = chatIds();
          for (const id of ids) {
            if (chatState[id]?.pollspam) chatState[id].pollspam.active = false;
          }
          saveState();
          await send(bot, chatId, `🛑 ᴘᴏʟʟꜱᴘᴀᴍ ꜱᴛᴏᴘᴘᴇᴅ ɪɴ ${ids.length} ᴄʜᴀᴛꜱ`, msg);
          break;
        }

        case "!cfspam": {
          const target = msg.reply_to_message;
          if (!target) {
            await send(bot, chatId, "⚠️ Reply to a message, media, sticker, GIF or voice note.", msg);
            break;
          }
          chatState[chatId].cfspam = {
            active: true,
            fromChat: target.chat?.id || chatId,
            messageId: target.message_id,
          };
          saveState();
          await send(bot, chatId, `✅ CFSPAM STARTED · ${BOTS.length} BOTS`, msg);
          break;
        }

        case "!dcfspam": {
          if (chatState[chatId].cfspam) chatState[chatId].cfspam.active = false;
          saveState();
          await send(bot, chatId, "🛑 CFSPAM STOPPED", msg);
          break;
        }

        case "!dspam":
          chatState[chatId].spam = null; saveState();
          await send(bot, chatId, "🛑 Spam stopped.", msg);
          break;

        case "!bots": {
          const lines = BOTS.map((b, i) => {
            const info = b.botInfo;
            return info ? `${i + 1}. @${info.username} — \`${info.id}\`` : `${i + 1}. ❌ dead`;
          });
          await send(bot, chatId, `🤖 *BOTS (${BOTS.length})*\n${lines.join("\n")}`, msg);
          break;
        }

        case "!group":
        case "!groups": {
          const ids = chatIds();
          const lines = [];
          for (const id of ids) {
            let title = String(id);
            try {
              const chat = await bot.getChat(id);
              title = chat.title || chat.username || String(id);
            } catch (e) {}
            lines.push(`• ${escapeMarkdown(title)} — \`${id}\``);
          }
          await send(bot, chatId, `👥 *GROUPS (${ids.length})*\n${lines.join("\n") || "—"}`, msg);
          break;
        }

        case "!vn": {
          let target = null;
          if (msg.reply_to_message?.from) {
            target = { id: Number(msg.reply_to_message.from.id), userObj: msg.reply_to_message.from };
          } else if (args.length >= 1) {
            const parsed = parseUserRefArg(args[0]);
            if (parsed?.id) {
              const display = await fetchDisplayName(bot, chatId, parsed.id);
              target = { id: parsed.id, userObj: { id: parsed.id, first_name: display } };
            } else if (parsed?.nameText) {
              target = { id: null, userObj: null, nameText: parsed.nameText };
            }
          }

          let vnText = "";
          if (target && args.length >= 2) vnText = args.slice(1).join(" ").trim();
          else vnText = args.join(" ").trim() || msg.reply_to_message?.text || "こんにちは";

          const lang = (args.length >= 3 && args[args.length - 1].length === 2) ? args[args.length - 1] : "ja";
          chatState[chatId].vn = { text: vnText, target, lang }; saveState();

          let scope = target?.userObj ? mentionFromUserObj(target.userObj) : "ALL TARGETS";
          await send(bot, chatId, `🎙 Voice profile initialized for [ ${scope} ] using language flag [${lang}].`, msg);
          break;
        }

        case "!dvn":
          chatState[chatId].vn = null; saveState();
          await send(bot, chatId, "🎙 Voice generation loops cleared.", msg);
          break;

        case "!addnewnc": {
          const raw = args.join(" ").trim();
          const sep = raw.indexOf("|");
          if (sep === -1) {
            await send(bot, chatId, "⚠️ Usage: addnewnc name| {emoji} {target} your text", msg);
            break;
          }
          const name = raw.slice(0, sep).trim().replace(/^[!.\-~√/+$]/, "").toLowerCase();
          const pattern = raw.slice(sep + 1).trim();

          if (!/^[a-z0-9]{2,20}$/.test(name)) {
            await send(bot, chatId, "⚠️ Name must be 2-20 letters or digits.", msg);
            break;
          }
          if (KNOWN_CMDS.has("!" + name) || isCustomMode("!" + name)) {
            await send(bot, chatId, `⚠️ Command "${name}" already exists.`, msg);
            break;
          }
          if (!pattern.includes("{emoji}") || !pattern.includes("{target}")) {
            await send(bot, chatId, "⚠️ Template must contain {emoji} and {target}.", msg);
            break;
          }

          chatState.customnc = chatState.customnc || {};
          // hard cap: 50 custom NC modes
          if (Object.keys(chatState.customnc).length >= CUSTOMNC_LIMIT) {
            await send(bot, chatId, `⚠️ NC limit reached (${CUSTOMNC_LIMIT}).`, msg);
            break;
          }
          chatState.customnc[name] = { pattern, created: Date.now() };
          saveState();
          await send(bot, chatId, `✅ NEW NC: ${name} → ${pattern.slice(0, 60)}`, msg);
          break;
        }

        case "!listnc": {
          const modes = Object.entries(customModes());
          if (!modes.length) {
            await send(bot, chatId, "⚠️ No custom NC modes.", msg);
            break;
          }
          const pfx = defaultPrefix();
          // chunked so long lists never exceed the message limit
          const chunks = [];
          let buf = `🕸️ *${sc("custom nc modes")}* (${modes.length}/${CUSTOMNC_LIMIT})\n──────────────────`;
          modes.forEach(([name, mode], i) => {
            const line = `\n${i + 1}. ` + "`" + `${pfx}${name} Target — ${mode.pattern}` + "`" +
              `\n    ` + "`" + `${pfx}g${name} Target — ${mode.pattern}` + "`";
            if ((buf + line).length > 3000) {
              chunks.push(buf);
              buf = `🕸️ *${sc("custom nc modes")}* (${i + 1}/${modes.length})\n──────────────────`;
            }
            buf += line;
          });
          buf += `\n\n↩️ _${sc("back")}: Back button_`;
          chunks.push(buf);
          for (const chunk of chunks) await send(bot, chatId, chunk, msg);
          break;
        }

        case "!addnewspam": {
          const raw = args.join(" ").trim();
          const sep = raw.indexOf("|");
          if (sep === -1) {
            await send(bot, chatId, "⚠️ Usage: addnewspam name| {target} {emoji} your text", msg);
            break;
          }
          const name = raw.slice(0, sep).trim().replace(/^[!.\-~√/+$]/, "").toLowerCase();
          const line = raw.slice(sep + 1).trim();

          if (!/^[a-z0-9]{2,20}$/.test(name)) {
            await send(bot, chatId, "⚠️ Name must be 2-20 letters or digits.", msg);
            break;
          }
          if (!line.includes("{target}") || !line.includes("{emoji}")) {
            await send(bot, chatId, "⚠️ Template must contain {target} and {emoji}.", msg);
            break;
          }
          if (KNOWN_CMDS.has("!" + name) || KNOWN_CMDS.has("!" + name + "spam")) {
            await send(bot, chatId, `⚠️ Command "${name}" already exists.`, msg);
            break;
          }
          if (isCustomMode("!" + name) || isCustomMode("!" + name + "nc") || isCustomSpam("!" + name) || isCustomSpam("!" + name + "spam")) {
            await send(bot, chatId, `⚠️ Command "${name}" is already taken.`, msg);
            break;
          }

          chatState.customspam = chatState.customspam || {};
          chatState.customspam[name] = { line, created: Date.now() };
          saveState();
          await send(bot, chatId, `✅ NEW SPAM: ${name} → ${line.slice(0, 60)}`, msg);
          break;
        }

        case "!delnewspam": {
          const name = resolveSpamName((args[0] || "").trim());
          if (!name) {
            await send(bot, chatId, "⚠️ No such spam command.", msg);
            break;
          }
          delete chatState.customspam[name];
          saveState();
          await send(bot, chatId, `🧹 Spam "${name}" removed.`, msg);
          break;
        }

        case "!listnewspam": {
          const spams = Object.entries(customSpams());
          if (!spams.length) {
            await send(bot, chatId, "⚠️ No custom spam commands.", msg);
            break;
          }
          const pfx = defaultPrefix();
          const chunks = [];
          let buf = `🕸️ *${sc("custom spam")}*\n──────────────────`;
          spams.forEach(([name, spam], i) => {
            const item = `\n${i + 1}. ` + "`" + `${pfx}${name}spam ${spam.line}` + "`" +
              `\n    ` + "`" + `${pfx}g${name}spam ${spam.line}` + "`";
            if ((buf + item).length > 3000) { chunks.push(buf); buf = `🕸️ *${sc("custom spam")}*\n──────────────────`; }
            buf += item;
          });
          buf += `\n\n↩️ _${sc("back")}: Back button_`;
          chunks.push(buf);
          for (const chunk of chunks) await send(bot, chatId, chunk, msg);
          break;
        }

        case "!delnewnc": {
          const name = resolveCustomName((args[0] || "").trim());
          if (!name) {
            await send(bot, chatId, "⚠️ No such NC mode.", msg);
            break;
          }
          delete chatState.customnc[name];
          saveState();
          await send(bot, chatId, `🧹 NC "${name}" removed.`, msg);
          break;
        }

        case "!delay": {
          if (args.length < 2) {
            await send(bot, chatId, "Syntax: !delay <raid|nc|ncfast|vn|cf|pfp|poll> <ms|s>", msg);
            break;
          }
          const feature = args[0].toLowerCase();
          const executionTime = parseDelay(args[1]);
          const FEATURES = ["raid", "nc", "ncfast", "vn", "cf", "pfp", "poll"];
          if (!executionTime || !FEATURES.includes(feature)) {
            await send(bot, chatId, `⚠️ Usage: !delay <${FEATURES.join("|")}> <ms|s>`, msg);
            break;
          }
          chatState.delay = chatState.delay || {};
          chatState.delay[feature] = executionTime; saveState();
          await send(bot, chatId, `⏱ Frequency threshold for feature [${feature}] updated to ${executionTime}ms.`, msg);
          break;
        }

        case "!sudo": {
          // accept reply, numeric id or @username
          const who = await resolveSudoTarget(bot, msg, args, chatId);
          if (!who) {
            await send(bot, chatId, "⚠️ Target required: reply, user ID, or @username.", msg);
            break;
          }
          chatState.sudo = chatState.sudo || [];
          chatState.sudoNames = chatState.sudoNames || {};
          if (!chatState.sudo.includes(who.id)) chatState.sudo.push(who.id);
          chatState.sudoNames[who.id] = who.name;
          saveState();
          await send(bot, chatId, `✅ ꜱᴜᴅᴏ ᴀᴅᴅ: ${who.name} (${who.id})`, msg);
          break;
        }

        case "!rmsudo": {
          const who = await resolveSudoTarget(bot, msg, args, chatId);
          if (!who) {
            await send(bot, chatId, "⚠️ Target required: reply, user ID, or @username.", msg);
            break;
          }
          const before = (chatState.sudo || []).length;
          chatState.sudo = (chatState.sudo || []).filter((x) => x !== who.id);
          if (chatState.sudoNames) delete chatState.sudoNames[who.id];
          saveState();
          await send(
            bot,
            chatId,
            before === chatState.sudo.length
              ? `⚠️ ${who.id} is not in the sudo list`
              : `❌ ꜱᴜᴅᴏ ʜᴀᴛᴀʏᴀ: ${who.name} (${who.id})`,
            msg
          );
          break;
        }

        case "!listsudo":
        case "!sudolist": {
          const ids = (chatState.sudo || []).filter((x) => Number.isFinite(Number(x)));
          const names = chatState.sudoNames || {};
          if (!ids.length) {
            await send(bot, chatId, "⚠️ SUDO LIST EMPTY", msg);
            break;
          }
          const lines = [`👑 ꜱᴜᴅᴏ ʟɪꜱᴛ (${ids.length})`, ""];
          let i = 1;
          for (const id of ids) {
            let name = names[id];
            if (!name) {
              try {
                const chat = await bot.getChat(id);
                name = [chat.first_name, chat.last_name].filter(Boolean).join(" ") ||
                  (chat.username ? "@" + chat.username : String(id));
                chatState.sudoNames = chatState.sudoNames || {};
                chatState.sudoNames[id] = name;
              } catch (e) {
                name = String(id);
              }
            }
            lines.push(`${i++}. ${name} — \`${id}\``);
          }
          saveState();
          await send(bot, chatId, lines.join("\n"), msg);
          break;
        }
      }
      return;
    }

    // reactive intercept trigger pipelines
    const state = chatState[chatId] || {};
    const speedMapping = chatState.delay || { raid: 2000, nc: 5000, vn: 4000 };

    // RAID Target execution parsing
    if (state.raid?.target && msg.from) {
      const t = state.raid.target;
      let matchVerified = false;
      if (t.id && Number(msg.from.id) === Number(t.id)) matchVerified = true;
      else if (t.userObj?.id && Number(msg.from.id) === Number(t.userObj.id)) matchVerified = true;

      if (matchVerified) {
        // only the first handler blasts, the rest skip
        if (raidFired.get(chatId) === msg.message_id) return;
        raidFired.set(chatId, msg.message_id);
        if (raidFired.size > 50) {
          const firstKey = raidFired.keys().next().value;
          raidFired.delete(firstKey);
        }

        setTimeout(() => {
          let mention = "Target";
          try {
            mention = msg.from ? mentionFromUserObj(msg.from) : "Target";
          } catch (e) {}
          const body = `${mention} ${state.raid.raidText}`;
          // every bot sends
          BOTS.forEach((bt, i) => {
            setTimeout(() => {
              try {
                bt
                  .sendMessage(chatId, body, { disable_web_page_preview: true })
                  .catch(() => {});
              } catch (e) {}
            }, i * 60);
          });
        }, speedMapping.raid || 2000);
      }
    }

    // Voice Synthesis compilation intercept
    if (state.vn?.text) {
      const t = state.vn.target || null;
      let trackVoiceStream = false;
      if (!t) trackVoiceStream = true;
      else if (t.id && msg.from && Number(msg.from.id) === Number(t.id)) trackVoiceStream = true;

      if (msg.from?.id && bot.botInfo?.id && Number(msg.from.id) === Number(bot.botInfo.id)) {
        trackVoiceStream = false; // Prevents loops from self-triggering
      }

      if (trackVoiceStream && msg.from) {
        setTimeout(async () => {
          try {
            const fileName = path.join(__dirname, `vn_bot${botIndex}_${Date.now()}_${Math.floor(Math.random() * 1000)}.mp3`);
            const voiceLang = typeof state.vn.lang === "string" ? state.vn.lang : "ja";
            const audioEngine = new gTTS(state.vn.text, voiceLang);
            
            await new Promise((resolve, reject) => {
              audioEngine.save(fileName, (e) => e ? reject(e) : resolve());
            });
            await sendVoice(bot, chatId, fileName, msg);
          } catch (e) {}
        }, speedMapping.vn || 4000);
      }
    }
  };

  bot.on("message", handleIncoming);
  bot.on("channel_post", handleIncoming);        // channel posts
  bot.on("edited_channel_post", handleIncoming); // channel me edit bhi

  // bot ko jaha add kiya jaye, wo chat yaad rakh lo
  bot.on("my_chat_member", (upd) => {
    try {
      const chat = upd.chat;
      if (!chat || !chat.id) return;
      chatState[chat.id] = chatState[chat.id] || {};
      if (chat.type) chatState[chat.id].type = chat.type;
      saveState();
      console.log(`chat registered: ${chat.title || chat.username || chat.id}`);
    } catch (e) {}
  });
});
