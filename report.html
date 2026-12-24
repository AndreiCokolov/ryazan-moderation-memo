<!DOCTYPE html>
<html lang="ru" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ryazan [52] — Отчётность и сообщество</title>
<style>
  :root{
    --bg:#060a11; --bg2:#0f1724; --card:rgba(22,32,48,.86); --line:rgba(120,170,255,.18);
    --txt:#eaf2ff; --muted:#9fb2cc; --accent:#6fb7ff; --accent2:#8ef0b4;
    --warn:#ffb36b; --danger:#ff6b6b; --gold:#ffd76a; --blue:#3b82f6;
  }
  [data-theme="light"]{
    --bg:#eef3fb; --bg2:#fff; --card:rgba(255,255,255,.92); --line:rgba(20,60,120,.15);
    --txt:#0f1a2b; --muted:#5a6b82; --accent:#2a6fd6; --accent2:#1f9d5a;
    --warn:#c77700; --danger:#c62f2f; --gold:#b88600; --blue:#2563eb;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{
    font-family:'Segoe UI',system-ui,-apple-system,Roboto,sans-serif;
    background:var(--bg); color:var(--txt); line-height:1.6; min-height:100vh;
    transition:.3s; -webkit-tap-highlight-color:transparent;
  }
  #snowCanvas{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:0;opacity:.7}
  .aurora{position:fixed;inset:-20%;z-index:0;pointer-events:none;
    background:radial-gradient(40% 30% at 20% 15%,rgba(80,160,255,.2),transparent 60%),
               radial-gradient(35% 28% at 80% 10%,rgba(120,255,190,.15),transparent 60%),
               radial-gradient(45% 35% at 50% 90%,rgba(150,90,255,.17),transparent 65%);
    filter:blur(30px);animation:auroraMove 18s ease-in-out infinite alternate}
  @keyframes auroraMove{0%{transform:translate(-3%,-2%) scale(1)}50%{transform:translate(3%,2%) scale(1.08)}100%{transform:translate(-2%,3%) scale(1.03)}}
  .wrap{max-width:1220px;margin:0 auto;padding:0 16px;position:relative;z-index:3}

  .topbar{position:sticky;top:0;z-index:60;background:rgba(6,10,17,.9);backdrop-filter:blur(14px);border-bottom:1px solid var(--line);padding-top:env(safe-area-inset-top)}
  [data-theme="light"] .topbar{background:rgba(255,255,255,.92)}
  .topbar .inner{max-width:1220px;margin:0 auto;padding:9px 16px;display:flex;align-items:center;gap:9px;flex-wrap:wrap}
  .brand{font-weight:900;font-size:15px;white-space:nowrap}.brand span{color:var(--accent)}
  .spacer{flex:1}
  .search-box{flex:1;min-width:150px;max-width:360px}
  .search-box input{width:100%;background:var(--bg2);border:1px solid var(--line);border-radius:999px;padding:9px 14px;color:var(--txt);font-size:14px}
  .search-box input:focus{outline:none;border-color:var(--accent)}
  .theme-btn{background:var(--bg2);border:1px solid var(--line);color:var(--txt);border-radius:999px;padding:8px 13px;font-size:13px;cursor:pointer;font-weight:700;min-height:40px}
  .theme-btn:hover{border-color:var(--accent)}
  .auth-btn{background:linear-gradient(135deg,#6fb7ff,#8ef0b4);color:#06101f;border:none;border-radius:999px;padding:9px 15px;font-size:13px;font-weight:800;cursor:pointer;white-space:nowrap}
  .auth-btn.out{background:var(--bg2);color:var(--txt);border:1px solid var(--line)}
  .user-chip{font-size:13px;font-weight:800;white-space:nowrap;cursor:pointer;display:flex;align-items:center;gap:6px}
  .avatar-mini{width:24px;height:24px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:900;background:linear-gradient(135deg,#6fb7ff,#8ef0b4);color:#06101f;flex:0 0 auto;overflow:hidden}
  .avatar-mini img{width:100%;height:100%;object-fit:cover}

  .online-bar{position:sticky;top:52px;z-index:55;background:rgba(6,10,17,.86);backdrop-filter:blur(12px);border-bottom:1px solid var(--line);padding:7px 16px;display:flex;gap:9px;align-items:center;overflow-x:auto;font-size:13px}
  [data-theme="light"] .online-bar{background:rgba(255,255,255,.88)}
  .online-dot{width:8px;height:8px;border-radius:50%;background:var(--accent2);box-shadow:0 0 8px var(--accent2);flex:0 0 auto}
  .online-user{display:flex;align-items:center;gap:6px;cursor:pointer;padding:3px 9px;border-radius:999px;border:1px solid var(--line);background:var(--bg2);white-space:nowrap}
  .online-user:hover{border-color:var(--accent)}

  header{padding:26px 0 12px;text-align:center}
  .badge{display:inline-block;font-size:12px;letter-spacing:2px;text-transform:uppercase;color:var(--accent);border:1px solid var(--line);border-radius:999px;padding:5px 14px;margin-bottom:13px;background:var(--bg2)}
  h1{font-size:clamp(21px,5vw,34px);font-weight:900;margin-bottom:8px}
  h1 span{color:var(--accent)}
  .sub{color:var(--muted);font-size:14px;max-width:760px;margin:0 auto}

  .tabs{display:flex;gap:6px;overflow-x:auto;padding-bottom:6px;margin-bottom:12px}
  .tab{flex:0 0 auto;background:var(--bg2);border:1px solid var(--line);color:var(--txt);border-radius:999px;padding:8px 14px;font-size:13px;font-weight:700;cursor:pointer;white-space:nowrap}
  .tab.active{background:linear-gradient(135deg,#6fb7ff,#8ef0b4);color:#06101f;border-color:transparent}

  .card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:18px;margin-bottom:14px;backdrop-filter:blur(12px);box-shadow:0 8px 32px rgba(0,0,0,.28)}
  .card h2{font-size:17px;margin-bottom:12px}
  .card h3{font-size:15px;margin-bottom:10px;color:var(--accent)}
  .form-row{margin-bottom:12px}
  .form-row label{display:block;font-size:13px;color:var(--muted);margin-bottom:6px;font-weight:600}
  .form-row input,.form-row select,.form-row textarea{width:100%;background:var(--bg2);border:1px solid var(--line);border-radius:10px;padding:12px;color:var(--txt);font-size:16px;font-family:inherit;min-height:46px}
  .form-row textarea{min-height:74px;resize:vertical}
  .form-row input:focus,.form-row select:focus,.form-row textarea:focus{outline:none;border-color:var(--accent)}
  .row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
  .row3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px}
  .btn{background:linear-gradient(135deg,#6fb7ff,#8ef0b4);color:#06101f;border:none;border-radius:12px;padding:12px 20px;font-size:15px;font-weight:800;cursor:pointer;transition:.15s;min-height:46px;width:100%}
  .btn:hover{filter:brightness(1.08)} .btn:active{transform:scale(.98)}
  .btn.sec{background:var(--bg2);color:var(--txt);border:1px solid var(--line)}
  .btn.danger{background:rgba(255,107,107,.18);color:var(--danger);border:1px solid rgba(255,107,107,.4)}
  .btn.small{padding:8px 12px;font-size:13px;min-height:40px;width:auto}
  .msg{margin-top:8px;font-size:13px;color:var(--accent2);min-height:18px}

  .panel{display:none}
  .panel.show{display:block;animation:fade .3s ease}
  @keyframes fade{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}

  .table-wrap{overflow-x:auto;border:1px solid var(--line);border-radius:14px;background:var(--bg2)}
  table{width:100%;border-collapse:collapse;font-size:13px;min-width:760px}
  th,td{padding:8px 10px;text-align:left;border-bottom:1px solid rgba(120,170,255,.12);vertical-align:top}
  th{color:var(--muted);font-size:11.5px;text-transform:uppercase;letter-spacing:.4px;background:var(--bg2);position:sticky;top:0;z-index:2}
  tr:last-child td{border-bottom:none}
  tbody tr:hover{background:rgba(111,183,255,.06)}
  .num{font-variant-numeric:tabular-nums;font-weight:700}
  .pts{color:var(--gold)}
  .st{display:inline-block;padding:3px 9px;border-radius:999px;font-size:11.5px;font-weight:700}
  .st.ok{background:rgba(142,240,180,.16);color:var(--accent2);border:1px solid rgba(142,240,180,.4)}
  .st.no{background:rgba(255,107,107,.16);color:var(--danger);border:1px solid rgba(255,107,107,.4)}
  .st.wait{background:rgba(255,179,107,.16);color:var(--warn);border:1px solid rgba(255,179,107,.4)}
  .actions{display:flex;gap:6px;flex-wrap:wrap}
  .mini{padding:7px 11px;font-size:12.5px;border-radius:8px;border:1px solid var(--line);background:var(--bg2);color:var(--txt);cursor:pointer;min-height:38px}
  .mini:hover{border-color:var(--accent)}
  .stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:10px;margin-bottom:14px}
  .stat{background:var(--bg2);border:1px solid var(--line);border-radius:12px;padding:10px;text-align:center}
  .stat .v{font-size:20px;font-weight:900;color:var(--gold);font-variant-numeric:tabular-nums}
  .stat .k{font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:1px}
  .empty{padding:22px;text-align:center;color:var(--muted);font-size:14px}
  .hidden{display:none!important}
  .photo-thumb{width:60px;height:46px;object-fit:cover;border-radius:6px;border:1px solid var(--line);cursor:pointer}
  .no-photo{color:var(--muted);font-size:12px}
  .photo-preview{margin-top:8px;max-width:220px;max-height:160px;border-radius:10px;border:1px solid var(--line);display:none}
  .photo-preview.show{display:block}

  .role-tag{display:inline-block;font-size:11px;font-weight:800;padding:2px 8px;border-radius:999px;border:1px solid var(--line);margin-left:4px}
  .role-tag.owner{color:var(--blue);border-color:var(--blue)}
  .role-tag.gm{color:var(--gold);border-color:var(--gold)}
  .role-tag.zgm{color:var(--accent);border-color:var(--accent)}
  .role-tag.km{color:var(--accent2);border-color:var(--accent2)}
  .role-tag.senior{color:#c084fc;border-color:#c084fc}
  .role-tag.mod{color:#f472b6;border-color:#f472b6}
  .role-tag.junior{color:#a3a3a3;border-color:#a3a3a3}
  .checker{font-size:12px;color:var(--muted);white-space:nowrap}
  .checker b{color:var(--txt)}

  .profile-box{background:var(--bg2);border:1px solid var(--line);border-radius:18px;padding:18px;margin-bottom:14px}
  .phead{display:flex;align-items:center;gap:14px;margin-bottom:12px}
  .big-avatar{width:64px;height:64px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:24px;font-weight:900;color:#06101f;background:linear-gradient(135deg,#6fb7ff,#8ef0b4);overflow:hidden;flex:0 0 auto}
  .big-avatar img{width:100%;height:100%;object-fit:cover}
  .msg-item{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:11px 13px;margin-bottom:9px}
  .msg-item .mhead{font-size:12px;color:var(--muted);margin-bottom:4px}
  .msg-item .mhead b{color:var(--accent)}

  .reply-box{margin-top:10px;border-top:1px dashed rgba(120,170,255,.2);padding-top:10px}
  .reply{background:rgba(111,183,255,.08);border:1px solid rgba(111,183,255,.25);border-radius:10px;padding:9px 11px;margin-bottom:8px;font-size:13px}
  .reply .rhead{font-size:11.5px;color:var(--muted);margin-bottom:3px}
  .reply .rhead b{color:var(--accent)}
  .reply-role{font-size:10.5px;font-weight:800;padding:1px 6px;border-radius:999px;border:1px solid var(--line);margin-left:5px}
  .reply-role.owner{color:var(--blue);border-color:var(--blue)}
  .reply-role.gm{color:var(--gold);border-color:var(--gold)}
  .reply-role.zgm{color:var(--accent);border-color:var(--accent)}
  .reply-role.km{color:var(--accent2);border-color:var(--accent2)}
  .reply-input-row{display:flex;gap:8px;margin-top:8px}
  .reply-input-row input{flex:1;min-height:40px;padding:9px 11px;font-size:14px}

  .promo-status-big{display:inline-block;padding:6px 14px;border-radius:999px;font-weight:900;font-size:13px;margin:6px 0}
  .promo-status-big.ok{background:rgba(142,240,180,.18);color:var(--accent2);border:1px solid var(--accent2)}
  .promo-status-big.no{background:rgba(255,107,107,.18);color:var(--danger);border:1px solid var(--danger)}
  .promo-status-big.wait{background:rgba(255,179,107,.18);color:var(--warn);border:1px solid var(--warn)}

  .toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%) translateY(20px);background:var(--card);border:1px solid var(--line);color:var(--txt);padding:12px 18px;border-radius:12px;font-size:14px;font-weight:600;box-shadow:0 12px 40px rgba(0,0,0,.4);opacity:0;pointer-events:none;transition:.25s;z-index:100;max-width:calc(100% - 32px);text-align:center}
  .toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
  .music-float{position:fixed;right:18px;bottom:18px;z-index:70;width:54px;height:54px;border-radius:50%;border:none;background:linear-gradient(135deg,#5865F2,#7c8cff);color:#fff;font-size:22px;cursor:pointer;box-shadow:0 8px 26px rgba(88,101,242,.55)}
  .music-float.playing{animation:pulse 1.4s ease-in-out infinite}
  @keyframes pulse{0%,100%{box-shadow:0 8px 26px rgba(88,101,242,.55)}50%{box-shadow:0 8px 44px rgba(124,140,255,.95)}}
  footer{text-align:center;padding:28px 0 60px;color:var(--muted);font-size:13px;margin-top:18px}
  footer a{color:var(--accent);text-decoration:none}

  .auth-modal{position:fixed;inset:0;background:rgba(4,8,16,.82);backdrop-filter:blur(6px);z-index:120;display:none;align-items:center;justify-content:center;padding:16px}
  .auth-modal.show{display:flex}
  .auth-box{background:var(--card);border:1px solid var(--line);border-radius:20px;max-width:420px;width:100%;padding:24px 22px}
  .auth-box h3{font-size:20px;margin-bottom:14px;text-align:center}
  .auth-tabs{display:flex;gap:8px;margin-bottom:16px}
  .auth-tab{flex:1;padding:9px;text-align:center;border-radius:10px;cursor:pointer;border:1px solid var(--line);background:var(--bg2);font-size:13px;font-weight:700}
  .auth-tab.active{background:linear-gradient(135deg,#6fb7ff,#8ef0b4);color:#06101f;border-color:transparent}
  .auth-close{display:block;margin:12px auto 0;background:none;border:none;color:var(--muted);font-size:13px;cursor:pointer;text-decoration:underline}

  @media(max-width:720px){
    .wrap{padding:0 12px}
    .card{padding:14px;border-radius:14px}
    .row,.row3{grid-template-columns:1fr;gap:10px}
    header{padding:18px 0 8px}
    .table-wrap{overflow:visible;border:none;background:transparent}
    table{min-width:0;width:100%;display:block}
    thead{display:none}
    tbody{display:block}
    tbody tr{display:block;background:var(--bg2);border:1px solid var(--line);border-radius:14px;padding:12px;margin-bottom:10px}
    tbody td{display:flex;justify-content:space-between;align-items:flex-start;gap:10px;border:none;padding:5px 0;font-size:13.5px;text-align:right}
    tbody td::before{content:attr(data-label);color:var(--muted);font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:.4px;text-align:left;flex:0 0 auto;max-width:48%}
    tbody td .actions{justify-content:flex-end;width:100%}
    tbody td .actions button{flex:1 1 auto}
    .stats{grid-template-columns:repeat(2,1fr)}
    .btn{padding:13px 18px}
    .music-float{right:12px;bottom:12px;width:48px;height:48px;font-size:20px}
    .online-bar{top:56px}
  }
</style>
</head>
<body>

<canvas id="snowCanvas"></canvas>
<div class="aurora"></div>

<div class="topbar">
  <div class="inner">
    <div class="brand">Ryazan <span>[52]</span></div>
    <div class="search-box"><input type="text" id="globalSearch" placeholder="Поиск по никам и разделам..."></div>
    <div class="spacer"></div>
    <span class="user-chip" id="userChip"></span>
    <button class="auth-btn out" id="authOpen">Войти</button>
    <button class="theme-btn" id="themeBtn">☀</button>
  </div>
</div>

<div class="online-bar">
  <span class="online-dot"></span>
  <span style="color:var(--muted)">Онлайн:</span>
  <div id="onlineUsers" style="display:flex;gap:8px;align-items:center"></div>
</div>

<div class="wrap">
  <header>
    <div class="badge">Ryazan [52] · Отчётность и сообщество</div>
    <h1>Отчётность <span>модерации</span></h1>
    <p class="sub">Регистрация по почте, роли, онлайн, профили, отчёты, проверка ЗгМ/ГМ/КМ, повышения, тех-раздел с ответами. Баллы: 10 минут = 1, действие = 1, снятый префикс = 1, неактив −2/день.</p>
    <p style="margin-top:8px;font-size:13px"><a href="https://vk.me/join/rO370BtHqZYkwOG8VQtYJ6xoLDosfsAm2dM=" target="_blank" rel="noopener" style="color:var(--accent)">Чат отчётности в VK</a></p>
  </header>

  <div class="card" id="choiceCard">
    <h2>Разделы</h2>
    <div class="tabs">
      <button class="tab active" data-view="mod">Подать отчёт</button>
      <button class="tab" data-view="promo">Повышение</button>
      <button class="tab" data-view="staff">Проверка (ЗгМ/ГМ/КМ)</button>
      <button class="tab" data-view="profile">Профиль</button>
      <button class="tab" data-view="roles">Роли и краска</button>
      <button class="tab" data-view="accounts">Аккаунты</button>
      <button class="tab" data-view="tech">Тех-раздел</button>
    </div>

    <div id="viewMod" class="view">
      <div class="card">
        <h2>Мои итоги</h2>
        <div class="row">
          <div class="form-row"><label for="myNick">Введите ваш ник</label><input type="text" id="myNick" placeholder="Ваш ник"></div>
          <div class="form-row" style="display:flex;align-items:flex-end"><button class="btn" id="myLoad" style="width:100%">Показать итоги</button></div>
        </div>
        <div id="mySummary"></div>
      </div>

      <div class="form-block" id="f-norm">
        <div class="row">
          <div class="form-row"><label for="nNick">Nick_Name</label><input type="text" id="nNick" placeholder="Ваш ник"></div>
          <div class="form-row"><label for="nRank">Должность</label>
            <select id="nRank">
              <option value="junior">Младший модератор</option>
              <option value="mod">Модератор</option>
              <option value="senior">Ст. модератор</option>
            </select>
          </div>
        </div>
        <div class="row3">
          <div class="form-row"><label for="nDate">Дата</label><input type="date" id="nDate"></div>
          <div class="form-row"><label for="nActions">Действия</label><input type="number" id="nActions" min="0" value="0" inputmode="numeric"></div>
          <div class="form-row"><label for="nMinutes">Минуты в Discord</label><input type="number" id="nMinutes" min="0" value="0" inputmode="numeric"></div>
        </div>
        <div class="row">
          <div class="form-row"><label for="nPrefix">Снято префиксов</label><input type="number" id="nPrefix" min="0" value="0" inputmode="numeric"></div>
          <div class="form-row"><label for="nInactive">Неактив (дней)</label><input type="number" id="nInactive" min="0" value="0" inputmode="numeric"></div>
        </div>
        <div class="form-row"><label for="nDesc">Опишите действия за день</label><textarea id="nDesc" placeholder="Что сделали..."></textarea></div>
        <div class="form-row"><label for="nPhoto">Доказательства (скрин)</label><input type="file" id="nPhoto" accept="image/*"></div>
        <img class="photo-preview" id="nPreview" alt="Превью">
        <button class="btn" id="nSend">Отправить #НОРМАМОДЕРА</button>
        <div class="msg" id="nMsg"></div>
      </div>

      <div class="card" style="margin-top:14px">
        <h2>Мои отчёты</h2>
        <div id="modList"></div>
      </div>
    </div>

    <div id="viewPromo" class="view hidden">
      <div class="card">
        <h2>Заявка на повышение</h2>
        <div class="form-row"><label for="prNick">Ваш ник</label><input type="text" id="prNick" placeholder="Ник"></div>
        <div class="form-row"><label for="prFrom">Текущая должность</label>
          <select id="prFrom">
            <option value="junior">Младший модератор</option>
            <option value="mod">Модератор</option>
            <option value="senior">Ст. модератор</option>
          </select>
        </div>
        <div class="form-row"><label for="prTo">Желаемая должность</label>
          <select id="prTo">
            <option value="mod">Модератор</option>
            <option value="senior">Ст. модератор</option>
            <option value="km">Куратор Модерации</option>
          </select>
        </div>
        <div class="form-row"><label for="prComment">Комментарий</label><textarea id="prComment" placeholder="Почему вы готовы..."></textarea></div>
        <button class="btn" id="prSend">Отправить заявку</button>
        <div class="msg" id="prMsg"></div>
      </div>
      <div class="card">
        <h2>Мои заявки — статус</h2>
        <div id="promoList"></div>
      </div>
    </div>

    <div id="viewStaff" class="view hidden">
      <div id="staffGate">
        <div class="form-row"><label for="staffNick">Ваш ник</label><input type="text" id="staffNick" placeholder="Ник из списка STAFF"></div>
        <div class="form-row"><label for="staffCode">Код</label><input type="password" id="staffCode" placeholder="Код"></div>
        <button class="btn" id="staffLogin">Войти в проверку</button>
        <div class="msg" id="staffMsg"></div>
      </div>
      <div id="staffPanel" class="hidden">
        <div class="stats" id="staffStats"></div>
        <div class="row" style="margin-bottom:12px">
          <div class="form-row" style="margin-bottom:0"><label for="cSearch">Поиск по нику</label><input type="text" id="cSearch" placeholder="Ник..."></div>
          <div class="form-row" style="margin-bottom:0"><label for="cDate">Дата</label><select id="cDate"><option value="">Все даты</option></select></div>
        </div>
        <div id="staffTable"></div>

        <div class="card" style="margin-top:14px">
          <h2>Заявки на повышение</h2>
          <div id="staffPromos"></div>
        </div>

        <div class="card" style="margin-top:14px">
          <h2>Тех-раздел — обращения</h2>
          <div id="staffTech"></div>
        </div>

        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:12px">
          <button class="btn sec small" id="exportBtn">Скачать JSON</button>
          <button class="btn sec small" id="importBtn">Загрузить JSON</button>
          <input type="file" id="importFile" accept=".json" class="hidden">
          <button class="btn danger small" id="resetBtn">Сбросить всё</button>
          <button class="btn sec small" id="logoutBtn">Выйти</button>
        </div>
        <div class="msg" id="ioMsg"></div>
      </div>
    </div>

    <div id="viewProfile" class="view hidden">
      <div id="profileContent"><p style="color:var(--muted)">Войдите или выберите пользователя в панели онлайн.</p></div>
    </div>

    <div id="viewRoles" class="view hidden">
      <div id="rolesContent"></div>
    </div>

    <div id="viewAccounts" class="view hidden">
      <div class="card">
        <h2>Управление аккаунтами</h2>
        <div class="form-row"><label for="accSearch">Поиск по нику / почте</label><input type="text" id="accSearch" placeholder="Ник или почта..."></div>
        <div id="accountsList"></div>
      </div>
    </div>

    <div id="viewTech" class="view hidden">
      <div class="card">
        <h2>Тех-раздел — заявка на баг / идею</h2>
        <div class="form-row"><label for="tNick">Ваш ник</label><input type="text" id="tNick" placeholder="Ник"></div>
        <div class="form-row"><label for="tType">Тип</label>
          <select id="tType">
            <option value="Баг">Баг</option>
            <option value="Идея">Идея</option>
            <option value="Ошибка на сайте">Ошибка на сайте</option>
            <option value="Другое">Другое</option>
          </select>
        </div>
        <div class="form-row"><label for="tText">Описание</label><textarea id="tText" placeholder="Опишите проблему или идею..."></textarea></div>
        <div style="display:flex;gap:8px;flex-wrap:wrap">
          <button class="btn small" id="tSend">Отправить заявку</button>
          <button class="btn sec small" id="tMail">Отправить на почту</button>
          <button class="btn sec small" id="tCopy">Скопировать текст</button>
        </div>
        <div class="msg" id="tMsg"></div>
        <p style="font-size:12px;color:var(--muted);margin-top:10px">Почта: <b>andreicokolow0405@gmail.com</b>.</p>
      </div>
      <div class="card">
        <h2>Мои заявки</h2>
        <div id="techList"></div>
      </div>
    </div>
  </div>

  <footer>
    Ryazan [52] · отчётность · <a href="https://vk.me/join/rO370BtHqZYkwOG8VQtYJ6xoLDosfsAm2dM=" target="_blank" rel="noopener">Чат отчётности</a> · <a href="index.html">К памятке</a>
  </footer>
</div>

<button class="music-float" id="musicBtn" title="Музыка">🎵</button>
<div class="toast" id="toast"></div>

<div class="auth-modal" id="authModal">
  <div class="auth-box">
    <h3 id="authTitle">Вход</h3>
    <div class="auth-tabs">
      <div class="auth-tab active" id="tabLogin">Вход</div>
      <div class="auth-tab" id="tabReg">Регистрация</div>
    </div>
    <div class="form-row"><label for="authNick">Ник</label><input type="text" id="authNick" placeholder="Ваш ник"></div>
    <div class="form-row" id="authEmailRow" style="display:none"><label for="authEmail">Почта</label><input type="email" id="authEmail" placeholder="email@example.com"></div>
    <div class="form-row"><label for="authPass">Пароль</label><input type="password" id="authPass" placeholder="Пароль"></div>
    <button class="btn" id="authSubmit">Войти</button>
    <div class="msg" id="authMsg" style="text-align:center"></div>
    <button class="auth-close" id="authClose">Закрыть</button>
  </div>
</div>

<script>
const STAFF = {
  'Andrei_Cokolov': {code:'RC-2027',  role:'owner',  label:'Руководитель Модерации (сайт)', vk:'https://vk.com/id753902576'},
  'Vlad_Pinchuk':   {code:'GM-VLAD-2027', role:'gm', label:'Главный Модератор', vk:'https://vk.ru/d_vladik_b'},
  'Cokolov':        {code:'ZGM-COKOLOV-2027', role:'zgm', label:'Зам. Главного Модератора', vk:'https://vk.ru/venom5031'},
  'Adamay_Whiskey': {code:'ZGM-ADAMAY-2027', role:'zgm', label:'Зам. Главного Модератора', vk:'https://vk.ru/adamaywhiskey'},
  'KM_Nick':        {code:'KM-2027', role:'km', label:'Куратор Модерации'}
};
const ROLES = {
  owner:'Руководитель Модерации (сайт)', gm:'Главный Модератор', zgm:'Заместитель Главного Модератора',
  km:'Куратор Модерации', senior:'Старший модератор', mod:'Модератор', junior:'Младший Модератор'
};
const ROLE_COLORS = {
  owner:'#3b82f6', gm:'#ffd76a', zgm:'#6fb7ff', km:'#8ef0b4',
  senior:'#c084fc', mod:'#f472b6', junior:'#a3a3a3'
};
const PROMO_RULES = {
  junior_to_mod:{role:'mod',needPoints:25,needDays:7},
  mod_to_senior:{role:'senior',needPoints:100,needDays:15},
  senior_to_km:{role:'km',needPoints:0,needDays:15}
};

(function(){
  const $=id=>document.getElementById(id);
  const LS='ryazan_system_v9';
  const THEME_KEY='ryazanTheme';

  function load(){
    try{return JSON.parse(localStorage.getItem(LS)||'null')||{users:[],rows:[],current:null,msgs:[],promos:[],techs:[]};}
    catch(e){return {users:[],rows:[],current:null,msgs:[],promos:[],techs:[]};}
  }
  function save(d){localStorage.setItem(LS,JSON.stringify(d));}
  let data=load();
  if(!data.promos)data.promos=[];
  if(!data.techs)data.techs=[];
  let staffSession=null;
  let photoData='';

  function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
  function hash(s){let h=0;for(let i=0;i<s.length;i++){h=(h<<5)-h+s.charCodeAt(i);h|=0;}return 'h'+Math.abs(h);}
  function isEmail(v){return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v);}
  function fmtDate(d){if(!d)return '';return new Date(d+'T00:00:00').toLocaleDateString('ru-RU');}
  function calcPoints(r){
    const min=Math.floor((parseInt(r.minutes)||0)/10);
    const act=parseInt(r.actions)||0;
    const pre=parseInt(r.prefix)||0;
    const inact=(parseInt(r.inactive)||0)*2;
    return {min,act,pre,inact,total:min+act+pre-inact};
  }
  function toast(t){
    const el=$('toast');el.textContent=t;el.classList.add('show');
    clearTimeout(el._t);el._t=setTimeout(()=>el.classList.remove('show'),2200);
  }
  function getStaff(nick){
    const k=Object.keys(STAFF).find(k=>k.toLowerCase()===nick.toLowerCase());
    return k?{nick:k,...STAFF[k]}:null;
  }
  function userRole(nick){
    const u=data.users.find(x=>x.nick.toLowerCase()===nick.toLowerCase());
    if(u && u.role) return u.role;
    const st=getStaff(nick);
    return st?st.role:null;
  }
  function roleLabel(role){return ROLES[role]||'Пользователь';}
  function roleColor(role){return ROLE_COLORS[role]||'var(--txt)';}
  function isOwnerNow(){
    return data.current && userRole(data.current)==='owner';
  }

  function applyTheme(t){
    document.documentElement.setAttribute('data-theme',t);
    $('themeBtn').textContent=t==='dark'?'☀':'🌙';
    localStorage.setItem(THEME_KEY,t);
  }
  applyTheme(localStorage.getItem(THEME_KEY)||'dark');
  $('themeBtn').onclick=()=>applyTheme(document.documentElement.getAttribute('data-theme')==='dark'?'light':'dark');

  document.querySelectorAll('.tab').forEach(t=>{
    t.onclick=()=>{
      document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));
      t.classList.add('active');
      document.querySelectorAll('.view').forEach(v=>v.classList.add('hidden'));
      $('view'+t.dataset.view.charAt(0).toUpperCase()+t.dataset.view.slice(1)).classList.remove('hidden');
      if(t.dataset.view==='accounts') renderAccounts();
      if(t.dataset.view==='roles') renderRoles();
    };
  });

  /* РЕГИСТРАЦИЯ / ВХОД */
  let authMode='login';
  let pendingCode=null;
  function openAuth(m){
    authMode=m;
    $('authModal').classList.add('show');
    $('authTitle').textContent=m==='login'?'Вход':(pendingCode?'Подтверждение почты':'Регистрация');
    $('tabLogin').classList.toggle('active',m==='login');
    $('tabReg').classList.toggle('active',m==='reg');
    $('authEmailRow').style.display=m==='reg'?'block':'none';
    $('authSubmit').textContent=m==='login'?'Войти':(pendingCode?'Подтвердить':'Зарегистрироваться');
    $('authMsg').textContent='';
  }
  $('tabLogin').onclick=()=>openAuth('login');
  $('tabReg').onclick=()=>openAuth('reg');
  $('authClose').onclick=()=>$('authModal').classList.remove('show');
  $('authModal').addEventListener('click',e=>{if(e.target===$('authModal'))$('authModal').classList.remove('show');});

  $('authSubmit').onclick=()=>{
    const nick=$('authNick').value.trim();
    const email=$('authEmail').value.trim();
    const pass=$('authPass').value;
    if(!nick||!pass){$('authMsg').textContent='Заполните ник и пароль.';return;}
    if(authMode==='reg'){
      if(!pendingCode){
        if(data.users.some(u=>u.nick.toLowerCase()===nick.toLowerCase())){$('authMsg').textContent='Такой ник уже есть.';return;}
        if(!isEmail(email)){$('authMsg').textContent='Введите корректную почту.';return;}
        if(data.users.some(u=>u.email && u.email.toLowerCase()===email.toLowerCase())){$('authMsg').textContent='Почта уже используется.';return;}
        pendingCode=String(Math.floor(100000+Math.random()*900000));
        $('authMsg').innerHTML='Код подтверждения (демо): <b>'+pendingCode+'</b>. Введите его в поле пароля.';
        $('authPass').value='';
        $('authPass').placeholder='Код из письма';
        $('authSubmit').textContent='Подтвердить';
        return;
      }
      if(pass!==pendingCode){$('authMsg').textContent='Неверный код.';return;}
      const st=getStaff(nick);
      data.users.push({nick,email,pass:hash(pendingCode),role:st?st.role:null,avatar:'',date:new Date().toLocaleDateString('ru-RU'),daysOnPost:0,postDate:new Date().toISOString().slice(0,10)});
      data.current=nick;
      pendingCode=null;
      $('authPass').placeholder='Пароль';
      save(data);
      $('authModal').classList.remove('show');
      updateUI();renderOnline();renderProfile();
      toast('Регистрация выполнена');
      return;
    }
    if(getStaff(nick) && pass===getStaff(nick).code){
      data.current=nick; save(data);
      $('authModal').classList.remove('show');
      updateUI();renderOnline();renderProfile();
      toast('Вход выполнен');
      return;
    }
    const u=data.users.find(x=>x.nick.toLowerCase()===nick.toLowerCase());
    if(!u||u.pass!==hash(pass)){$('authMsg').textContent='Неверный ник или пароль.';return;}
    data.current=u.nick; save(data);
    $('authModal').classList.remove('show');
    updateUI();renderOnline();renderProfile();
    toast('Вход выполнен');
  };

  function currentUser(){return data.users.find(u=>u.nick===data.current)||null;}

  function updateUI(){
    const chip=$('userChip');
    const btn=$('authOpen');
    if(data.current){
      const u=currentUser()||{nick:data.current,role:getStaff(data.current)?.role};
      const role=userRole(data.current);
      chip.innerHTML=`<span class="avatar-mini">${u.avatar?`<img src="${u.avatar}">`:data.current[0].toUpperCase()}</span><span style="color:${roleColor(role)}">${esc(data.current)}</span>`;
      chip.onclick=()=>{document.querySelector('.tab[data-view="profile"]').click();renderProfile(data.current);};
      btn.textContent='Выйти'; btn.classList.remove('out');
      btn.onclick=()=>{data.current=null;save(data);updateUI();renderOnline();};
    }else{
      chip.innerHTML='';
      btn.textContent='Войти'; btn.classList.add('out');
      btn.onclick=()=>openAuth('login');
    }
    renderRoles();
    if(document.querySelector('.tab[data-view="accounts"]').classList.contains('active')) renderAccounts();
  }

  function renderOnline(){
    const box=$('onlineUsers');
    const set=new Map();
    data.users.forEach(u=>set.set(u.nick,{nick:u.nick,avatar:u.avatar||'',role:userRole(u.nick)}));
    Object.keys(STAFF).forEach(nick=>{
      if(!set.has(nick)) set.set(nick,{nick,avatar:'',role:STAFF[nick].role});
      else set.get(nick).role=STAFF[nick].role;
    });
    const list=[...set.values()];
    if(!list.length){box.innerHTML='<span style="color:var(--muted)">пока никого</span>';return;}
    box.innerHTML=list.map(u=>{
      const role=u.role;const color=roleColor(role);
      const av=u.avatar?`<img src="${u.avatar}">`:u.nick[0].toUpperCase();
      const isStaff=!!Object.keys(STAFF).find(k=>k.toLowerCase()===u.nick.toLowerCase());
      return `<div class="online-user" data-nick="${esc(u.nick)}" title="${esc(roleLabel(role))}">
        <span class="avatar-mini">${av}</span>
        <span style="color:${color}">${esc(u.nick)}</span>
        ${isStaff?'<span style="font-size:10px;color:var(--muted)">staff</span>':''}
      </div>`;
    }).join('');
    box.querySelectorAll('.online-user').forEach(el=>{
      el.onclick=()=>{renderProfile(el.dataset.nick);document.querySelector('.tab[data-view="profile"]').click();};
    });
  }

  function renderProfile(nick){
    const el=$('profileContent');
    const n=nick||data.current;
    if(!n){el.innerHTML='<p style="color:var(--muted)">Войдите или выберите пользователя в панели онлайн.</p>';return;}
    const u=data.users.find(x=>x.nick.toLowerCase()===n.toLowerCase())||{nick:n,role:getStaff(n)?.role};
    const role=userRole(n);
    const isMe=data.current && data.current.toLowerCase()===n.toLowerCase();
    const owner=isOwnerNow();
    el.innerHTML=`
      <div class="profile-box">
        <div class="phead">
          <div class="big-avatar">${u.avatar?`<img src="${u.avatar}">`:n[0].toUpperCase()}</div>
          <div>
            <div style="font-size:20px;font-weight:900;color:${roleColor(role)}">${esc(n)}</div>
            <span class="role-tag ${role||''}">${roleLabel(role)}</span>
          </div>
        </div>
        <p style="color:var(--muted);font-size:13.5px;margin-bottom:10px">Почта: ${u.email?esc(u.email):'—'} · Регистрация: ${u.date||'—'} · Дней на посту: ${u.daysOnPost||0} · Дата постановки: ${u.postDate?fmtDate(u.postDate):'—'}</p>
        ${isMe||owner?`
          <div class="form-row"><label for="profAvatar">Аватарка (фото)</label><input type="file" id="profAvatar" accept="image/*"></div>
          <div class="form-row"><label for="profEmail">Почта</label><input type="email" id="profEmail" value="${u.email?esc(u.email):''}"></div>
          <button class="btn small" id="profSave">Сохранить профиль</button>
          <div class="msg" id="profMsg"></div>
        `:''}
        ${owner && !isMe ? `
          <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px">
            <button class="btn sec small" id="profResetPass">Сбросить пароль</button>
            <button class="btn danger small" id="profDelete">Удалить аккаунт</button>
          </div>
        `:''}
        <h3 style="margin-top:14px">Сообщения</h3>
        <div id="profileMsgs"></div>
        ${data.current?`
          <div class="form-row"><label for="profMsg">Написать сообщение</label><textarea id="profMsg" placeholder="Ваше сообщение..."></textarea></div>
          <button class="btn small" id="profSend">Отправить</button>
          <div class="msg" id="profMsgOut"></div>
        `:''}
      </div>`;
    renderProfileMsgs(n);
    if(isMe||owner){
      $('profAvatar').addEventListener('change',e=>{
        const f=e.target.files[0]; if(!f)return;
        if(f.size>1.5*1024*1024){alert('Файл больше 1.5 МБ');return;}
        const r=new FileReader();
        r.onload=()=>{u.avatar=r.result;save(data);updateUI();renderOnline();renderProfile(n);toast('Аватар обновлён');};
        r.readAsDataURL(f);
      });
      $('profSave').onclick=()=>{
        const em=$('profEmail').value.trim();
        if(em && !isEmail(em)){$('profMsg').textContent='Некорректная почта.';return;}
        u.email=em; save(data); $('profMsg').textContent='Сохранено.';toast('Профиль сохранён');
      };
    }
    if(owner && !isMe){
      $('profResetPass').onclick=()=>{
        const np=prompt('Новый пароль для '+n+':');
        if(np===null||!np.trim())return;
        u.pass=hash(np.trim());
        save(data);toast('Пароль сброшен');
      };
      $('profDelete').onclick=()=>{
        if(!confirm('Удалить аккаунт '+n+'? Действие необратимо.'))return;
        data.users=data.users.filter(x=>x.nick.toLowerCase()!==n.toLowerCase());
        save(data);updateUI();renderOnline();renderAccounts();
        document.querySelector('.tab[data-view="accounts"]').click();
        toast('Аккаунт удалён');
      };
    }
    const send=$('profSend');
    if(send) send.onclick=()=>{
      const text=$('profMsg').value.trim();
      if(!text){$('profMsgOut').textContent='Введите сообщение.';return;}
      data.msgs.unshift({from:data.current,to:n,text,date:new Date().toLocaleString('ru-RU')});
      save(data);$('profMsg').value='';renderProfileMsgs(n);toast('Сообщение отправлено');
    };
  }
  function renderProfileMsgs(n){
    const el=$('profileMsgs'); if(!el)return;
    const arr=data.msgs.filter(m=>m.to.toLowerCase()===n.toLowerCase()||m.from.toLowerCase()===n.toLowerCase());
    el.innerHTML=arr.length?arr.map(m=>`<div class="msg-item"><div class="mhead"><b>${esc(m.from)}</b> → ${esc(m.to)} · ${esc(m.date)}</div><div>${esc(m.text)}</div></div>`).join(''):'<p style="color:var(--muted);font-size:13px">Сообщений нет.</p>';
  }

  function renderRoles(){
    const el=$('rolesContent');
    const isOwner=isOwnerNow();
    if(!isOwner){el.innerHTML='<p style="color:var(--muted)">Управление ролями доступно только Руководителю Модерации (сайт).</p>';return;}
    el.innerHTML=`<h3>Выдать роль / краску</h3>
      <div class="form-row"><label for="roleNick">Ник</label>
        <select id="roleNick">${data.users.map(u=>`<option value="${esc(u.nick)}">${esc(u.nick)}</option>`).join('')}</select>
      </div>
      <div class="form-row"><label for="roleSelect">Роль</label>
        <select id="roleSelect">
          <option value="">Пользователь</option>
          <option value="gm">Главный Модератор</option>
          <option value="zgm">Заместитель Главного Модератора</option>
          <option value="km">Куратор Модерации</option>
          <option value="senior">Старший модератор</option>
          <option value="mod">Модератор</option>
          <option value="junior">Младший Модератор</option>
        </select>
      </div>
      <button class="btn small" id="roleApply">Применить</button>
      <div class="msg" id="roleMsg"></div>`;
    $('roleApply').onclick=()=>{
      const nick=$('roleNick').value;
      const role=$('roleSelect').value;
      const u=data.users.find(x=>x.nick===nick);
      if(!u)return;
      u.role=role||null;
      save(data); updateUI(); renderOnline();
      $('roleMsg').textContent='Роль обновлена.';
      toast('Роль обновлена');
    };
  }

  /* ===== УПРАВЛЕНИЕ АККАУНТАМИ (только owner) ===== */
  function renderAccounts(){
    const el=$('accountsList');
    if(!isOwnerNow()){
      el.innerHTML='<p style="color:var(--muted)">Доступно только Руководителю Модерации (сайт).</p>';
      return;
    }
    const q=($('accSearch').value||'').toLowerCase().trim();
    const list=data.users.filter(u=>!q||u.nick.toLowerCase().includes(q)||(u.email||'').toLowerCase().includes(q));
    if(!list.length){el.innerHTML='<div class="empty">Пользователей нет.</div>';return;}
    el.innerHTML=`<div class="table-wrap"><table>
      <thead><tr><th>Ник</th><th>Почта</th><th>Роль</th><th>Дней</th><th>Действия</th></tr></thead>
      <tbody>${list.map(u=>{
        const role=u.role||'user';
        return `<tr data-nick="${esc(u.nick)}">
          <td data-label="Ник"><b>${esc(u.nick)}</b></td>
          <td data-label="Почта" style="font-size:12.5px;color:var(--muted)">${u.email?esc(u.email):'—'}</td>
          <td data-label="Роль"><span class="role-tag ${role}">${roleLabel(role)}</span></td>
          <td data-label="Дней" class="num">${u.daysOnPost||0}</td>
          <td data-label="Действия"><div class="actions">
            <button class="mini" data-uact="open" data-nick="${esc(u.nick)}">Открыть</button>
            <button class="mini" data-uact="edit" data-nick="${esc(u.nick)}">Редактировать</button>
            <button class="mini no" data-uact="del" data-nick="${esc(u.nick)}">Удалить</button>
          </div></td>
        </tr>`;
      }).join('')}</tbody></table></div>`;
  }
  $('accSearch').addEventListener('input',renderAccounts);

  document.addEventListener('click',e=>{
    const btn=e.target.closest('button[data-uact]');
    if(!btn)return;
    if(!isOwnerNow()){toast('Нет прав');return;}
    const nick=btn.dataset.nick;
    const u=data.users.find(x=>x.nick.toLowerCase()===nick.toLowerCase());
    if(!u)return;
    const act=btn.dataset.uact;
    if(act==='open'){
      renderProfile(u.nick);
      document.querySelector('.tab[data-view="profile"]').click();
    } else if(act==='edit'){
      const newNick=prompt('Новый ник:',u.nick); if(newNick===null)return;
      const newEmail=prompt('Почта:',u.email||''); if(newEmail===null)return;
      const newRole=prompt('Роль (owner/gm/zgm/km/senior/mod/junior или пусто):',u.role||''); if(newRole===null)return;
      const newDays=prompt('Дней на посту:',String(u.daysOnPost||0)); if(newDays===null)return;
      const newPostDate=prompt('Дата постановки (YYYY-MM-DD):',u.postDate||''); if(newPostDate===null)return;
      const newPass=prompt('Новый пароль (оставьте пустым, чтобы не менять):'); if(newPass===null)return;
      if(newNick && newNick!==u.nick){
        if(data.users.some(x=>x.nick.toLowerCase()===newNick.toLowerCase())){toast('Ник уже занят');return;}
        if(data.current===u.nick) data.current=newNick;
        u.nick=newNick;
      }
      if(newEmail && !isEmail(newEmail)){toast('Некорректная почта');return;}
      u.email=newEmail||'';
      u.role=newRole||null;
      u.daysOnPost=parseInt(newDays)||0;
      u.postDate=newPostDate||u.postDate||'';
      if(newPass.trim())u.pass=hash(newPass.trim());
      save(data);updateUI();renderOnline();renderAccounts();
      toast('Аккаунт обновлён');
    } else if(act==='del'){
      if(u.nick===data.current){toast('Нельзя удалить самого себя');return;}
      if(!confirm('Удалить аккаунт '+u.nick+'?'))return;
      data.users=data.users.filter(x=>x.nick.toLowerCase()!==u.nick.toLowerCase());
      save(data);updateUI();renderOnline();renderAccounts();
      toast('Аккаунт удалён');
    }
  });

  function acceptedPoints(nick){
    const rows=data.rows.filter(r=>(r.nick||'').toLowerCase()===nick.toLowerCase() && r.status==='Принят');
    return rows.reduce((s,r)=>s+calcPoints(r).total,0);
  }
  function renderMySummary(nick){
    const el=$('mySummary');
    if(!nick){el.innerHTML='<p style="color:var(--muted)">Введите ник, чтобы увидеть итоги.</p>';return;}
    const rows=data.rows.filter(r=>(r.nick||'').toLowerCase()===nick.toLowerCase());
    if(!rows.length){el.innerHTML='<p style="color:var(--muted)">Отчётов по этому нику пока нет.</p>';return;}
    const total=rows.length;
    const accepted=rows.filter(r=>r.status==='Принят');
    const rejected=rows.filter(r=>r.status==='Отклонён');
    const waiting=rows.filter(r=>r.status==='На проверке');
    let min=0, act=0, pre=0, inact=0, ptsAll=0, ptsAcc=0;
    rows.forEach(r=>{const p=calcPoints(r);min+=p.min;act+=p.act;pre+=p.pre;inact+=p.inact;ptsAll+=p.total;if(r.status==='Принят')ptsAcc+=p.total;});
    const rankMap={junior:'Младший модератор',mod:'Модератор',senior:'Ст. модератор'};
    const lastRank=rows[0]?.rank?rankMap[rows[0].rank]:'—';
    const u=data.users.find(x=>x.nick.toLowerCase()===nick.toLowerCase());
    el.innerHTML=`
      <div class="profile-box">
        <div class="phead">
          <div class="big-avatar">${nick[0].toUpperCase()}</div>
          <div>
            <div style="font-size:20px;font-weight:900">${esc(nick)}</div>
            <span class="role-tag">${esc(lastRank)}</span>
          </div>
        </div>
        <div class="stats" style="margin-top:10px">
          <div class="stat"><div class="v">${total}</div><div class="k">Отчётов</div></div>
          <div class="stat"><div class="v" style="color:var(--accent2)">${accepted.length}</div><div class="k">Принято</div></div>
          <div class="stat"><div class="v" style="color:var(--danger)">${rejected.length}</div><div class="k">Отклонено</div></div>
          <div class="stat"><div class="v" style="color:var(--warn)">${waiting.length}</div><div class="k">На проверке</div></div>
          <div class="stat"><div class="v">${ptsAcc}</div><div class="k">Баллов (принято)</div></div>
          <div class="stat"><div class="v">${ptsAll}</div><div class="k">Баллов (всего)</div></div>
        </div>
        <div class="calc-result show" style="margin-top:10px">
          <div class="row"><span class="k">Минуты (в баллах)</span><span class="v">${min}</span></div>
          <div class="row"><span class="k">Действия</span><span class="v">${act}</span></div>
          <div class="row"><span class="k">Снятые префиксы</span><span class="v">${pre}</span></div>
          <div class="row"><span class="k">Неактив (штраф)</span><span class="v" style="color:var(--danger)">−${inact}</span></div>
          <div class="row"><span class="k">Дней на посту</span><span class="v">${u?.daysOnPost||0}</span></div>
          <div class="row"><span class="k">Дата постановки</span><span class="v">${u?.postDate?fmtDate(u.postDate):'—'}</span></div>
        </div>
      </div>`;
  }
  $('myLoad').onclick=()=>{
    const nick=$('myNick').value.trim();
    if(!nick){$('mySummary').innerHTML='<p style="color:var(--danger)">Введите ник.</p>';return;}
    renderMySummary(nick);
    $('nNick').value=nick;
    renderModByNick(nick);
  };
  function renderModByNick(nick){
    const el=$('modList');
    const rows=data.rows.filter(r=>(r.nick||'').toLowerCase()===nick.toLowerCase());
    if(!rows.length){el.innerHTML='<div class="empty">Отчётов пока нет.</div>';return;}
    el.innerHTML=`<div class="table-wrap"><table>
      <thead><tr><th>Дата</th><th>Ник</th><th>Баллы</th><th>Статус</th><th>Проверил</th><th>Описание</th></tr></thead>
      <tbody>${rows.map(r=>{
        const p=calcPoints(r);
        const sc=r.status==='Принят'?'ok':(r.status==='Отклонён'?'no':'wait');
        return `<tr>
          <td data-label="Дата">${fmtDate(r.date)}</td>
          <td data-label="Ник">${esc(r.nick)}</td>
          <td data-label="Баллы" class="num pts">${p.total}</td>
          <td data-label="Статус"><span class="st ${sc}">${r.status}</span></td>
          <td data-label="Проверил"><span class="checker">${r.checker?`<b>${esc(r.checker)}</b> ${r.checkDate||''}`:'—'}</span></td>
          <td data-label="Описание" style="color:var(--muted);font-size:12.5px">${esc(r.desc||'—')}</td>
        </tr>`;
      }).join('')}</tbody></table></div>`;
  }

  $('nPhoto').addEventListener('change',e=>{
    const f=e.target.files[0];
    if(!f){photoData='';$('nPreview').classList.remove('show');return;}
    if(f.size>1.5*1024*1024){alert('Файл больше 1.5 МБ');e.target.value='';return;}
    const r=new FileReader();
    r.onload=()=>{photoData=r.result;$('nPreview').src=photoData;$('nPreview').classList.add('show');};
    r.readAsDataURL(f);
  });
  $('nSend').onclick=()=>{
    const nick=$('nNick').value.trim()||data.current||'';
    const rank=$('nRank').value;
    const date=$('nDate').value;
    const actions=parseInt($('nActions').value)||0;
    const minutes=parseInt($('nMinutes').value)||0;
    const prefix=parseInt($('nPrefix').value)||0;
    const inactive=parseInt($('nInactive').value)||0;
    const desc=$('nDesc').value.trim();
    if(!nick||!date){$('nMsg').textContent='Укажите ник и дату.';return;}
    if(actions<=0&&minutes<=0&&prefix<=0){$('nMsg').textContent='Укажите действия/минуты/префиксы.';return;}
    data.rows.unshift({
      id:Date.now()+Math.random().toString(36).slice(2,6),
      type:'#НОРМАМОДЕРА',nick,rank,date,actions,minutes,prefix,inactive,desc,photo:photoData,
      status:'На проверке',checker:'',checkerRole:'',checkerLabel:'',checkDate:''
    });
    save(data);
    $('nMsg').textContent='Отправлено на проверку.';
    $('nActions').value=0;$('nMinutes').value=0;$('nPrefix').value=0;$('nInactive').value=0;$('nDesc').value='';$('nPhoto').value='';photoData='';$('nPreview').classList.remove('show');
    renderModByNick(nick);toast('Отчёт отправлен');
  };

  $('prSend').onclick=()=>{
    const nick=$('prNick').value.trim();
    const from=$('prFrom').value;
    const to=$('prTo').value;
    const comment=$('prComment').value.trim();
    if(!nick){$('prMsg').textContent='Укажите ник.';return;}
    const key=from+'_to_'+to;
    const rule=PROMO_RULES[key];
    if(!rule){$('prMsg').textContent='Такое повышение недоступно.';return;}
    const u=data.users.find(x=>x.nick.toLowerCase()===nick.toLowerCase());
    const pts=acceptedPoints(nick);
    const days=u?.daysOnPost||0;
    data.promos.unshift({
      id:Date.now()+Math.random().toString(36).slice(2,6),
      nick,from,to,comment,date:new Date().toLocaleDateString('ru-RU'),
      pts,days,needPts:rule.needPoints,needDays:rule.needDays,
      status:'На рассмотрении',reviewer:'',reviewDate:'',reviewComment:''
    });
    save(data);
    $('prMsg').textContent='Заявка отправлена на рассмотрение.';
    $('prNick').value='';$('prComment').value='';
    renderPromoList();toast('Заявка на повышение отправлена');
  };
  function renderPromoList(){
    const el=$('promoList');
    if(!data.promos.length){el.innerHTML='<div class="empty">Заявок на повышение нет.</div>';return;}
    el.innerHTML=data.promos.map(p=>{
      const okPts=p.pts>=p.needPts, okDays=p.days>=p.needDays;
      const reason=p.status==='Одобрено'
        ? 'Повышение одобрено' + (p.reviewer?' ('+esc(p.reviewer)+')':'')
        : p.status==='Отклонено'
          ? 'Заявка отклонена' + (p.reviewer?' ('+esc(p.reviewer)+')':'')
          : okPts&&okDays
            ? 'Условия выполнены — ожидает решения'
            : 'Не хватает: ' + (!okPts?'баллов ('+p.pts+'/'+p.needPts+') ':'') + (!okDays?'дней ('+p.days+'/'+p.needDays+')':'');
      return `<div class="msg-item">
        <div class="mhead"><b>${esc(p.nick)}</b> · ${roleLabel(p.from)} → ${roleLabel(p.to)} · ${esc(p.date)}</div>
        <span class="promo-status-big ${p.status==='Одобрено'?'ok':(p.status==='Отклонено'?'no':'wait')}">${p.status}</span>
        <div style="font-size:13px;color:var(--muted);margin-top:4px">${reason}</div>
        <div style="font-size:12.5px;color:var(--muted);margin-top:4px">Баллы: ${p.pts} / ${p.needPts} · Дней: ${p.days} / ${p.needDays}</div>
        ${p.reviewComment?`<div class="reply"><div class="rhead"><b>${esc(p.reviewer||'Проверяющий')}</b></div>${esc(p.reviewComment)}</div>`:''}
      </div>`;
    }).join('');
  }

  $('staffLogin').onclick=()=>{
    const nick=$('staffNick').value.trim();
    const code=$('staffCode').value.trim();
    const st=getStaff(nick);
    if(!st||st.code!==code){$('staffMsg').textContent='Неверный ник или код.';return;}
    if(!['gm','zgm','km','owner'].includes(st.role)){$('staffMsg').textContent='Нет прав на проверку.';return;}
    staffSession={nick:st.nick,role:st.role,label:st.label};
    $('staffGate').classList.add('hidden');
    $('staffPanel').classList.remove('hidden');
    $('staffMsg').textContent='';
    renderStaff();renderStaffPromos();renderStaffTech();
    toast('Вход: '+st.label);
  };

  function renderDateFilter(){
    const sel=$('cDate');const cur=sel.value;
    const dates=[...new Set(data.rows.map(r=>r.date))].sort().reverse();
    sel.innerHTML='<option value="">Все даты</option>'+dates.map(d=>`<option value="${d}">${fmtDate(d)}</option>`).join('');
    if(dates.includes(cur))sel.value=cur;
  }
  function renderStaffStats(rows){
    const total=rows.length,ok=rows.filter(r=>r.status==='Принят').length,no=rows.filter(r=>r.status==='Отклонён').length,wait=rows.filter(r=>r.status==='На проверке').length;
    const pts=rows.filter(r=>r.status==='Принят').reduce((s,r)=>s+calcPoints(r).total,0);
    $('staffStats').innerHTML=`
      <div class="stat"><div class="v">${total}</div><div class="k">Отчётов</div></div>
      <div class="stat"><div class="v" style="color:var(--accent2)">${ok}</div><div class="k">Принято</div></div>
      <div class="stat"><div class="v" style="color:var(--danger)">${no}</div><div class="k">Отклонено</div></div>
      <div class="stat"><div class="v" style="color:var(--warn)">${wait}</div><div class="k">На проверке</div></div>
      <div class="stat"><div class="v">${pts}</div><div class="k">Баллов</div></div>`;
  }
  function renderStaff(){
    renderDateFilter();
    const q=($('cSearch').value||'').toLowerCase().trim();
    const df=$('cDate').value;
    const rows=data.rows.filter(r=>{
      if(q&&!(r.nick||'').toLowerCase().includes(q))return false;
      if(df&&r.date!==df)return false;
      return true;
    });
    renderStaffStats(rows);
    const el=$('staffTable');
    if(!rows.length){el.innerHTML='<div class="empty">Нет отчётов.</div>';return;}
    el.innerHTML=`<div class="table-wrap"><table>
      <thead><tr><th>Дата</th><th>Ник</th><th>Действ.</th><th>Минут</th><th>Префикс</th><th>Неактив</th><th>Баллы</th><th>Фото</th><th>Статус</th><th>Проверил</th><th>Действия</th></tr></thead>
      <tbody>${rows.map(r=>{
        const p=calcPoints(r);
        const sc=r.status==='Принят'?'ok':(r.status==='Отклонён'?'no':'wait');
        const photo=r.photo?`<img src="${r.photo}" class="photo-thumb" data-photo="${r.id}">`:'<span class="no-photo">—</span>';
        return `<tr data-id="${r.id}">
          <td data-label="Дата">${fmtDate(r.date)}</td>
          <td data-label="Ник"><b>${esc(r.nick)}</b></td>
          <td data-label="Действия" class="num">${r.actions}</td>
          <td data-label="Минуты" class="num">${r.minutes}</td>
          <td data-label="Префиксы" class="num">${r.prefix}</td>
          <td data-label="Неактив" class="num">${r.inactive}</td>
          <td data-label="Баллы" class="num pts">${p.total}</td>
          <td data-label="Фото">${photo}</td>
          <td data-label="Статус"><span class="st ${sc}">${r.status}</span></td>
          <td data-label="Проверил"><span class="checker">${r.checker?`<b>${esc(r.checker)}</b> ${esc(r.checkerLabel||'')} · ${esc(r.checkDate||'')}`:'—'}</span></td>
          <td data-label="Действия"><div class="actions">
            <button class="mini ok" data-act="ok">Принят</button>
            <button class="mini no" data-act="no">Отклонён</button>
            <button class="mini" data-act="del">Удалить</button>
          </div></td>
        </tr>`;
      }).join('')}</tbody></table></div>`;
  }
  $('staffTable').addEventListener('click',e=>{
    const photo=e.target.closest('img[data-photo]');
    if(photo){const row=data.rows.find(r=>r.id===photo.dataset.photo);if(row&&row.photo){const w=window.open('','_blank');w.document.write('<img src="'+row.photo+'" style="max-width:100%;background:#111">');}return;}
    const btn=e.target.closest('button[data-act]');
    if(!btn||!staffSession)return;
    const tr=btn.closest('tr'),id=tr.dataset.id;
    const row=data.rows.find(r=>r.id===id);
    if(!row)return;
    const act=btn.dataset.act;
    if(act==='ok'){row.status='Принят';row.checker=staffSession.nick;row.checkerRole=staffSession.role;row.checkerLabel=staffSession.label;row.checkDate=new Date().toLocaleString('ru-RU');save(data);renderStaff();toast('Принят');}
    else if(act==='no'){row.status='Отклонён';row.checker=staffSession.nick;row.checkerRole=staffSession.role;row.checkerLabel=staffSession.label;row.checkDate=new Date().toLocaleString('ru-RU');save(data);renderStaff();toast('Отклонён');}
    else if(act==='del'){if(!confirm('Удалить отчёт?'))return;data.rows=data.rows.filter(r=>r.id!==id);save(data);renderStaff();toast('Удалено');}
  });
  $('cSearch').addEventListener('input',renderStaff);
  $('cDate').addEventListener('change',renderStaff);

  function renderStaffPromos(){
    const el=$('staffPromos'); if(!el)return;
    if(!data.promos.length){el.innerHTML='<div class="empty">Заявок на повышение нет.</div>';return;}
    el.innerHTML=data.promos.map(p=>{
      const sc=p.status==='Одобрено'?'ok':(p.status==='Отклонено'?'no':'wait');
      const okPts=p.pts>=p.needPts, okDays=p.days>=p.needDays;
      let verdict='';
      if(p.status==='Одобрено') verdict='<span class="st ok">Одобрено</span>';
      else if(p.status==='Отклонено') verdict='<span class="st no">Отклонено</span>';
      else if(okPts&&okDays) verdict='<span class="st ok">Можно одобрить</span>';
      else verdict='<span class="st no">Не хватает: '+(okPts?'':'баллов ')+(okDays?'':'дней')+'</span>';
      return `<div class="msg-item">
        <div class="mhead"><b>${esc(p.nick)}</b> · ${roleLabel(p.from)} → ${roleLabel(p.to)} · ${esc(p.date)}</div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:6px 0">${verdict}<span class="st ${sc}">${p.status}</span></div>
        <div style="font-size:13px;color:var(--muted)">Баллы: ${p.pts} / ${p.needPts} · Дней: ${p.days} / ${p.needDays}${p.reviewer?` · Проверил: ${esc(p.reviewer)}`:''}</div>
        ${p.reviewComment?`<div class="reply"><div class="rhead"><b>${esc(p.reviewer||'Проверяющий')}</b></div>${esc(p.reviewComment)}</div>`:''}
        <div class="actions" style="margin-top:8px">
          <button class="mini ok" data-pact="ok" data-pid="${p.id}" ${p.status!=='На рассмотрении'?'disabled':''}>Одобрить</button>
          <button class="mini no" data-pact="no" data-pid="${p.id}" ${p.status!=='На рассмотрении'?'disabled':''}>Отклонить</button>
          <button class="mini" data-pact="cmt" data-pid="${p.id}">Комментарий</button>
        </div>
      </div>`;
    }).join('');
  }
  document.addEventListener('click',e=>{
    const btn=e.target.closest('button[data-pact]');
    if(!btn||!staffSession)return;
    const p=data.promos.find(x=>x.id===btn.dataset.pid);
    if(!p)return;
    const act=btn.dataset.pact;
    if(act==='ok'){
      if(p.pts < p.needPts){toast('Нельзя одобрить: не хватает баллов ('+p.pts+' / '+p.needPts+')');return;}
      if(p.days < p.needDays){toast('Нельзя одобрить: не хватает дней ('+p.days+' / '+p.needDays+')');return;}
      const u=data.users.find(x=>x.nick.toLowerCase()===p.nick.toLowerCase());
      if(u){u.role=p.to;u.daysOnPost=0;u.postDate=new Date().toISOString().slice(0,10);}
      p.status='Одобрено';p.reviewer=staffSession.nick;p.reviewDate=new Date().toLocaleString('ru-RU');
      save(data);renderStaffPromos();renderPromoList();updateUI();renderOnline();
      toast('Повышение одобрено: '+p.nick+' → '+roleLabel(p.to));
    }else if(act==='no'){
      p.status='Отклонено';p.reviewer=staffSession.nick;p.reviewDate=new Date().toLocaleString('ru-RU');
      save(data);renderStaffPromos();renderPromoList();
      toast('Заявка отклонена');
    }else if(act==='cmt'){
      const v=prompt('Комментарий к заявке:',p.reviewComment||'');
      if(v===null)return;
      p.reviewComment=v; save(data); renderStaffPromos(); renderPromoList(); toast('Комментарий сохранён');
    }
  });

  function renderStaffTech(){
    const el=$('staffTech'); if(!el)return;
    if(!data.techs.length){el.innerHTML='<div class="empty">Обращений нет.</div>';return;}
    const openCount=data.techs.filter(t=>!t.status||t.status==='На рассмотрении').length;
    el.innerHTML=`<p style="margin-bottom:10px;color:var(--muted);font-size:13px">Открытых: <b>${openCount}</b></p>
      ${data.techs.map(t=>{
        const sc=t.status==='Принято'?'ok':(t.status==='Отклонено'||t.status==='Закрыто'?'no':'wait');
        const replies=(t.replies||[]).map(r=>`<div class="reply"><div class="rhead"><b>${esc(r.author)}</b><span class="reply-role ${r.role||''}">${roleLabel(r.role)}</span> · ${esc(r.date)}</div>${esc(r.text)}</div>`).join('');
        return `<div class="msg-item">
          <div class="mhead"><b>${esc(t.nick)}</b> · ${esc(t.type)} · ${esc(t.date)}</div>
          <div>${esc(t.text)}</div>
          <div style="margin:6px 0"><span class="st ${sc}">${t.status||'На рассмотрении'}</span></div>
          ${replies?`<div class="reply-box">${replies}</div>`:''}
          <div class="reply-input-row">
            <input type="text" id="treply-${t.id}" placeholder="Написать ответ...">
            <button class="mini" data-treply="${t.id}">Ответить</button>
          </div>
          <div class="actions" style="margin-top:8px">
            <button class="mini ok" data-tact="ok" data-tid="${t.id}">Принято</button>
            <button class="mini no" data-tact="no" data-tid="${t.id}">Отклонено</button>
            <button class="mini" data-tact="close" data-tid="${t.id}">Закрыть</button>
          </div>
        </div>`;
      }).join('')}`;
  }
  document.addEventListener('click',e=>{
    const rbtn=e.target.closest('button[data-treply]');
    if(rbtn&&staffSession){
      const id=rbtn.dataset.treply;
      const t=data.techs.find(x=>x.id===id);
      const inp=document.getElementById('treply-'+id);
      if(!t||!inp)return;
      const text=inp.value.trim();
      if(!text){toast('Введите ответ');return;}
      if(!t.replies)t.replies=[];
      t.replies.push({author:staffSession.nick,role:staffSession.role,text,date:new Date().toLocaleString('ru-RU')});
      save(data); renderStaffTech(); renderTechList(); toast('Ответ отправлен');
      return;
    }
    const btn=e.target.closest('button[data-tact]');
    if(!btn||!staffSession)return;
    const t=data.techs.find(x=>x.id===btn.dataset.tid);
    if(!t)return;
    const act=btn.dataset.tact;
    if(act==='ok'){t.status='Принято';save(data);renderStaffTech();renderTechList();toast('Обращение принято');}
    else if(act==='no'){t.status='Отклонено';save(data);renderStaffTech();renderTechList();toast('Обращение отклонено');}
    else if(act==='close'){t.status='Закрыто';save(data);renderStaffTech();renderTechList();toast('Обращение закрыто');}
  });

  $('exportBtn').onclick=()=>{
    const blob=new Blob([JSON.stringify(data,null,2)],{type:'application/json'});
    const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='ryazan-system.json';a.click();URL.revokeObjectURL(a.href);
    $('ioMsg').textContent='Файл скачан.';toast('Экспорт');
  };
  $('importBtn').onclick=()=>$('importFile').click();
  $('importFile').addEventListener('change',e=>{
    const f=e.target.files[0];if(!f)return;
    const r=new FileReader();
    r.onload=()=>{try{const obj=JSON.parse(r.result);if(!obj.rows)throw 0;data=obj;save(data);renderStaff();renderStaffPromos();renderStaffTech();$('ioMsg').textContent='Импорт выполнен.';toast('Импорт');}catch(err){$('ioMsg').textContent='Ошибка формата.';}};
    r.readAsText(f);
  });
  $('resetBtn').onclick=()=>{if(!confirm('Сбросить всё?'))return;data={users:[],rows:[],current:null,msgs:[],promos:[],techs:[]};save(data);renderStaff();renderStaffPromos();renderStaffTech();updateUI();renderOnline();$('ioMsg').textContent='Сброшено.';};
  $('logoutBtn').onclick=()=>{staffSession=null;$('staffGate').classList.remove('hidden');$('staffPanel').classList.add('hidden');};

  function techFormData(){
    return {nick:$('tNick').value.trim(),type:$('tType').value,text:$('tText').value.trim()};
  }
  $('tSend').onclick=()=>{
    const d=techFormData();
    if(!d.nick||!d.text){$('tMsg').textContent='Укажите ник и описание.';return;}
    data.techs.unshift({id:Date.now()+Math.random().toString(36).slice(2,6),...d,date:new Date().toLocaleString('ru-RU'),status:'На рассмотрении',replies:[]});
    save(data);
    $('tMsg').textContent='Заявка отправлена в тех-раздел.';
    $('tNick').value='';$('tText').value='';
    renderTechList();toast('Заявка отправлена');
  };
  $('tMail').onclick=()=>{
    const d=techFormData();
    if(!d.nick||!d.text){$('tMsg').textContent='Укажите ник и описание.';return;}
    const subj=encodeURIComponent(`Тех-раздел Ryazan [52] — ${d.type} — ${d.nick}`);
    const body=encodeURIComponent(`Ник: ${d.nick}\nТип: ${d.type}\n\nОписание:\n${d.text}`);
    window.location.href=`mailto:andreicokolow0405@gmail.com?subject=${subj}&body=${body}`;
    $('tMsg').textContent='Открываю почтовый клиент...';
  };
  $('tCopy').onclick=async()=>{
    const d=techFormData();
    if(!d.nick||!d.text){$('tMsg').textContent='Укажите ник и описание.';return;}
    const text=`Ник: ${d.nick}\nТип: ${d.type}\nОписание: ${d.text}`;
    try{await navigator.clipboard.writeText(text);$('tMsg').textContent='Текст скопирован.';}catch(e){$('tMsg').textContent='Не удалось скопировать.';}
  };
  function renderTechList(){
    const el=$('techList');
    if(!data.techs.length){el.innerHTML='<div class="empty">Заявок пока нет.</div>';return;}
    el.innerHTML=data.techs.map(t=>{
      const replies=(t.replies||[]).map(r=>`<div class="reply"><div class="rhead"><b>${esc(r.author)}</b><span class="reply-role ${r.role||''}">${roleLabel(r.role)}</span> · ${esc(r.date)}</div>${esc(r.text)}</div>`).join('');
      return `<div class="msg-item">
        <div class="mhead"><b>${esc(t.nick)}</b> · ${esc(t.type)} · ${esc(t.date)}</div>
        <div>${esc(t.text)}</div>
        ${replies?`<div class="reply-box">${replies}</div>`:''}
        <span class="st ${t.status==='Принято'?'ok':(t.status==='Отклонено'||t.status==='Закрыто'?'no':'wait')}" style="margin-top:6px">${t.status||'На рассмотрении'}</span>
      </div>`;
    }).join('');
  }

  $('globalSearch').addEventListener('input',e=>{
    const q=e.target.value.toLowerCase().trim();
    if(!q)return;
    const found=data.users.filter(u=>u.nick.toLowerCase().includes(q));
    if(found.length){renderProfile(found[0].nick);document.querySelector('.tab[data-view="profile"]').click();}
  });

  (function(){
    const c=$('snowCanvas'),ctx=c.getContext('2d');
    let W,H,flakes=[];
    function resize(){W=c.width=innerWidth;H=c.height=innerHeight;}
    addEventListener('resize',resize);resize();
    function make(){return{x:Math.random()*W,y:Math.random()*H,r:1+Math.random()*2.5,vy:.3+Math.random()*.8,vx:(Math.random()-.5)*.4,a:.25+Math.random()*.45};}
    for(let i=0;i<80;i++)flakes.push(make());
    (function loop(){
      ctx.clearRect(0,0,W,H);
      flakes.forEach(f=>{f.y+=f.vy;f.x+=f.vx;if(f.y>H+5){f.y=-5;f.x=Math.random()*W;}if(f.x<-5)f.x=W+5;if(f.x>W+5)f.x=-5;
        ctx.save();ctx.globalAlpha=f.a;ctx.fillStyle='#e6f1ff';ctx.beginPath();ctx.arc(f.x,f.y,f.r,0,6.28);ctx.fill();ctx.restore();});
      requestAnimationFrame(loop);
    })();
  })();
  (function(){
    const btn=$('musicBtn');
    let ac=null,playing=false,stopped=false,timer=null;
    const N={E4:329.63,D4:293.66,C4:261.63,G4:392.00,F4:349.23,G3:196.00,C5:523.25,D5:587.33};
    const mel=[[N.E4,.5],[N.E4,.5],[N.E4,1],[N.E4,.5],[N.E4,.5],[N.E4,1],[N.E4,.5],[N.G4,.5],[N.C4,.75],[N.D4,.25],[N.E4,2],[N.F4,.5],[N.F4,.5],[N.F4,.75],[N.F4,.25],[N.F4,.5],[N.E4,.5],[N.E4,.5],[N.E4,.5],[N.E4,.5],[N.D4,.5],[N.D4,.5],[N.E4,.5],[N.D4,1],[N.G4,1]];
    function playSynth(){
      if(!ac)ac=new (window.AudioContext||window.webkitAudioContext)();
      if(ac.state==='suspended')ac.resume();
      const g=ac.createGain();g.gain.value=.11;g.connect(ac.destination);
      let t=ac.currentTime+.04;
      mel.forEach(([f,d])=>{
        const o=ac.createOscillator();o.type='triangle';o.frequency.value=f;
        const o2=ac.createOscillator();o2.type='sine';o2.frequency.value=f*.5;
        const og=ac.createGain();og.gain.setValueAtTime(0,t);og.gain.linearRampToValueAtTime(.13,t+.015);
        og.gain.exponentialRampToValueAtTime(.001,t+d*.85);
        o.connect(og);o2.connect(og);og.connect(g);
        o.start(t);o.stop(t+d);o2.start(t);o2.stop(t+d);
        t+=d;
      });
      return t;
    }
    function start(){playing=true;stopped=false;btn.classList.add('playing');btn.textContent='⏸';
      const loop=()=>{if(stopped)return;const end=playSynth();timer=setTimeout(loop,(end-ac.currentTime)*1000-60);};loop();}
    function stop(){stopped=true;playing=false;clearTimeout(timer);btn.classList.remove('playing');btn.textContent='🎵';}
    btn.onclick=()=>{if(playing)stop();else start();};
  })();

  updateUI();renderOnline();renderProfile();renderPromoList();renderTechList();
})();
</script>
</body>
</html>
