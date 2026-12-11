
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>XII TEAM | HACK CODES STORE</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#07020e;--card:#10091b;--purple:#a000ff;--pink:#e000ff;--gold:#ffd34d;--green:#00ed78;--blue:#168cff}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:#fff;font-family:Cairo,sans-serif;overflow-x:hidden}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
.hidden{display:none!important}
#effects{position:fixed;inset:0;z-index:-1;pointer-events:none;overflow:hidden;background:radial-gradient(ellipse at 50% 0%,#390054 0%,transparent 48%),#07020e}
.glow{position:absolute;width:450px;height:450px;border-radius:50%;filter:blur(100px);opacity:.22;animation:float 12s ease-in-out infinite alternate}
.glow.one{background:#9900ff;top:0;left:-180px}
.glow.two{background:#4500ff;top:700px;right:-200px;animation-delay:-5s}
.glow.three{background:#d000ff;top:1500px;left:25%;animation-delay:-8s}
@keyframes float{from{transform:translate(0,0) scale(.8)}to{transform:translate(100px,130px) scale(1.3)}}
.lightning{position:absolute;top:-100px;width:2px;height:380px;background:linear-gradient(transparent,#9b00ff,#ed00ff,transparent);opacity:0;transform:rotate(35deg);filter:blur(2px);animation:flash 7s infinite}
.lightning.l1{left:12%;animation-delay:1s}.lightning.l2{right:15%;animation-delay:4s}.lightning.l3{left:65%;animation-delay:6s}
@keyframes flash{0%,90%,100%{opacity:0}91%{opacity:.9}93%{opacity:.15}95%{opacity:.7}97%{opacity:0}}
.particle{position:absolute;width:3px;height:3px;border-radius:50%;background:#df70ff;box-shadow:0 0 12px 3px #a000ff;animation:rise linear infinite}
@keyframes rise{from{transform:translateY(110vh);opacity:0}15%{opacity:1}85%{opacity:.8}to{transform:translateY(-20px);opacity:0}}
.app{max-width:1450px;margin:auto;padding:10px 18px}
.hero{height:145px;position:relative;display:flex;justify-content:center;align-items:center;border-bottom:1px solid #6812a2;background:linear-gradient(90deg,transparent,#26003c66,transparent)}
.logo{text-align:center;z-index:2;line-height:1}
.crown{font-size:48px;color:var(--gold);filter:drop-shadow(0 0 12px #ffc400)}
.logo h1{font-size:clamp(32px,5vw,56px);font-weight:900;font-style:italic;margin:0;text-shadow:0 0 12px #c000ff,0 0 25px #7b00ff}
.logo small{display:block;color:var(--gold);font-size:clamp(12px,2vw,19px);letter-spacing:4px;font-weight:900;margin-top:8px}
.menu-button{position:absolute;right:8px;top:17px;width:65px;height:65px;border-radius:22px;background:linear-gradient(140deg,#b000ff,#37005e);border:1px solid #d84aff;color:white;font-size:32px;box-shadow:0 0 22px #a000ff88}
.hero-user{position:absolute;left:5px;top:15px;display:flex;align-items:center;gap:10px;border:1px solid #9d22e9;background:#10091ddd;border-radius:22px;padding:9px 14px}
.avatar{width:48px;height:48px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(135deg,#9b00ff,#260044);border:2px solid #d34aff;font-size:24px}
.online{color:var(--green);font-size:12px}
.dropdown{position:absolute;top:88px;right:8px;z-index:30;width:230px;padding:8px;background:#10091b;border:1px solid var(--purple);border-radius:17px;box-shadow:0 0 30px #9500ff88}
.dropdown button{display:block;width:100%;padding:11px;text-align:right;color:white;background:transparent;border:0;border-radius:10px}
.dropdown button:hover{background:#510080}
.nav{display:grid;grid-template-columns:repeat(8,1fr);gap:5px;padding:8px;margin:8px 0 15px;border:1px solid #7420a8;border-radius:17px;background:#0d0719ed;box-shadow:0 0 18px #7900bb44}
.nav button{border:1px solid #321449;border-radius:12px;background:linear-gradient(#160c24,#080510);color:#fff;padding:8px 3px;font-size:12px}
.nav button span{display:block;color:#df00ff;font-size:25px}
.nav button.active{background:linear-gradient(145deg,#8b00eb,#34005e);border-color:#d54aff;box-shadow:0 0 18px #a000ff99}
.announcement{display:none;align-items:center;gap:14px;padding:12px 17px;margin:12px 0 17px;border:2px solid var(--gold);border-radius:17px;background:linear-gradient(90deg,#251020,#13091c);box-shadow:0 0 18px #ffba2455, inset 0 0 20px #ffb00012;position:relative;overflow:hidden}
.announcement.show{display:flex;animation:announceIn .5s ease}
@keyframes announceIn{from{opacity:0;transform:translateY(-12px)}to{opacity:1;transform:none}}
.announcement:before{content:"";position:absolute;inset:0;background:linear-gradient(100deg,transparent,#fff2,transparent);transform:translateX(-100%);animation:shine 5s infinite}
@keyframes shine{to{transform:translateX(100%)}}
.announce-icon{font-size:42px;color:var(--gold)}
.announce-content{flex:1;z-index:1}
.announce-content strong{color:#ffe34d;font-size:17px}
.announce-content p{margin:2px 0;font-size:13px}
.announce-time{font-size:12px;color:var(--gold);text-align:center;z-index:1}
.announce-time b{font-size:18px;direction:ltr;display:block}
.close-ann{background:none;border:0;color:var(--gold);font-size:23px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:17px}
.stat{border:1px solid var(--c);border-radius:17px;min-height:150px;text-align:center;padding:12px;background:radial-gradient(ellipse at top,var(--shade),#080510 78%);box-shadow:0 0 14px color-mix(in srgb,var(--c),transparent 45%),inset 0 0 20px color-mix(in srgb,var(--c),transparent 88%);transition:.3s;position:relative;overflow:hidden}
.stat:hover{transform:translateY(-4px);box-shadow:0 0 25px var(--c)}
.stat .ico{font-size:38px;color:var(--c);filter:drop-shadow(0 0 9px var(--c))}
.stat strong{display:block;font-size:26px;direction:ltr}
.stat small{font-size:13px}
.stat em{display:block;color:#00f66e;font-style:normal;font-weight:900}
.panel{background:linear-gradient(145deg,#130b20ed,#090511ed);border:1px solid #8424c2;border-radius:18px;padding:15px;margin-bottom:16px;box-shadow:0 0 15px #8900c533,inset 0 0 20px #8e00ff08;position:relative;overflow:hidden}
.panel:after{content:"";position:absolute;top:-100%;left:-40%;width:30%;height:300%;transform:rotate(30deg);background:linear-gradient(transparent,#ffffff09,transparent);animation:panelshine 9s infinite;pointer-events:none}
@keyframes panelshine{to{left:130%}}
.panel-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;gap:10px}
.panel-head h3{font-size:18px;margin:0}
.panel-head span{font-size:25px;color:var(--pink);filter:drop-shadow(0 0 8px var(--pink))}
.chart-tools{display:flex;gap:5px;flex-wrap:wrap}
.chart-tools button{background:#150b22;border:1px solid #6a248f;color:#fff;border-radius:22px;padding:4px 13px;font-size:12px}
.chart-tools button.active{background:linear-gradient(90deg,#b000ff,#6b00d5);box-shadow:0 0 12px #a000ff}
.chart{height:220px;width:100%}
.chart svg{width:100%;height:100%}
.grid{display:grid;grid-template-columns:1.55fr 1fr;gap:15px}
.lower{display:grid;grid-template-columns:1fr 1fr;gap:15px}
table{border-collapse:collapse;width:100%;font-size:12px;white-space:nowrap}
th,td{text-align:center;padding:9px 6px;border-bottom:1px solid #30203e}
th{background:#1b0c2a}
.status{background:#00b85c;border-radius:8px;padding:3px 9px}
.notice{display:flex;gap:10px;align-items:center;padding:9px 2px;border-bottom:1px solid #30203e;font-size:12px}
.notice:last-child{border:0}
.notice-icon{width:37px;height:37px;flex-shrink:0;border-radius:50%;display:grid;place-items:center;background:#4a0877;font-size:19px;box-shadow:0 0 12px #a000ff77}
.profit{font-size:30px;direction:ltr}
.quick{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.btn{border:1px solid #ae29ff;color:white;border-radius:11px;background:linear-gradient(100deg,#8900e8,#3c006d);padding:9px 13px}
.btn:hover{filter:brightness(1.25);box-shadow:0 0 15px #a000ff88}
.btn.green{background:linear-gradient(90deg,#00a95b,#005c34);border-color:#00ee7b}
.btn.gold{background:linear-gradient(90deg,#b98200,#5e3b00);border-color:var(--gold)}
.btn.red{background:#9a164b;border-color:#ff4385}
.field{display:flex;flex-direction:column;gap:5px;margin:10px 0}
.field label{font-size:13px;color:#d9c4ee}
.field input,.field textarea,.field select{background:#080510;color:white;border:1px solid #71329a;border-radius:10px;padding:11px;width:100%;outline:none}
.field textarea{min-height:100px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.page{display:none}
.page.active{display:block;animation:fade .3s}
@keyframes fade{from{opacity:0;transform:translateY(7px)}to{opacity:1;transform:none}}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.product{background:#10091b;border:1px solid #7d26b3;border-radius:16px;text-align:center;padding:14px;transition:.3s}
.product:hover{transform:translateY(-4px);box-shadow:0 0 18px #9c00ff66}
.product .pic{font-size:43px}
.product h3{margin:5px}
.product p{font-size:12px;color:#b8a7c7}
.price{font-size:22px;color:var(--gold);font-weight:900}
.auth{position:fixed;inset:0;z-index:50;background:#07020ef5;display:grid;place-items:center;padding:15px}
.auth-box{width:min(420px,100%);padding:25px;border:1px solid #a000ff;border-radius:20px;background:#10091b;box-shadow:0 0 35px #9500ff66}
.auth-box h1{text-align:center;margin:0}
.auth-box .crown{text-align:center;font-size:42px;color:var(--gold)}
.auth-box .btn{width:100%}
.toast{position:fixed;bottom:20px;left:20px;z-index:100;background:#190a29;border:1px solid #b52cff;padding:12px 18px;border-radius:12px;box-shadow:0 0 20px #8a00ff66}
.footer{text-align:center;padding:20px;border-top:1px solid #6812a2;color:#c7a5e3;font-size:12px;margin-top:15px}
@media(max-width:750px){
.app{padding:7px}.hero{height:125px}.menu-button{width:51px;height:51px;font-size:26px;border-radius:17px}
.hero-user{top:10px;left:4px;padding:6px 8px;font-size:11px}.avatar{width:36px;height:36px}
.logo .crown{font-size:34px}.nav{grid-template-columns:repeat(4,1fr);gap:5px}
.nav button{font-size:11px;padding:5px}.nav button span{font-size:21px}
.stats{grid-template-columns:repeat(2,1fr);gap:8px}.stat{min-height:125px;padding:9px}
.stat strong{font-size:22px}.stat .ico{font-size:30px}
.grid,.lower{grid-template-columns:1fr}.cards{grid-template-columns:repeat(2,1fr)}
.quick{grid-template-columns:1fr}.panel{padding:11px}
table{font-size:11px}th,td{padding:8px 4px}
.announcement{gap:7px;padding:9px}.announce-icon{font-size:29px}
.announce-content strong{font-size:13px}.announce-content p{font-size:11px}
.announce-time{font-size:10px}.announce-time b{font-size:14px}
.chart{height:180px}.row{grid-template-columns:1fr}
}
</style>
</head>
<body>
<div id="effects">
 <div class="glow one"></div><div class="glow two"></div><div class="glow three"></div>
 <div class="lightning l1"></div><div class="lightning l2"></div><div class="lightning l3"></div>
</div>

<div class="auth" id="auth">
 <div class="auth-box">
  <div class="crown">♛</div><h1>XII TEAM</h1>
  <p style="text-align:center;color:var(--gold);letter-spacing:3px">HACK CODES STORE</p>
  <div id="loginForm">
   <div class="field"><label>اسم المستخدم أو البريد</label><input id="loginName" placeholder="اسم المستخدم"></div>
   <div class="field"><label>كلمة المرور</label><input id="loginPass" type="password"></div>
   <button class="btn" onclick="login()">تسجيل الدخول</button>
   <p style="text-align:center;font-size:12px">ليس لديك حساب؟ <a href="#" onclick="showReg()" style="color:#d98cff">إنشاء حساب</a></p>
  </div>
  <div id="regForm" class="hidden">
   <div class="field"><label>الاسم</label><input id="regName"></div>
   <div class="field"><label>اسم المستخدم</label><input id="regUser"></div>
   <div class="field"><label>رقم الهاتف</label><input id="regPhone"></div>
   <div class="field"><label>البريد الإلكتروني</label><input id="regEmail"></div>
   <div class="field"><label>كلمة المرور</label><input id="regPass" type="password"></div>
   <button class="btn green" onclick="register()">إنشاء حساب</button>
   <p style="text-align:center"><a href="#" onclick="showLogin()" style="color:#d98cff">العودة للدخول</a></p>
  </div>
 </div>
</div>

<div class="app hidden" id="app">
 <header class="hero">
  <button class="menu-button" onclick="toggleMenu()">☰</button>
  <div class="logo"><div class="crown">♛</div><h1>XII TEAM</h1><small>HACK CODES STORE</small></div>
  <div class="hero-user"><div class="avatar">👑</div><div><b id="headerName">Mostafa Admin 👑</b><div class="online">🟢 Online</div></div></div>
  <div class="dropdown hidden" id="dropdown">
   <button onclick="openAccount()">👤 حسابي</button>
   <button onclick="go('dashboard')">⌂ لوحة التحكم</button>
   <button onclick="go('orders')">🛒 الطلبات</button>
   <button onclick="go('products')">📦 المنتجات</button>
   <button onclick="go('users')">👥 المستخدمون</button>
   <button onclick="go('wallet')">💳 المحفظة</button>
   <button onclick="go('messages')">✉ الرسائل</button>
   <button onclick="go('support')">🎧 الدعم الفني</button>
   <button onclick="go('settings')">⚙ الإعدادات</button>
   <button onclick="logout()">⇥ تسجيل الخروج</button>
  </div>
 </header>

 <nav class="nav" id="nav">
  <button class="active" onclick="go('dashboard',this)"><span>⌂</span>لوحة التحكم</button>
  <button onclick="go('orders',this)"><span>🛒</span>الطلبات</button>
  <button onclick="go('products',this)"><span>📦</span>المنتجات</button>
  <button onclick="go('users',this)"><span>👥</span>المستخدمين</button>
  <button onclick="go('wallet',this)"><span>💳</span>المحفظة</button>
  <button onclick="go('messages',this)"><span>✉</span>الرسائل</button>
  <button onclick="go('support',this)"><span>🎧</span>الدعم الفني</button>
  <button onclick="go('settings',this)"><span>⚙</span>الإعدادات</button>
 </nav>

 <div class="announcement" id="announcement">
  <div class="announce-icon">📢</div>
  <div class="announce-content"><strong id="announceTitle"></strong><p id="announceText"></p></div>
  <div class="announce-time">تنتهي بعد<b id="announceTimer">00:00</b></div>
  <button class="close-ann" onclick="hideAnnouncement()">×</button>
 </div>

 <main>
 <section class="page active" id="dashboard">
  <div class="stats">
   <div class="stat" style="--c:#c000ff;--shade:#30004c"><div class="ico">👥</div><strong id="sUsers">12,850</strong><small>إجمالي المستخدمين</small><em>↑ +12%</em></div>
   <div class="stat" style="--c:#00ed78;--shade:#00351e"><div class="ico">🛒</div><strong id="sOrders">8,732</strong><small>إجمالي الطلبات</small><em>↑ +18%</em></div>
   <div class="stat" style="--c:#ffbd35;--shade:#392000"><div class="ico">💰</div><strong id="sRevenue">$125,430</strong><small>إجمالي الأرباح</small><em>↑ +22%</em></div>
   <div class="stat" style="--c:#168cff;--shade:#001d42"><div class="ico">📦</div><strong id="sProducts">248</strong><small>إجمالي المنتجات</small><em>↑ +5%</em></div>
  </div>

  <div class="panel">
   <div class="panel-head"><div class="chart-tools"><button>سنة</button><button>90 يوم</button><button class="active">30 يوم</button><button>7 أيام</button></div><h3>المبيعات خلال 30 يوم <span>▥</span></h3></div>
   <div class="chart">
    <svg viewBox="0 0 900 220" preserveAspectRatio="none">
     <defs><linearGradient id="area" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#bb00ff" stop-opacity=".7"/><stop offset="1" stop-color="#bb00ff" stop-opacity="0"/></linearGradient></defs>
     <g stroke="#332044" stroke-width="1"><path d="M55 20H890 M55 65H890 M55 110H890 M55 155H890 M55 200H890"/><path d="M55 20V200 M220 20V200 M385 20V200 M550 20V200 M715 20V200 M890 20V200"/></g>
     <path d="M55 150 L105 125 L155 155 L205 115 L255 130 L305 95 L355 120 L405 82 L455 103 L505 70 L555 42 L605 30 L655 67 L705 91 L755 65 L805 105 L850 72 L890 30 L890 200 L55 200Z" fill="url(#area)"/>
     <polyline points="55,150 105,125 155,155 205,115 255,130 305,95 355,120 405,82 455,103 505,70 555,42 605,30 655,67 705,91 755,65 805,105 850,72 890,30" fill="none" stroke="#d000ff" stroke-width="4"/>
     <g fill="white" stroke="#d000ff" stroke-width="3"><circle cx="55" cy="150" r="5"/><circle cx="105" cy="125" r="5"/><circle cx="155" cy="155" r="5"/><circle cx="205" cy="115" r="5"/><circle cx="305" cy="95" r="5"/><circle cx="405" cy="82" r="5"/><circle cx="505" cy="70" r="5"/><circle cx="605" cy="30" r="5"/><circle cx="705" cy="91" r="5"/><circle cx="805" cy="105" r="5"/><circle cx="890" cy="30" r="5"/></g>
    </svg>
   </div>
   <div style="display:flex;justify-content:space-between;font-size:11px;color:#b9a4cb"><span>Nov 12</span><span>Nov 15</span><span>Nov 18</span><span>Nov 21</span><span>Nov 24</span><span>Nov 27</span><span>Nov 30</span></div>
  </div>

  <div class="grid">
   <div class="panel"><div class="panel-head"><h3>أحدث الطلبات</h3><span>🛒</span></div><div style="overflow:auto"><table><thead><tr><th>#</th><th>المستخدم</th><th>المبلغ</th><th>الحالة</th><th>التاريخ</th></tr></thead><tbody id="recentOrders"></tbody></table></div></div>
   <div class="panel"><div class="panel-head"><h3>آخر الإشعارات</h3><span>⚡</span></div><div id="recentNotices"></div></div>
  </div>
  <div class="lower">
   <div class="panel"><div class="panel-head"><h3>إحصائيات الأرباح</h3><span>▥</span></div><div class="profit" id="profit">$125,430</div><p>إجمالي الأرباح</p><b style="color:var(--green)">↑ +22%</b></div>
   <div class="panel"><div class="panel-head"><h3>حالة النظام</h3><span>⌁</span></div><div style="text-align:center;font-size:55px;color:var(--green);text-shadow:0 0 18px #00ff80">✓</div><p style="text-align:center;color:var(--green)">جميع الأنظمة تعمل بشكل طبيعي</p><p style="text-align:center;font-size:11px">آخر تحديث: الآن</p></div>
  </div>
  <div class="panel"><div class="panel-head"><h3>إجراءات سريعة</h3><span>🚀</span></div><div class="quick"><button class="btn" onclick="go('orders')">☷ إدارة الطلبات</button><button class="btn" onclick="openProduct()">🛒 إضافة منتج</button><button class="btn" onclick="go('messages')">✉ إرسال رسالة للجميع</button></div></div>
 </section>

 <section class="page" id="products">
  <div class="panel"><div class="panel-head"><h3>إدارة المنتجات</h3><button class="btn" onclick="openProduct()">＋ إضافة منتج</button></div><div style="overflow:auto"><table><thead><tr><th>المنتج</th><th>السعر</th><th>المخزون</th><th>الإجراء</th></tr></thead><tbody id="productsTable"></tbody></table></div></div>
  <div class="panel"><h3>إضافة أكواد للمخزون</h3><div class="field"><label>المنتج</label><select id="codeProduct"></select></div><div class="field"><label>الأكواد - كل كود في سطر</label><textarea id="codeList"></textarea></div><button class="btn green" onclick="addCodes()">إضافة الأكواد</button></div>
 </section>

 <section class="page" id="orders"><div class="panel"><h3>جميع الطلبات</h3><div style="overflow:auto"><table><thead><tr><th>رقم الطلب</th><th>المستخدم</th><th>المنتج</th><th>المبلغ</th><th>الحالة</th><th>التاريخ</th></tr></thead><tbody id="ordersTable"></tbody></table></div></div></section>

 <section class="page" id="users"><div class="panel"><h3>إدارة المستخدمين</h3><div style="overflow:auto"><table><thead><tr><th>الاسم</th><th>ID</th><th>المستخدم</th><th>الرصيد</th><th>الحالة</th><th>الإجراء</th></tr></thead><tbody id="usersTable"></tbody></table></div></div></section>

 <section class="page" id="wallet">
  <div class="panel"><h3>إدارة أرصدة المستخدمين</h3><div class="row"><div class="field"><label>ID المستخدم</label><input id="balanceId"></div><div class="field"><label>المبلغ</label><input id="balanceAmount" type="number"></div></div><div class="field"><label>العملية</label><select id="balanceType"><option value="add">إضافة رصيد</option><option value="remove">خصم رصيد</option></select></div><button class="btn green" onclick="changeBalance()">تنفيذ</button></div>
  <div class="panel"><h3>طرق الدفع المعروضة</h3><p style="font-size:12px;color:#b7a5c9">هذه الطرق للعرض فقط ولا تستقبل مدفوعات حقيقية.</p><div class="field"><label>اسم الطريقة</label><input id="payName"></div><div class="field"><label>البيانات</label><input id="payInfo"></div><button class="btn" onclick="addPayment()">إضافة طريقة</button><div id="paymentList"></div></div>
 </section>

 <section class="page" id="messages">
  <div class="panel"><div class="panel-head"><h3>رسالة من الأدمن لجميع المستخدمين</h3><span>📢</span></div>
   <div class="field"><label>عنوان الرسالة</label><input id="broadcastTitle" placeholder="رسالة الأدمن لجميع المستخدمين"></div>
   <div class="field"><label>نص الرسالة</label><textarea id="broadcastText" placeholder="اكتب رسالتك هنا..."></textarea></div>
   <div class="row"><div class="field"><label>مدة ظهور الرسالة</label><select id="broadcastDuration"><option value="1">دقيقة واحدة</option><option value="5">5 دقائق</option><option value="10">10 دقائق</option><option value="30">30 دقيقة</option><option value="60">ساعة</option><option value="360">6 ساعات</option><option value="1440">24 ساعة</option><option value="10080">7 أيام</option></select></div><div class="field"><label>نوع الرسالة</label><select id="broadcastType"><option>إعلان</option><option>تنبيه</option><option>خبر</option></select></div></div>
   <button class="btn gold" onclick="sendBroadcast()">📢 نشر الرسالة أعلى الموقع</button>
  </div>
  <div class="panel"><h3>سجل الرسائل</h3><div id="messageHistory"></div></div>
 </section>

 <section class="page" id="support"><div class="panel"><h3>الدعم الفني</h3><p>يمكنك متابعة طلبات الدعم من هنا.</p><div class="field"><label>رسالتك</label><textarea id="supportText" placeholder="اكتب رسالتك..."></textarea></div><button class="btn" onclick="sendSupport()">إرسال للدعم</button><div id="supportList"></div></div></section>

 <section class="page" id="settings"><div class="panel"><h3>إعدادات النظام</h3><button class="btn" onclick="toggleSound()">🔊 تشغيل / إيقاف الأصوات</button><p style="font-size:12px;color:#b7a5c9">إعدادات الواجهة والمؤثرات.</p></div></section>

 <section class="page" id="account">
  <div class="panel"><div class="panel-head"><h3>حسابي</h3><span>👤</span></div><div class="profit" id="myBalance">$0</div><p>رصيد الحساب</p><p>معرفك الشخصي: <b id="myId" style="color:var(--gold)"></b></p><p>اسم المستخدم: <b id="myUsername"></b></p></div>
  <div class="panel"><h3>رسائلي وإشعاراتي</h3><div id="myMessages"></div></div>
  <div class="panel"><h3>المنتجات المتاحة</h3><div class="cards" id="storeProducts"></div></div>
  <div class="panel"><h3>طلباتي</h3><div style="overflow:auto"><table><thead><tr><th>المنتج</th><th>السعر</th><th>التاريخ</th><th>الحالة</th></tr></thead><tbody id="myOrders"></tbody></table></div></div>
 </section>
 </main>
 <footer class="footer">♛ &nbsp; Powered by <b style="color:#df00ff">XII TEAM</b> &nbsp; • &nbsp; v1.0</footer>
</div>

<div class="auth hidden" id="productModal" style="z-index:60">
 <div class="auth-box"><h3 id="modalTitle">إضافة منتج</h3><input type="hidden" id="editId">
  <div class="field"><label>اسم المنتج</label><input id="pName"></div>
  <div class="field"><label>الوصف</label><input id="pDesc"></div>
  <div class="field"><label>السعر</label><input id="pPrice" type="number"></div>
  <div class="field"><label>الأيقونة</label><input id="pIcon" value="🎮"></div>
  <button class="btn green" onclick="saveProduct()">حفظ المنتج</button><button class="btn" style="margin-top:8px" onclick="closeProduct()">إلغاء</button>
 </div>
</div>
<div class="toast hidden" id="toast"></div>

<script>
const KEY='XII_TEAM_STORE_V3';
const ADMIN_EMAIL='admin@xiiteam.store',ADMIN_PASS='demo123';
let db=JSON.parse(localStorage.getItem(KEY)||'null'),current=null,sound=true,timer=null;
if(!db){
 db={users:[{id:'2736589104',name:'Mostafa Admin',username:'admin',email:ADMIN_EMAIL,password:ADMIN_PASS,phone:'',balance:0,role:'admin',blocked:false}],products:[{id:1,name:'منتج تجريبي',desc:'منتج رقمي',price:10,icon:'🎮',codes:[]},{id:2,name:'كود رقمي',desc:'كود مميز',price:25,icon:'🔑',codes:[]}],orders:[],messages:[],notices:[],payments:[],support:[],announcement:null};
 save();
}
function save(){localStorage.setItem(KEY,JSON.stringify(db))}
function $(id){return document.getElementById(id)}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function makeId(){
 let used=new Set(db.users.map(u=>u.id));
 for(let n=0;n<10000;n++){let id=String(Math.floor(1000000000+Math.random()*9000000000));if(!used.has(id))return id}
 throw Error('تعذر إنشاء ID جديد')
}
function beep(f=650){if(!sound)return;try{let c=new(window.AudioContext||window.webkitAudioContext)(),o=c.createOscillator(),g=c.createGain();o.connect(g);g.connect(c.destination);o.frequency.value=f;g.gain.value=.03;o.start();g.gain.exponentialRampToValueAtTime(.001,c.currentTime+.2);o.stop(c.currentTime+.2)}catch(e){}}
function toast(t){$('toast').textContent=t;$('toast').classList.remove('hidden');beep();setTimeout(()=>$('toast').classList.add('hidden'),2600)}
function showReg(){$('loginForm').classList.add('hidden');$('regForm').classList.remove('hidden')}
function showLogin(){$('regForm').classList.add('hidden');$('loginForm').classList.remove('hidden')}
function register(){
 let name=$('regName').value.trim(),username=$('regUser').value.trim(),phone=$('regPhone').value.trim(),email=$('regEmail').value.trim().toLowerCase(),password=$('regPass').value;
 if(!name||!username||!phone||!email||!password)return toast('أكمل جميع البيانات');
 if(password.length<6)return toast('كلمة المرور قصيرة');
 if(db.users.some(u=>u.email===email||u.username.toLowerCase()===username.toLowerCase()))return toast('الحساب موجود بالفعل');
 current={id:makeId(),name,username,phone,email,password,balance:0,role:'user',blocked:false};db.users.push(current);save();enter();
}
function login(){
 let n=$('loginName').value.trim().toLowerCase(),p=$('loginPass').value;
 let u=db.users.find(x=>(x.email.toLowerCase()===n||x.username.toLowerCase()===n)&&x.password===p);
 if(!u)return toast('بيانات الدخول غير صحيحة');
 if(u.blocked)return toast('الحساب موقوف');
 current=u;enter();
}
function enter(){
 $('auth').classList.add('hidden');$('app').classList.remove('hidden');$('headerName').textContent=current.name+(current.role==='admin'?' 👑':'');
 $('nav').classList.toggle('hidden',current.role!=='admin');
 if(current.role==='admin')go('dashboard');else openAccount();
 render();renderAnnouncement();
}
function logout(){current=null;$('app').classList.add('hidden');$('auth').classList.remove('hidden');showLogin()}
function toggleMenu(){$('dropdown').classList.toggle('hidden')}
function openAccount(){$('dropdown').classList.add('hidden');go('account')}
function go(id,btn){
 if(!current)return;
 if(current.role!=='admin'&&id!=='account')return toast('هذه الصفحة للإدارة');
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 $(id).classList.add('active');document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
 if(btn)btn.classList.add('active');$('dropdown').classList.add('hidden');render();
}
function render(){
 if(!current)return;
 if(current.role==='admin'){
  let revenue=db.orders.reduce((s,o)=>s+Number(o.price),0);
  $('sUsers').textContent=db.users.filter(u=>u.role==='user').length.toLocaleString('en-US');
  $('sOrders').textContent=db.orders.length.toLocaleString('en-US');
  $('sRevenue').textContent='$'+revenue.toLocaleString('en-US');
  $('sProducts').textContent=db.products.length;$('profit').textContent='$'+revenue.toLocaleString('en-US');
  $('recentOrders').innerHTML=db.orders.slice(-5).reverse().map(o=>`<tr><td>${esc(o.id)}</td><td>${esc(o.username)}</td><td>$${o.price}</td><td><span class="status">${esc(o.status)}</span></td><td>${esc(o.date)}</td></tr>`).join('')||'<tr><td colspan="5">لا توجد طلبات بعد</td></tr>';
  $('recentNotices').innerHTML=db.notices.slice(-5).reverse().map(n=>`<div class="notice"><div class="notice-icon">⚡</div><div>${esc(n.text)}<small>${esc(n.date)}</small></div></div>`).join('')||'<p>لا توجد إشعارات</p>';
  $('productsTable').innerHTML=db.products.map(p=>`<tr><td>${p.icon} ${esc(p.name)}</td><td>$${p.price}</td><td>${p.codes.length}</td><td><button class="btn" onclick="editProduct(${p.id})">تعديل</button> <button class="btn red" onclick="deleteProduct(${p.id})">حذف</button></td></tr>`).join('');
  $('codeProduct').innerHTML=db.products.map(p=>`<option value="${p.id}">${esc(p.name)}</option>`).join('');
  $('ordersTable').innerHTML=db.orders.slice().reverse().map(o=>`<tr><td>${esc(o.id)}</td><td>${esc(o.username)}</td><td>${esc(o.product)}</td><td>$${o.price}</td><td>${esc(o.status)}</td><td>${esc(o.date)}</td></tr>`).join('')||'<tr><td colspan="6">لا توجد طلبات</td></tr>';
  $('usersTable').innerHTML=db.users.filter(u=>u.role==='user').map(u=>`<tr><td>${esc(u.name)}</td><td>${u.id}</td><td>${esc(u.username)}</td><td>$${u.balance}</td><td>${u.blocked?'موقوف':'نشط'}</td><td><button class="btn" onclick="toggleBlock('${u.id}')">${u.blocked?'تفعيل':'إيقاف'}</button></td></tr>`).join('')||'<tr><td colspan="6">لا يوجد مستخدمون</td></tr>';
  $('paymentList').innerHTML=db.payments.map((p,i)=>`<div class="notice">💳 ${esc(p.name)} - ${esc(p.info)} <button class="btn red" onclick="removePayment(${i})">حذف</button></div>`).join('');
  $('messageHistory').innerHTML=db.messages.slice().reverse().map(m=>`<div class="notice"><div class="notice-icon">✉</div><div><b>${esc(m.title)}</b><small>${esc(m.text)}</small><small>المدة: ${m.duration} دقيقة - ${esc(m.date)}</small></div></div>`).join('')||'<p>لا توجد رسائل</p>';
  $('supportList').innerHTML=db.support.map(s=>`<div class="notice">${esc(s.text)} <small>${esc(s.date)}</small></div>`).join('');
 }else{
  $('myBalance').textContent='$'+current.balance;$('myId').textContent=current.id;$('myUsername').textContent=current.username;
  $('myMessages').innerHTML=db.messages.map(m=>`<div class="notice"><div class="notice-icon">✉</div><div><b>${esc(m.title)}</b><small>${esc(m.text)}</small><small>${esc(m.date)}</small></div></div>`).join('')||'<p>لا توجد رسائل</p>';
  $('storeProducts').innerHTML=db.products.map(p=>`<div class="product"><div class="pic">${p.icon}</div><h3>${esc(p.name)}</h3><p>${esc(p.desc)}</p><div class="price">$${p.price}</div><small>المتاح: ${p.codes.length}</small><br><button class="btn" style="margin-top:10px" onclick="buy(${p.id})" ${p.codes.length?'':'disabled'}>شراء الآن</button></div>`).join('');
  $('myOrders').innerHTML=db.orders.filter(o=>o.userId===current.id).reverse().map(o=>`<tr><td>${esc(o.product)}</td><td>$${o.price}</td><td>${esc(o.date)}</td><td>${esc(o.status)}</td></tr>`).join('')||'<tr><td colspan="4">لا توجد طلبات</td></tr>';
 }
}
function sendBroadcast(){
 if(current.role!=='admin')return;
 let title=$('broadcastTitle').value.trim(),text=$('broadcastText').value.trim(),minutes=Number($('broadcastDuration').value);
 if(!title||!text)return toast('اكتب عنوان الرسالة ومحتواها');
 db.announcement={title,text,type:$('broadcastType').value,expires:Date.now()+minutes*60000};
 db.messages.push({title,text,duration:minutes,date:new Date().toLocaleString('ar-EG')});
 db.notices.push({text:'تم إرسال رسالة عامة: '+title,date:new Date().toLocaleString('ar-EG')});
 save();$('broadcastTitle').value='';$('broadcastText').value='';renderAnnouncement();render();toast('تم نشر الرسالة');
}
function renderAnnouncement(){
 let a=db.announcement;
 if(!a||Date.now()>=a.expires){$('announcement').classList.remove('show');return}
 $('announcement').classList.add('show');$('announceTitle').textContent=a.title;$('announceText').textContent=a.text;updateTimer();
 clearInterval(timer);timer=setInterval(updateTimer,1000);
}
function updateTimer(){
 let a=db.announcement;if(!a||Date.now()>=a.expires){$('announcement').classList.remove('show');clearInterval(timer);return}
 let left=a.expires-Date.now(),m=Math.floor(left/60000),s=Math.floor(left%60000/1000);
 $('announceTimer').textContent=String(m).padStart(2,'0')+':'+String(s).padStart(2,'0');
}
function hideAnnouncement(){$('announcement').classList.remove('show')}
function openProduct(){$('editId').value='';$('modalTitle').textContent='إضافة منتج';$('pName').value='';$('pDesc').value='';$('pPrice').value='';$('pIcon').value='🎮';$('productModal').classList.remove('hidden')}
function closeProduct(){$('productModal').classList.add('hidden')}
function editProduct(id){let p=db.products.find(x=>x.id===id);if(!p)return;$('editId').value=id;$('modalTitle').textContent='تعديل المنتج';$('pName').value=p.name;$('pDesc').value=p.desc;$('pPrice').value=p.price;$('pIcon').value=p.icon;$('productModal').classList.remove('hidden')}
function saveProduct(){
 let name=$('pName').value.trim(),price=Number($('pPrice').value),desc=$('pDesc').value.trim(),icon=$('pIcon').value.trim()||'🎮',id=Number($('editId').value);
 if(!name||!Number.isFinite(price)||price<=0)return toast('أدخل بيانات صحيحة');
 if(id){let p=db.products.find(x=>x.id===id);Object.assign(p,{name,price,desc,icon})}
 else db.products.push({id:Date.now(),name,price,desc,icon,codes:[]});
 save();closeProduct();render();toast('تم حفظ المنتج');
}
function deleteProduct(id){if(!confirm('حذف المنتج؟'))return;db.products=db.products.filter(p=>p.id!==id);save();render()}
function addCodes(){let p=db.products.find(x=>x.id===Number($('codeProduct').value)),codes=$('codeList').value.split(/\r?\n/).map(x=>x.trim()).filter(Boolean);if(!p||!codes.length)return toast('أدخل الأكواد');p.codes.push(...codes);$('codeList').value='';save();render();toast('تمت إضافة الأكواد')}
function buy(id){
 let p=db.products.find(x=>x.id===id);if(!p||!p.codes.length)return toast('المخزون غير متاح');
 if(current.balance<p.price)return toast('رصيدك غير كافٍ');
 if(!confirm('تأكيد شراء '+p.name+' مقابل $'+p.price+'؟'))return;
 let code=p.codes.shift();current.balance-=p.price;
 let date=new Date().toLocaleString('ar-EG');
 db.orders.push({id:'XII-'+Date.now(),userId:current.id,username:current.username,product:p.name,price:p.price,status:'مكتمل',date});
 db.notices.push({text:'تم شراء '+p.name+' بواسطة '+current.username,date});
 save();render();alert('تم الشراء بنجاح\\nكود المنتج: '+code);beep(900);
}
function toggleBlock(id){let u=db.users.find(x=>x.id===id);if(!u)return;u.blocked=!u.blocked;save();render()}
function changeBalance(){
 let u=db.users.find(x=>x.id===$('balanceId').value.trim()&&x.role==='user'),amount=Number($('balanceAmount').value),type=$('balanceType').value;
 if(!u||!Number.isFinite(amount)||amount<=0)return toast('تحقق من ID والمبلغ');
 if(type==='remove'&&u.balance<amount)return toast('رصيد المستخدم غير كافٍ');
 u.balance+=type==='add'?amount:-amount;save();render();toast('تم تحديث الرصيد');
}
function addPayment(){let name=$('payName').value.trim(),info=$('payInfo').value.trim();if(!name||!info)return toast('أدخل البيانات');db.payments.push({name,info});save();render();$('payName').value='';$('payInfo').value='';toast('تمت إضافة طريقة العرض')}
function removePayment(i){db.payments.splice(i,1);save();render()}
function sendSupport(){let text=$('supportText').value.trim();if(!text)return toast('اكتب رسالتك');db.support.push({text,date:new Date().toLocaleString('ar-EG')});save();$('supportText').value='';render();toast('تم تسجيل الرسالة')}
function toggleSound(){sound=!sound;toast(sound?'تم تشغيل الأصوات':'تم إيقاف الأصوات')}
function makeParticles(){
 let root=$('effects');
 for(let i=0;i<35;i++){let p=document.createElement('i');p.className='particle';p.style.left=Math.random()*100+'%';p.style.animationDuration=(7+Math.random()*13)+'s';p.style.animationDelay=(-Math.random()*18)+'s';p.style.opacity=Math.random();root.appendChild(p)}
}
makeParticles();
setInterval(()=>{if(db.announcement&&Date.now()>=db.announcement.expires)$('announcement').classList.remove('show')},1000);
</script>
</body>
</html>
