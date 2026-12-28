<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Как продлить работоспособность жёсткого диска</title>
<style>
  :root{
    --bg:#0f172a; --card:#1e293b; --accent:#38bdf8; --accent2:#22c55e;
    --text:#e2e8f0; --muted:#94a3b8; --warn:#f59e0b; --danger:#ef4444;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{
    font-family:'Segoe UI', system-ui, -apple-system, sans-serif;
    background:var(--bg); color:var(--text); line-height:1.6;
  }
  header{
    background:linear-gradient(135deg,#0ea5e9 0%,#1e3a8a 100%);
    padding:60px 20px; text-align:center;
  }
  header h1{font-size:2.2rem; margin-bottom:12px;}
  header p{color:#dbeafe; max-width:700px; margin:0 auto; font-size:1.05rem;}
  nav{
    position:sticky; top:0; z-index:10;
    background:rgba(15,23,42,.95); backdrop-filter:blur(6px);
    border-bottom:1px solid #334155;
    display:flex; justify-content:center; flex-wrap:wrap; gap:4px; padding:10px;
  }
  nav a{
    color:var(--muted); text-decoration:none; padding:8px 14px;
    border-radius:8px; font-size:.92rem; transition:.2s;
  }
  nav a:hover{color:#fff; background:#1e293b;}
  main{max-width:960px; margin:0 auto; padding:30px 20px 60px;}
  section{margin-bottom:45px;}
  h2{
    font-size:1.5rem; margin-bottom:18px; padding-left:12px;
    border-left:4px solid var(--accent);
  }
  .card{
    background:var(--card); border-radius:14px; padding:20px 22px;
    margin-bottom:16px; border:1px solid #334155;
  }
  .card h3{color:var(--accent); margin-bottom:8px; font-size:1.1rem;}
  .card p{color:var(--muted);}
  .grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:16px;}
  .stat{
    background:var(--card); border-radius:14px; padding:22px; text-align:center;
    border:1px solid #334155;
  }
  .stat .num{font-size:2rem; font-weight:700; color:var(--accent);}
  .stat .lbl{color:var(--muted); font-size:.9rem; margin-top:4px;}
  .badge{
    display:inline-block; padding:3px 10px; border-radius:999px;
    font-size:.78rem; font-weight:600; margin-right:6px;
  }
  .b-green{background:rgba(34,197,94,.15); color:var(--accent2);}
  .b-yellow{background:rgba(245,158,11,.15); color:var(--warn);}
  .b-red{background:rgba(239,68,68,.15); color:var(--danger);}
  ul{list-style:none;}
  ul li{padding:8px 0 8px 26px; position:relative; color:var(--muted);}
  ul li::before{content:"▸"; position:absolute; left:6px; color:var(--accent);}
  .checklist li{cursor:pointer; transition:.2s;}
  .checklist li::before{content:"☐"; font-size:1.1rem; top:6px;}
  .checklist li.done{color:var(--accent2); text-decoration:line-through;}
  .checklist li.done::before{content:"☑"; color:var(--accent2);}
  .temp-demo{
    background:var(--card); border-radius:14px; padding:24px; text-align:center;
    border:1px solid #334155;
  }
  .temp-value{font-size:2.4rem; font-weight:700; transition:color .3s;}
  .temp-bar{
    height:14px; border-radius:7px; margin:16px auto; max-width:500px;
    background:linear-gradient(90deg,#22c55e 0%,#22c55e 40%,#f59e0b 55%,#ef4444 75%,#ef4444 100%);
    position:relative;
  }
  .temp-marker{
    position:absolute; top:-6px; width:4px; height:26px; background:#fff;
    border-radius:2px; transition:left .3s; box-shadow:0 0 8px rgba(255,255,255,.6);
  }
  input[type=range]{width:100%; max-width:500px; margin-top:10px; accent-color:var(--accent);}
  .tools{display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:16px;}
  .tool{
    background:var(--card); border-radius:14px; padding:18px; border:1px solid #334155;
  }
  .tool h3{font-size:1rem; color:#fff; margin-bottom:6px;}
  .tool p{font-size:.88rem; color:var(--muted);}
  footer{
    text-align:center; padding:30px 20px; color:var(--muted);
    border-top:1px solid #334155; font-size:.88rem;
  }
  .warn-box{
    background:rgba(245,158,11,.1); border-left:4px solid var(--warn);
    border-radius:8px; padding:14px 18px; color:#fde68a; margin-top:12px;
  }
</style>
</head>
<body>

<header>
  <h1>💾 Как продлить работоспособность жёсткого диска</h1>
  <p>Практическая инструкция по защите HDD от преждевременного выхода из строя и раннему выявлению признаков деградации.</p>
</header>

<nav>
  <a href="#why">Почему HDD ломается</a>
  <a href="#risks">Факторы риска</a>
  <a href="#temp">Температура</a>
  <a href="#smart">S.M.A.R.T.</a>
  <a href="#tools">Программы</a>
  <a href="#checklist">Чек-лист</a>
</nav>

<main>

  <!-- Проблема и цель -->
  <section id="why">
    <h2>Почему это важно</h2>
    <div class="grid">
      <div class="stat"><div class="num">3–5 лет</div><div class="lbl">средний срок службы HDD</div></div>
      <div class="stat"><div class="num">6–8 лет</div><div class="lbl">при бережном обращении</div></div>
      <div class="stat"><div class="num">2–3 года</div><div class="lbl">при постоянной нагрузке</div></div>
    </div>
    <div class="card" style="margin-top:16px;">
      <h3>Проблема проекта</h3>
      <p>Многие пользователи воспринимают HDD как «неубиваемое хранилище» и не предпринимают профилактических действий до появления щелчков или ошибок чтения — когда восстановление уже затруднено.</p>
    </div>
    <div class="card">
      <h3>Цель</h3>
      <p>Разработать понятную инструкцию, выполнение которой снижает риск преждевременного выхода HDD из строя и позволяет вовремя заметить признаки деградации.</p>
    </div>
  </section>

  <!-- Факторы риска -->
  <section id="risks">
    <h2>Что сокращает жизнь HDD</h2>
    <div class="grid">
      <div class="card">
        <h3>⚙️ Механический износ</h3>
        <p>Изнашивается шпиндельный двигатель, головки могут коснуться пластин. Удары, падения и перенос работающего диска — риск необратимых повреждений. Western Digital рекомендует сначала выключить и отсоединить накопитель.</p>
      </div>
      <div class="card">
        <h3>🌡️ Температура и влажность</h3>
        <p>Перегрев выше 40 °C повышает риск отказа механики. Для хранения: 15–25 °C. Влажность выше 60 % — риск коррозии, ниже 20 % — риск статического электричества.</p>
      </div>
      <div class="card">
        <h3>⚡ Питание и скачки напряжения</h3>
        <p>Скачок напряжения повреждает электронику. Используй сетевой фильтр или ИБП. Важно корректное завершение работы — не выдёргивай USB сразу после копирования.</p>
      </div>
      <div class="card">
        <h3>🔄 Частые циклы включения/выключения</h3>
        <p>Каждый запуск и остановка шпинделя — механический стресс. Важнее стабильный тепловой режим и отсутствие лишних циклов без необходимости.</p>
      </div>
      <div class="card">
        <h3>📉 Накопление ошибок</h3>
        <p>HDD переназначает «плохие» сектора из резервной области, но быстрый рост переназначенных секторов — тревожный признак.</p>
      </div>
      <div class="card">
        <h3>💾 Отсутствие резервных копий</h3>
        <p>Резервное копирование — обязательная часть стратегии «продления работоспособности» в широком смысле.</p>
      </div>
    </div>
  </section>

  <!-- Интерактив: температура -->
  <section id="temp">
    <h2>🌡️ Интерактив: проверь температуру</h2>
    <div class="temp-demo">
      <p style="color:var(--muted); margin-bottom:8px;">Подвигай ползунок и посмотри, как температура влияет на риск:</p>
      <div class="temp-value" id="tempVal">35 °C</div>
      <div class="temp-bar"><div class="temp-marker" id="marker" style="left:30%;"></div></div>
      <input type="range" id="tempSlider" min="10" max="70" value="35">
      <p id="tempStatus" style="margin-top:14px; font-weight:600;"></p>
      <div class="warn-box">Рабочая температура выше 40 °C заметно повышает риск отказа механики.</div>
    </div>
  </section>

  <!-- S.M.A.R.T. -->
  <section id="smart">
    <h2>🩺 Диагностический минимум: S.M.A.R.T.</h2>
    <div class="card">
      <p><b>S.M.A.R.T.</b> (Self-Monitoring, Analysis and Reporting Technology) — встроенная система самодиагностики HDD. Она отслеживает температуру, частоту ошибок чтения/записи, количество переназначенных секторов, время раскрутки шпинделя и другие параметры.</p>
      <p style="margin-top:10px;">S.M.A.R.T. не предсказывает отказ со стопроцентной точностью, но позволяет заметить <b>тренд ухудшения</b> до того, как диск перестанет читаться.</p>
    </div>
    <div class="grid">
      <div class="card"><span class="badge b-green">НОРМА</span><h3>Хорошо</h3><p>Температура в норме, переназначенных секторов нет.</p></div>
      <div class="card"><span class="badge b-yellow">ВНИМАНИЕ</span><h3>Следить</h3><p>Растёт число переназначенных секторов или температура выше 45 °C.</p></div>
      <div class="card"><span class="badge b-red">ОПАСНО</span><h3>Тревога</h3><p>Щелчки, ошибки чтения, быстрый рост «плохих» секторов — срочно делай бэкап.</p></div>
    </div>
  </section>

  <!-- Программы -->
  <section id="tools">
    <h2>🛠️ Базовый набор программ</h2>
    <div class="tools">
      <div class="tool">
        <h3>CrystalDiskInfo</h3>
        <p>Бесплатная утилита для Windows: температура, часы наработки, статус здоровья и ключевые S.M.A.R.T.-атрибуты. Подходит для быстрой первой проверки.</p>
      </div>
      <div class="tool">
        <h3>Victoria</h3>
        <p>Более глубокий инструмент для сканирования поверхности и работы с S.M.A.R.T. на низком уровне. Использовать осторожно — некоторые режимы могут изменять данные.</p>
      </div>
      <div class="tool">
        <h3>Hard Disk Sentinel</h3>
        <p>Удобен для отслеживания трендов: графиков температуры и состояния, а не только разовых показателей.</p>
      </div>
    </div>
  </section>

  <!-- Чек-лист -->
  <section id="checklist">
    <h2>✅ Чек-лист: продли жизнь диску</h2>
    <div class="card">
      <p style="margin-bottom:10px; color:var(--muted);">Нажимай на пункты, чтобы отметить выполнение:</p>
      <ul class="checklist" id="checklist">
        <li>Не перемещать работающий HDD, выключать перед переносом</li>
        <li>Обеспечить охлаждение: температура ниже 40 °C</li>
        <li>Использовать сетевой фильтр или ИБП</li>
        <li>Корректно завершать работу и извлекать USB</li>
        <li>Не устраивать лишние циклы включения/выключения</li>
        <li>Раз в месяц проверять S.M.A.R.T. (CrystalDiskInfo)</li>
        <li>Следить за ростом переназначенных секторов</li>
        <li>Делать резервные копии важных данных</li>
        <li>При щелчках или ошибках чтения — сразу бэкап</li>
      </ul>
      <p id="progress" style="margin-top:14px; color:var(--accent); font-weight:600;">Выполнено: 0 из 9</p>
    </div>
  </section>

</main>

<footer>
  <p>Проект ученика 9 класса · Тема: «Как продлить работоспособность жёсткого диска»</p>
  <p style="margin-top:6px;">Сайт работает автономно, без интернета и сторонних библиотек.</p>
</footer>

<script>
  // --- Интерактив температуры ---
  const slider = document.getElementById('tempSlider');
  const tempVal = document.getElementById('tempVal');
  const marker = document.getElementById('marker');
  const tempStatus = document.getElementById('tempStatus');

  function updateTemp(){
    const t = +slider.value;
    tempVal.textContent = t + ' °C';
    const pct = ((t - 10) / (70 - 10)) * 100;
    marker.style.left = pct + '%';

    if (t < 40) {
      tempVal.style.color = '#22c55e';
      tempStatus.textContent = '✅ Норма — диск в безопасном режиме';
      tempStatus.style.color = '#22c55e';
    } else if (t < 50) {
      tempVal.style.color = '#f59e0b';
      tempStatus.textContent = '⚠️ Повышенная температура — следи за охлаждением';
      tempStatus.style.color = '#f59e0b';
    } else {
      tempVal.style.color = '#ef4444';
      tempStatus.textContent = '🔥 Перегрев — высокий риск отказа механики!';
      tempStatus.style.color = '#ef4444';
    }
  }
  slider.addEventListener('input', updateTemp);
  updateTemp();

  // --- Чек-лист ---
  const items = document.querySelectorAll('#checklist li');
  const progress = document.getElementById('progress');

  items.forEach(li => {
    li.addEventListener('click', () => {
      li.classList.toggle('done');
      const done = document.querySelectorAll('#checklist li.done').length;
      progress.textContent = `Выполнено: ${done} из ${items.length}`;
    });
  });
</script>
</body>
</html>
