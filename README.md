<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title data-i18n="page_title">Подробный гайд — Terraria (прохождение, боссы, крафт)</title>
  <link rel="stylesheet" href="style.css">
  <meta name="description" content="Детальный русскоязычный гайд по Terraria — от начала до убийства главного босса (Moon Lord).">
  <style>
    :root{
  --bg:#0b1320;
  --card:#071022;
  --accent:#7be495;
  --muted:#9aa7b2;
  --glass: rgba(255,255,255,0.03);
  --maxw:1100px;
  --radius:12px;
}
*{box-sizing:border-box}
body{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; background:linear-gradient(180deg,var(--bg),#071123); color:#e6f0f2; margin:0; line-height:1.5}
.container{max-width:var(--maxw);margin:0 auto;padding:28px}
.site-header{backdrop-filter: blur(6px);position:sticky;top:0;z-index:40;background:linear-gradient(180deg, rgba(2,6,10,0.6), rgba(2,6,10,0.2));border-bottom:1px solid rgba(255,255,255,0.03)}
.header-inner{display:flex;align-items:center;justify-content:space-between;padding:10px 0}
.brand{display:flex;align-items:center;gap:14px}
.logo{width:68px;height:auto;border-radius:8px;box-shadow: 0 6px 18px rgba(0,0,0,0.6)}
.title-wrap h1{margin:0;font-size:18px}
.subtitle{margin:0;font-size:13px;color:var(--muted)}
.top-nav a{color:var(--muted);margin-left:18px;text-decoration:none}
.top-nav a:hover{color:var(--accent)}
.mobile-menu{display:none;background:none;border:0;color:var(--muted);font-size:22px; margin: 100px 100px 100px 100px;}

.hero{padding:48px 0;background-image: linear-gradient(180deg, rgba(0,0,0,0.2), rgba(0,0,0,0.6));}
.hero-inner{display:flex;gap:28px;align-items:center}
.hero-left{flex:1}
.hero-right{flex:1;display:flex;justify-content:center}
.hero-img{width:2700px;max-width:100%;border-radius:10px;box-shadow:0 18px 40px rgba(0,0,0,0.6);transition: all 0.3s ease;}
.hero-img:hover{transform: translateY(-2px);}
#starthousepng{width: 400px; height: 270px;border-radius: 20px;}
.with-img{display: flex; gap: 220px;}
.shop-img{width: 1200px;max-width:100%;border-radius:20px;}
.btn{display:inline-block;margin-top:12px;background:linear-gradient(90deg,var(--accent),#58c2ff);  border: none;cursor: pointer;color:#07202a;padding:10px 16px;border-radius:10px;text-decoration:none;font-weight:600; transition: all 0.3s ease;}
.btn111{background:linear-gradient(90deg,var(--accent),#58c2ff);  cursor: pointer;color:#07202a;border-radius:10px;text-decoration:none; transition: all 0.3s ease; width: 45px;height: 45px;padding: 10px 10px 10px 12px;}
.btn:hover{transform: translateY(-2px);}
.open-menu{display:inline-block;margin-top:0 0 0 0;background-color: var(--accent); padding:px 10px;border-radius:10px;text-decoration:none;font-weight:9;transition: all 0.3s ease;height: 26px;-webkit-text-fill-color: #000000;}
.open-menu:hover{background-color: #aedab9;}
.open-menu:active{transform:scale(0.78);}
.btn a{text-decoration: none; color: rgb(0, 0, 0);margin-top: 15px; padding: 10px 15px;}

.cart-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.cart{background:rgba(255,255,255,0.02);padding:12px;border-radius:10px;transition: all 0.3s ease;height: 710px; width: 325px;}
.cart:hover{transform: translateY(-4px); }
.cart-hero img{width:100%;border-radius:10px;margin-top:12px}
.cart-img{width: 300px; height: 280px; border-radius: 10px ;    }
.cart h3{text-align: center; font-size: 20px; font-family: arial;color: var(--accent);}
.item-stats { list-style: none; padding: 0;margin: 15px 0 0;font-size: 0.95em;line-height: 1.6}
.item-stats li {background: rgba(255,255,255,0.05);padding: 6px 10px;border-radius: 8px;margin-bottom: 6px;transition: background 0.2s;}
.item-stats .price {font-weight: bold; font-size: 1.1em;color: var(--accent);text-align: center;background: rgba(0,255,180,0.15);}
#ryda{font-size: 20px;}
#ryda1{font-size: 18px;}
.toc{background:var(--glass);border-radius:var(--radius);padding:18px;margin-top:18px}
#toc a:hover{color:var(--accent)}
.GoShoping{background:var(--glass);border-radius:var(--radius);padding:18px;  display: grid;grid-template-columns: repeat(3, 1fr);column-gap: 20px; /* расстояние между карточками по горизонтали */row-gap: 10px;    /* расстояние между строками (уменьшено) */ justify-items: center;}
.shhop1{ grid-template-columns: repeat(3, 1fr);  grid-template-columns: repeat(3, 1fr);column-gap: 20px; /* расстояние между карточками по горизонтали */row-gap: 10px;    /* расстояние между строками (уменьшено) */ justify-items: center;}
.container1{max-width:var(--maxw);margin:0 auto;padding:28px;}
#worldter h2 {color: var(--accent);font-size: 1.8em;text-align: center;margin-bottom: 20px;text-shadow: 0 0 8px rgba(0, 255, 180, 0.3);}
#worldter p {font-size: 1.05em;line-height: 1.6;text-align: justify;}
#vvodshop h2 {color: var(--accent);font-size: 1.8em;text-align: center;margin-bottom: 20px;text-shadow: 0 0 8px rgba(0, 255, 180, 0.3);}
#vvodshop p {font-size: 1.4em;line-height: 1.6;text-align: justify;}
#y121 {color: #7be495;}
#y1211 {color: #7be495; font-size: 17.5px;}
#y1212{font-weight: bold;}
.shop{padding:48px 0;background-image: linear-gradient(180deg, rgba(0,0,0,0.2), rgba(0,0,0,0.6));}
.shop-inner{display:flex;gap:28px;align-items:center}
.shop-left{flex:1}
.shop-right{flex:1;display:flex;justify-content:center; }
.shop-img{width:2700px;max-width:100%;border-radius:10px;box-shadow:0 18px 40px rgba(0,0,0,0.6);transition: all 0.3s ease;}
.shop-img:hover{transform: translateY(-2px);}
#shop{height: 40000px; border-radius: 25px;}
#shops{display:inline-block;margin-top:12px;animation: shine 6s infinite;background:linear-gradient(110deg, var(--accent), blue,rgb(2, 250, 209),  #58c2ff);color:#07202a;padding:10px 16px;border-radius:10px;text-decoration:none;font-weight:600; transition: all 0.3s ease;background-size: 200% 100%;color: white;}
#shops:active{transform:scale(0.1);}
#shopsz {display: inline-block;margin-top: 12px;animation: shine 6s linear infinite;background: linear-gradient(110deg, var(--accent), blue, rgb(2, 250, 209), #58c2ff);background-size: 300% 300%; /* делаем запас по обеим осям */color: #fff;padding: 10px 16px;border-radius: 10px;text-decoration: none;font-weight: 600;transition: all 0.3s ease;}
@keyframes shine {0% {background-position: 0% 100%;}50% {background-position: 100% 0%;}100% {background-position: 0% 100%;}}
#shops:hover{transform: translateY(-2px);}
#shops1{text-decoration: none;color:var(--muted) ;}
#text{color:var(--accent)}
#moonlorgimg:hover{transform: translateY(-2px);}
#moonlorgimg{transition: all 0.3s ease;}
#shopZ{color:var(--accent); text-align: center;}
.topic{margin-top:30px;padding:18px;background:linear-gradient(180deg, rgba(255,255,255,0.01),transparent);border-radius:10px}
.check{list-style: none;padding:0;margin:12px 0}
.check li::before{content:'•';color:var(--accent);margin-right:8px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px;margin-top:12px}
.card{background:rgba(255,255,255,0.02);padding:12px;border-radius:10px; transition: all 0.3s ease;}
.card:hover{transform: translateY(-4px); }
.craft-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;align-items:center}
.craft-grid img{width:100%;border-radius:8px}
.boss-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;}
.boss-list1{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.boss{background:rgba(255,255,255,0.02);padding:12px;border-radius:10px;transition: all 0.3s ease;}
.boss:hover{transform: translateY(-4px); }
.boss-hero img{width:100%;border-radius:10px;margin-top:12px}
.pro-tips{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:12px;border-radius:10px}
.credit{font-size:13px;color:var(--muted)}
.site-footer{padding:20px 0;text-align:center;color:var(--muted);border-top:1px solid rgba(255,255,255,0.02);margin-top:32px; border-radius: 20px;}
.small{font-size:12px;color:var(--muted)}
.start:hover{transform: translateY(-5px); box-shadow: 0 12px 24px rgb(0, 0, 0);}
.reveal{opacity:0;transform:translateY(40px);transition:all 600ms cubic-bezier(.2,.9,.2,1)}
.reveal.visible{opacity:1;transform:none}
#startgameq, #issled, #craft1, #builds1, #bosses1, #moonlord1, #tips1 {color: rgb(129, 129, 129); text-decoration: none;}
@media (max-width:900px){.hero-inner{flex-direction:column}.craft-grid{grid-template-columns:1fr}.top-nav{display:none}.mobile-menu{display:block}}
.craftimg{width: 500px; border-radius: 10px; margin: 10px 10px 10px 10px;transition: all 0.3s ease;}
.craftimg:hover{transform: translateY(-4px); }
.overlay {position: fixed;top: 0;left: 0;width: 100%; height: 100%;background: rgba(0,0,0,0.6); /* мутность */display: none; /* скрыто по умолчанию */align-items: center;justify-content: center;z-index: 1000; /* поверх всего */}
.overlay1 {position: fixed;top: 0;left: 0;width: 100%; height: 100%;background: rgba(0,0,0,0.6); /* мутность */display: none; /* скрыто по умолчанию */align-items: center;justify-content: center;z-index: 1000; /* поверх всего */}
.menu {background: var(--bg);padding: 20px;border-radius: 10px;max-width: 500px; width: 90%;text-align: center;position: relative;height: 670px;}
.close-btn {margin-top: 15px; padding: 10px 15px;background: #dc2626; border: none;color: white;font-size: 16px;border-radius: 8px;cursor: pointer;transition: all 0.3s ease;}
.close-btn:hover { background: #ef4444; }
.close-btn:active{transform:scale(0.58);}
#zagolovok{text-align: center;color:var(--accent)}
#p134{margin: 10px 10px 10px 10px;}
.neon-text{color:var(--accent); text-shadow:0 0 4px var(--accent), 0 0 8px var(--accent), 0 0 15px var(--accent);}
.neon-textM{color:var(--accent); text-shadow:0 0 3px var(--accent), 0 0 6px var(--accent), 0 0 8px var(--accent);}
.btn-glass{background:var(--accent); color:#000000; border:1px solid var(--accent); backdrop-filter:blur(10px);border-radius: 4px; margin: 10px 10px 10px 10px; width: 50px;.btn--outline{background:transparent; border:2px solid #007BFF; color:#007BFF;}cursor:pointer; text-align:center;}
.btn--outline:hover{background:#007BFF; color:#fff;}.btn-wave{position:relative; overflow:hidden;} /* Контейнер с волной */
.btn-wave::after{content:""; position:absolute; width:100%; height:100%; top:0; left:-100%; background:rgba(255,255,255,0.3); transform:skewX(-20deg); transition:left 0.5s;} /* Полоса */
.btn-wave:hover::after{left:100%;} /* Анимация волны при ховере */
.btn:active{transform:scale(0.58);}
.custom-list {list-style: none; /* убираем стандартные кружки */ padding: 0;}

.custom-list li { margin: 8px 0; padding-left: 28px; /* отступ для символа */ position: relative;}

/* индивидуальные символы */
.sword::before {content: "🛡️"; position: absolute;left: 0;}
.bow::before {content: "🏹";position: absolute;left: 0;}
.magic::before {content: "🔮";position: absolute;left: 0;}
.summon::before {content: "🌙";position: absolute;left: 0;}
.boss-list {display: grid;grid-template-columns: repeat(3, 1fr); /* 3 карточки в ряд */gap: 24px 20px; /* 24px вертикаль, 20px горизонталь */justify-items: center;align-items: start;}

/* Адаптив — на планшетах 2 в ряд */
@media (max-width: 900px) {.boss-list {grid-template-columns: repeat(2, 1fr);}}

/* На телефонах — 1 в ряд */
@media (max-width: 600px) {.boss-list {grid-template-columns: 1fr;}}

  </style>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <div class="brand">
        <img src="images/terraria-logo.png" alt="Terraria" class="logo">
        <div class="title-wrap">
          <h1 class="neon-text" data-i18n="main_title">Terraria — Подробный гайд</h1>
          <p class="subtitle" data-i18n="main_subtitle">Прохождение, крафт, магазин, и битва с главным боссом</p>
        </div>
      </div>
      <nav class="top-nav">
        <a href="#shop" data-key="nav_shops" data-i18n="nav_shop">Магазин</a>
        <a href="#start" data-key="nav_start" data-i18n="nav_start">Начало</a>
        <a href="#craft" data-key="nav_craft" data-i18n="nav_craft">Крафт</a>
        <a href="#bosses" data-key="nav_bosses" data-i18n="nav_bosses">Боссы</a>
        <a href="#moonlord" data-key="nav_moonlord" data-i18n="nav_moonlord">Moon Lord</a>
        <button id="lang-toggle" class="btn-glass" aria-label="Toggle language" data-i18n="lang_button">EN</button>
      </nav>
      <button class="mobile-menu" aria-label="Открыть меню" data-i18n="mobile_menu">☰</button>
    </div>
  </header>

  <main>
    <section class="hero" id="hero">
      <div class="hero-inner container reveal">
        <div class="hero-left">
          <h2 data-i18n="hero_title">Погрузись в мир пиксельного приключения</h2>
          <p data-i18n="hero_description">Terraria — игра о творчестве, исследовании и сражениях. Здесь мы пройдем путь от первой кирки до финального столкновения с Moon Lord — шагая по биомам, собирая ресурсы и создавая арсенал, способный изменить судьбу мира.</p>
          <a class="btn" href="#start" data-i18n="hero_button_start">Начать читать</a>
          <a class="btn" href="#shop" data-i18n="hero_button_shop">Магазин</a>
        </div>
        <div class="hero-right">
          <img src="images/hero-craft.png" alt="Скриншот крафта" class="hero-img"/>
        </div>
      </div>
    </section>

    <section class="toc container reveal" id="worldter">
      <h2 id="starty" data-i18n="world_title">О мире Terraria</h2>
      <p data-i18n="world_desc1">Мир Terraria — живой и постоянно меняющийся. Каждый новый мир генерируется случайно: от расположения биомов до глубины подземелий. Здесь вас ждут джунгли, пустыни, океаны, подземные пещеры и даже подземный ад.</p>
      <p data-i18n="world_desc2">Исследуйте мир шаг за шагом, создавайте карты и метки, изучайте биомы. Terraria награждает тех, кто ищет приключения — редкие сундуки, ресурсы и события скрыты в самых неожиданных местах.</p>
    </section>

    <section class="toc container reveal" id="toc">
      <h3 id="text" data-i18n="toc_title">Содержание</h3>
      <ol>
        <li><a href="#start" id="startgameq" data-i18n="toc_item1">Начало игры и первое снаряжение</a></li>
        <li><a href="#explore" id="issled" data-i18n="toc_item2">Исследование мира и ресурсы</a></li>
        <li><a href="#craft" id="craft1" data-i18n="toc_item3">Крафт и важные станции</a></li>
        <li><a href="#builds" id="builds1" data-i18n="toc_item4">Сборки (mage/ranged/melee/summon)</a></li>
        <li><a href="#bosses" id="bosses1" data-i18n="toc_item5">Боссы по этапам</a></li>
        <li><a href="#moonlord" id="moonlord1" data-i18n="toc_item6">Тактика для Moon Lord</a></li>
        <li><a href="#tips" id="tips1" data-i18n="toc_item7">Полезные советы и чек-лист</a></li>
        <li><a href="#shop" id="shops1" data-i18n="toc_item8">Магазин</a></li>
      </ol>
    </section>

    <section class="topic container reveal" id="start">
      <h2 data-i18n="start_title">1. Начало игры — первые шаги</h2>
      <p data-i18n="start_desc">Первые минуты в Terraria — это шаг в бескрайний мир приключений! Начни с простого: собери дерево, чтобы создать свои первые инструменты и построить укрытие. Используй кирку, чтобы добывать руду, и создавай броню для защиты от монстров, выходящих по ночам. Постепенно осваивай крафт, улучшай снаряжение и исследуй подземелья, где тебя ждут сокровища и опасности. Каждый новый день — шанс стать сильнее и построить мир своей мечты!</p>
      <div class="with-img">
        <ul class="check">
          <li data-i18n="start_check1">Собрать 10+ дерева</li>
          <li data-i18n="start_check2">Создать броню для защиты от монстров</li>
          <li data-i18n="start_check3">Сделать верстак и факелы</li>
          <li data-i18n="start_check4">Построить первую простую базу</li>
          <li data-i18n="start_check5">Пережить первую ночь</li>
        </ul>
        <img src="images/starthouse.png" alt="Стартовый дом" id="starthousepng">
      </div>
    </section>

    <section class="topic container reveal" id="explore">
      <h2 data-i18n="explore_title">2. Исследование и ресурсы</h2>
      <p data-i18n="explore_desc1">Исследование — ключ к успеху. Копайте по горизонтали и вертикали, ищите руды (железо/свинец → серебро/золото → демоническая руда в аду и т.д.). Не забывайте об уникальных биомах: джунгли, подземелье, ада. Каждый зона дарит свои материалы и угрозы.</p>
      <p data-i18n="explore_desc2">Для начала будет достаточно железа и меди, потом можно переходить к более ценным рудам.</p>
      <p data-i18n="explore_desc3">Все эти ресурсы находятся в шахтах и необходимы для выживания в Terraria. Также в пещерах можно встретить разные структуры в которых находятся ценные вещи, руды, оружие и броня.</p>
      <div class="cards">
        <article class="card">
          <h4 id="text" data-i18n="card1_title">Руды и прогресс</h4>
          <p data-i18n="card1_desc">Сначала: медь/железо (эти руды лежат ближе к поверхности): не особо ценные, но и легко добываемые → промежуточная руда (например вольфрам): лежит уже поглубже, нужен в редких крафтах → золото (особо ценная руда): лежит еще глубже, можно делать золотые монеты для торговли. В Хардмоде — мифрил/орихалк и т. п.</p>
        </article>
        <article class="card">
          <h4 id="text" data-i18n="card2_title">Биомы</h4>
          <p data-i18n="biome1">Лес — спокойное место для начала.</p>
          <p data-i18n="biome2">Пустыня — жара и опасные враги.</p>
          <p data-i18n="biome3">Подземелье — мрак и сокровища.</p>
          <p data-i18n="biome4">Ад (Преисподняя) — лавовые реки и демоны.</p>
          <p data-i18n="biome5">Джунгли — густая растительность и ловушки.</p>
          <p data-i18n="biome6">Crimson — искажённые земли зла.</p>
          <p data-i18n="biome7">Святые земли — сияние и волшебные существа.</p>
        </article>
        <article class="card">
          <h4 id="text" data-i18n="card3_title">Ресурсы для боя</h4>
          <h4 data-i18n="armor_title">Броня:</h4>
          <p data-i18n="armor1">Для начала подойдет: деревянная, тыквенная или кактусовая броня</p>
          <p data-i18n="armor2">Для более продвинутых игроков: обсидиановая/ниндзя броня</p>
          <p data-i18n="armor3">Для самых топовых игроков: Броня солнечной вспышки/Броня мага</p>
        </article>
      </div>
    </section>

    <section class="topic container reveal" id="craft">
      <h2 id="text" data-i18n="craft_title">3. Крафты в Terraria — путь к выживанию и могуществу</h2>
      <p data-i18n="craft_desc1">Каждый герой в Terraria начинает с простых инструментов и пустыми руками, но именно система крафта превращает его из обычного выжившего в истинного мастера приключений. Первые шаги просты: собери немного древесины, построй верстак и начни создавать базовые инструменты. Верстак станет твоим первым помощником, ведь с его помощью ты сможешь делать двери, факелы, оружие и даже мебель для своего дома.</p>
      <img src="images/verst.png" class="craftimg" alt="Верстак">
      <img src="images/verst2.png" class="craftimg" alt="Верстак2">
      <p data-i18n="craft_desc2">Когда первые предметы готовы, пора задуматься о прогрессе. Найди залежи руды, расплавь её в печи и выкуй себе броню и меч. Каждая новая руда открывает целую ветку рецептов: медь, железо, серебро, золото — и это только начало. Со временем появятся новые станции: наковальни для металлов, алхимические столы для зелий, кузницы для редких материалов из ада.</p>
      <p data-i18n="craft_desc3">Создание предметов в Terraria — это не просто необходимость, а настоящее творчество. Некоторые вещи можно улучшать, объединяя аксессуары или усиливая их редкими материалами. Например, из обычного когтя можно сделать мощный амулет, а из простого крюка — легендарный «Крюк Грозы». Важно экспериментировать и использовать Справочник Гида — он покажет все возможные рецепты для любого предмета, который окажется у тебя в инвентаре.</p>
      
      <h3 id="zagolovok" data-i18n="craft_tips_title">Полезные советы для начинающих крафтеров:</h3>
      <ul>
        <li data-i18n="craft_tip1">Собирай разные типы руд и материалов — даже ненужные на первый взгляд вещи могут пригодиться позже.</li>
        <li data-i18n="craft_tip2">Создавай зелья перед сражениями: даже простое зелье железной кожи может изменить исход боя.</li>
        <li data-i18n="craft_tip3">Не забывай проверять новые станции — многие предметы доступны только у определённых верстаков.</li>
        <li data-i18n="craft_tip4">Если видишь редкий биом — исследуй его! Там можно найти уникальные ресурсы для крафта.</li>
        <li data-i18n="craft_tip5">Храни излишки предметов в сундуках — они могут пригодиться для редких комбинаций.</li>
      </ul>
      
      <h3 id="zagolovok" data-i18n="craft_facts_title">Интересные факты:</h3>
      <ul>
        <li data-i18n="craft_fact1">В Terraria более 4000 рецептов крафта — от простых факелов до легендарного оружия.</li>
        <li data-i18n="craft_fact2">Некоторые предметы можно создать только во время определённых событий, например, Кровавой Луны.</li>
        <li data-i18n="craft_fact3">Магические артефакты часто требуют редких материалов вроде Душ Света или Душ Тьмы.</li>
        <li data-i18n="craft_fact4">Существуют даже предметы, которые крафтятся исключительно из других скрафченных вещей — цепочка может достигать десятков шагов!</li>
      </ul>
      
      <p id="p134" data-i18n="craft_conclusion">Крафт — это суть прогресса в Terraria. Каждый новый рецепт открывает перед тобой больше возможностей, каждая станция — новые идеи. В какой-то момент ты поймёшь, что весь твой мир — огромная мастерская, где каждая вещь сделана твоими руками. Создавай, экспериментируй и становись сильнее — ведь именно в этом и заключается магия Terraria.</p>
    </section>

    <section class="topic container reveal" id="builds">
      <h2 data-i18n="builds_title">4. Сборки: как собирать персонажа</h2>
      <p>⚔️ Сборки: как собирать персонажа
В Terraria каждый стиль игры открывает совершенно разные ощущения — от тяжёлых ближних сражений до магических дуэлей на расстоянии.
Выберите одну специализацию и развивайте её — это позволит сконцентрироваться на нужных аксессуарах, броне и оружии, особенно перед встречей с Мунлордом, где универсальность часто уступает силе специализации.</p>
      <ul class="custom-list">
        <li><strong data-i18n="build_melee" id="y121"class="sword">Melee:</strong> <span data-i18n="build_melee_desc">высокая выносливость и брони; мечи с критом.</span></li>
        <li><strong data-i18n="build_ranged"id="y121"class="bow">Ranged:</strong> <span data-i18n="build_ranged_desc">дальний бой, платформы и ракеты/стрельба.</span></li>
        <li><strong data-i18n="build_magic"id="y121"class="magic">Magic:</strong> <span data-i18n="build_magic_desc">способность наносить мощный DPS и управлять пространством.</span></li>
        <li><strong data-i18n="build_summon"id="y121"class="summon">Summon:</strong> <span data-i18n="build_summon_desc">призывать помощников, фокусироваться на прокачке прислужников.</span></li>
      </ul>
    </section>

    <section class="topic container reveal" id="bosses">
      <h2 id="y121">5. Боссы — этапы прогресса</h2>
      <p>Боссы в Terraria — это не просто сильные враги, а важные вехи в развитии персонажа. Каждый из них открывает доступ к новым материалам, предметам и возможностям, делая игру всё глубже и интереснее. Сражения с ними требуют подготовки: улучшенной брони, подходящего оружия, зелий, арены и правильной тактики.
Победа над каждым боссом — это переход на новый уровень сложности, где открываются редкие ресурсы и новые этапы прогресса. Именно босс-файты делают Terraria по-настоящему эпичной — ведь каждая битва ощущается как шаг к вершине мира.</p>

      <div class="boss-list1">
        <article class="boss">
          <h4 id="y1211">🟢 1. Pre-Hardmode боссы</h4>
          <p >Первые боссы обучают основам боя и подготовке.

<p>King Slime — лёгкое начало, тренировка уклонений.</p>

<p>Eye of Cthulhu — проверка силы, дарит первый серьёзный лут.</p>

<p>Eater of Worlds / Brain of Cthulhu — открывают уникальные руды миров.</p>

<p>Skeletron — страж подземелья, даёт доступ к ценным предметам.</p>

<p id="y1212">💡 Совет: строй арену с платформами и используй зелья — даже простая подготовка решает всё.</p>
        </article>
        <article class="boss">
          <h4 id="y1211">🔥 2. Wall of Flesh</h4>
          <p>Финал обычного режима и портал в Hardmode.
Битва сложная, но награда огромна: после победы появляются новые руды, NPC и целый уровень прогресса.
⚔️ Совет: строй длинную арену в аду и возьми зелья регенерации и скорости.</p>
        </article>
        <article class="boss">
          <h4 id="y1211">⚙️ 3. Hardmode — механические боссы</h4>
          <p >Испытание для опытных игроков.
<p>The Twins — дуэль скорости и точности.</p>
<p>The Destroyer — идеально бить оружием с взрывным уроном.</p>
<p>Skeletron Prime — проверка на выносливость и ловкость.</p>
<p>После победы доступны лучшие материалы и броня Hallowed.</p>
<p id="y1212">💡 Совет: подготовься заранее — эти боссы не прощают ошибок.</p>
        </article>
        <article class="boss">
          <h4 id="y1211">🌙 4. Финал — Moon Lord</h4>
          <p>После сражений с культистом и четырьмя небесными пилонами тебя ждёт Moon Lord — вершина сложности и силы.
Это испытание требует лучшей брони, арены и стратегии. Победа даёт Luminite — материал для легендарной брони Solar Flare Armor.
🏆 Совет: запасись зельями и аксессуарами, а главное — терпением. Финал Terraria стоит каждой секунды боя.</p>
        </article>
      </div>

      <figure class="boss-hero">
        <img src="images\moonlord.png" alt="Moon Lord" id="moonlorgimg">
        <figcaption>Moon Lord — финальный вызов.</figcaption>
      </figure>
    </section>

    <section class="topic container reveal" id="moonlord">
      <h2 data-i18n="moonlord_title" class="neon-textM">6. Moon Lord — тактика убийства главного босса</h2>
      <p >Moon Lord — это апогей вашего путешествия, воплощение хаоса и мощи. Он появляется после уничтожения всех четырёх Столпов Небес, и его битва становится проверкой всех умений, собранных на протяжении игры. Его светящийся силуэт прорывает тьму ночи, а лучи смерти и мириады снарядов превращают бой в настоящий хаос. Здесь решают не только сила, но и грамотная подготовка, движение и выдержка. Победа над ним — это вершина, после которой вы сможете назвать себя настоящим героем Terraria.</p>
      <ul>
        <li ><strong id="y121">Подготовка арены:</strong> <span>
Создайте длинную платформу в небе из асфальта или дерева, с редкими разрывами для безопасного уклонения от лучей. Разместите медсестру в домике поблизости и подготовьте несколько телепортов на случай критической ситуации. Не помешают костры и фонари сердца для регенерации. Важно: оставьте место для манёвра — Moon Lord быстро заполняет экран своими атаками.</span></li>
        <li><strong id="y121">Зелья и зелья:</strong>
<ul>
  <li>Перед боем запаситесь "Великие целебные зелья", а также обычными зельями:</li>
  <li>Endurance и Ironskin — для снижения урона;</li>
  <li>Swiftness и Regeneration — для выживания и мобильности;</li>
  <li>Wrath/Rage — для увеличения урона;</li>
  <li>Lifeforce — чтобы поднять максимум здоровья;</li>
  <li>Magic Power или Ammo Reservation — в зависимости от стиля боя.</li>
  <li>Также используйте сердца жизни или медовые ванны поблизости для экстренного восстановления.</li>
</ul></li>
        <li><strong id="y121">Стиль боя:</strong>
<ul>
  <li>🗡️ Melee (ближний бой): опасен, но эффективен. Используйте Solar Flare Armor, Zenith и щиты для отражения атак.</li>
  <li>🔮 Magic: идеально против Moon Lord — заклинания позволяют держать дистанцию, быстро сбивать здоровье и наносить точечный урон.</li>
  <li>🏹 Ranged: Vortex Beater или Phantasm с хорошими стрелами/патронами работают отлично. Главное — постоянное движение и меткость.</li>
  <li>🐉 Summoner: используйте стаю призванных существ (Stardust Dragon, Cell Staff) и сосредоточьтесь на уклонении.</ul></li>

        <li><strong id="y121">Приоритеты целей:</strong>
          <ul>
<li>Уничтожьте глаза на руках, избегая Death Ray.</li>
<li>Затем — глаз на лбу, который стреляет мощным лазером.</li>
<li>После этого откроется сердце (core) — самая уязвимая точка.</li>
<li>Атаки лучше вести по кругу, сохраняя движение. Главное — не стоять на месте, иначе шансов не останется.</ul></li>

        <li><strong id="y121">Резервные жизни:</strong>
Держите под рукой Recall Potion или Magic Mirror, чтобы мгновенно уйти к базе при фатальной ситуации. Если успеете, медсестра может вылечить вас за золото. Также полезно иметь камни восстановления и аксессуары с иммунитетом к отбрасыванию.</li>
      </ul>
      <div class="pro-tips">
        <h4 data-i18n="pro_tips_title" >Про-лайфхаки</h4>
        <ul>
          <li>💡 Перед боем протестируйте своё снаряжение на манекенах или тренировочной арене — особенно важно привыкнуть к скорости передвижения и дальности оружия.</li>
          <li>💡 Используйте аксессуары вроде Ankh Shield, Wings и Celestial Shell — они часто решают исход боя.</li>
          <li>💡 После победы соберите Luminite — редкий материал, необходимый для создания самой сильной брони и инструментов в игре.</li>
        </ul>
      </div>
    </section>

    <section class="topic container reveal" id="tips">
      <h2 data-i18n="tips_title">7. Чек-лист перед боем с финальным боссом</h2>
      <ol>
    <ul class="checklist">
  <li data-i18n="tip1"><strong>Полный инвентарь зелий:</strong> запаситесь минимум 50 <em>Greater Healing Potions</em>, 20 <em>Mana Potions</em>, а также бафами <em>Ironskin</em>, <em>Regeneration</em>, <em>Endurance</em>, <em>Wrath/Rage</em> и <em>Lifeforce</em>.</li>

  <li><strong>Продуманная арена:</strong> создайте длинный <em>skybridge</em> из платформ или асфальта, добавьте костры, фонари сердца и немного разрывов для безопасных уклонений. Не забудьте разместить <em>медсестру</em> поблизости.</li>

  <li ><strong>Оптимальные аксессуары:</strong> установите <em>Wings</em> для полёта, <em>Shield of Cthulhu</em> или <em>Ankh Shield</em> для защиты, а также <em>Celestial Shell</em> или <em>Charm of Myths</em> для ускоренного восстановления здоровья и маны.</li>

  <li ><strong>Экипировка под стиль боя:</strong> выберите броню и оружие, подходящие вашему билду — ближнему, дальнему, магическому или призывному. Убедитесь, что аксессуары reforged на +damage / +defense.</li>

  <li><strong>Запасные планы:</strong> держите под рукой <em>Recall Potion</em> или <em>Magic Mirror</em> для экстренного отхода. Зелья невидимости и исцеления могут спасти жизнь, если бой выйдет из-под контроля.</li>

  <li ><strong>Проверка NPC:</strong> убедитесь, что <em>Медсестра</em>, <em>Торговец</em>, <em>Гоблин-мастер</em> и <em>Dryad</em> находятся в безопасности — они пригодятся во время или после сражения.</li>

  <li ><strong>Настройка артефактов:</strong> активируйте <em>Bewitching Table</em>, <em>Sharpening Station</em> и <em>Ammo Box</em> — это даст временные бонусы к атаке, защите и урону.</li>

  <li ><strong>Запас боеприпасов:</strong> проверьте количество стрел, пуль или магических кристаллов. Используйте бафы вроде <em>Ammo Reservation</em> или <em>Magic Power</em> для повышения эффективности.</li>

  <li ><strong>Свет и декорации:</strong> установите источники света и ориентиры — во время боя хаос и тьма мешают видеть направление атак.</li>

  <li ><strong>Боевой тест:</strong> перед битвой проверьте билд на манекенах — оцените скорость, урон и радиус атак. Лучше потерять минуту на проверку, чем всё сражение на ошибках.</li>
</ul>

      </ol>
    </section>
<!------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------МАГАЗИН-ТОВАРОВ-TERRARIA----------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-->
    <section class="hero" id="hero">
      <div class="hero-inner container">
        <div class="hero-left">
          <h2 id="shopsz">Погрузись в мир пиксельного приключения</h2>
          <p data-i18n="shop_hero_desc">Наш магазин — это ваш личный портал в богатый мир Terraria. Здесь вы найдёте всё необходимое: от простых материалов для первых шагов до легендарных предметов, способных изменить ход любой битвы. Хотите быстрее развиваться, уверенно побеждать врагов или придать своему миру уникальный облик? У нас есть всё для этого! Исследуйте ассортимент и создайте собственный стиль игры, превращая каждое приключение в незабываемую историю.</p>
          <a class="btn" href="#shop" data-i18n="shop_hero_button">За покупками</a>
        </div>
        <div class="hero-right">
          <img src="images/image-shop.png" alt="Скриншот крафта" class="shop-img"/>
        </div>
      </div>
    </section>

    <section class="toc container" id="vvodshop">
      <h2 >Добро пожаловать в лавку чудес Terraria</h2>
      <p >Здесь собраны самые редкие ресурсы, оружие, аксессуары и декоративные предметы, которые помогут вам сделать своё путешествие по пиксельному миру ещё более увлекательным и комфортным. Неважно, отправляетесь ли вы вглубь подземелий, готовитесь к встрече с грозными боссами или хотите украсить свой дом — в нашем Маркетплейсе найдётся всё, чтобы вы чувствовали себя настоящим героем. Погрузитесь в разнообразие товаров и подберите то, что сделает вашу игру по-настоящему уникальной!</p>
    </section>
    <h1 id="shopZ" >Товары</h1>
   <section class="GoShoping container1" id="shop">
<section class="shhop1" >
      <div class="boss-list" >
        


      <article class="cart">
        <img src="images/medmon.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Медная монета</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>39 ₽</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★★☆☆☆</li>
            <li>Особенность: Основная валюта, с которой начинается путь каждого героя.</li>
            <li><button class="open-menu" onclick="openMenu('menu3')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/sermon.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Серебряная монета</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>59 ₽</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★★★☆☆</li>
            <li>Особенность: Более ценная валюта, открывающая доступ к лучшим товарам.</li>
            <li><button class="open-menu" onclick="openMenu('menu4')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/goldmon.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Золотая монета</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>79 ₽</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★★★★☆</li>
            <li>Особенность: Признак успеха и редких трофеев, ценится у всех торговцев</li>
            <li><button class="open-menu" onclick="openMenu('menu5')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/planmon.png" alt="Terrariia" class="cart-img">
        <div class="item-card">
          <h3>Платиновая монета</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>109 ₽ за комплект</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★★★★★</li>
            <li>Особенность: Символ богатства и роскоши, способна купить почти всё.</li>
            <li><button class="open-menu" onclick="openMenu('menu6')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/SEND.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Песок</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>29 ₽</span></li>
            <li>Количество: 9999шт</li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Используется для создания стекла и зелий — подчиняется гравитации.</li>
            <li><button class="open-menu" onclick="openMenu('menu7')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/DIRT.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Земля</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>19 ₽</span></li>
            <li>Количество: 9999шт</li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Основа любого мира — подходит для строительства и озеленения.</li>
            <li><button class="open-menu" onclick="openMenu('menu8')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/STOYNE.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Камень</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>19 ₽</span></li>
            <li>Количество: 9999шт</li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Прочный строительный материал, устойчивый к взрывам и времени.</li>
            <li><button class="open-menu" onclick="openMenu('menu9')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/MANA.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Зелье Маны</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>49 ₽</span></li>
            <li>Количество: 9999шт</li>
            <li>Редкость: ★★★☆☆</li>
            <li>Особенность: Восполняет магическую энергию для заклинаний и волшебных атак.</li>
            <li><button class="open-menu" onclick="openMenu('menu10')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/REGENERATION.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Зелье исцеления</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>49 ₽</span></li>
            <li>Количество: 9999шт</li>
            <li>Редкость: ★★★☆☆</li>
            <li>Особенность: Быстро восстанавливает здоровье в бою — незаменимо против боссов.</li>
            <li><button class="open-menu" onclick="openMenu('menu11')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
        <div class="item-card">
          <h3>Факел</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>29 ₽</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Освещает путь в самых тёмных подземельях.</li>
            <li><button class="open-menu" onclick="openMenu('menu12')">Подробнее</button></li>
          </ul>
        </div>
      </article>

          <article class="cart">
        <img src="images/zelhou.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Зелье возврата</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>49 ₽</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★★★☆☆</li>
            <li>Особенность: Мгновенно возвращает вас домой из любого уголка мира.</li>
            <li><button class="open-menu" onclick="openMenu('menu13')">Подробнее</button></li>
          </ul>
        </div>
      </article>
               <article class="cart">
        <img src="images/stena.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Деревянная стена</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>19 ₽</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Надёжная защита и уют для вашего дома.</li>
            <li><button class="open-menu" onclick="openMenu('menu14')">Подробнее</button></li>
          </ul>
        </div>
      </article>

               <article class="cart">
        <img src="images/verevka.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Веревка</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>19 ₽</span></li>
            <li>Количество: 9999 шт</li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Позволяет безопасно спускаться в глубины мира.</li>
            <li><button class="open-menu" onclick="openMenu('menu15')">Подробнее</button></li>
          </ul>
        </div>
      </article>

               <article class="cart">
        <img src="images/drev.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Древесина</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>29 ₽</span></li>
            <li class="sale">Количество: 9999 шт <span class="sale">2X</span></li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Основной строительный материал, с которого начинается любое приключение.</li>
            <li><button class="open-menu" onclick="openMenu('menu16')">Подробнее</button></li>
          </ul>
        </div>
      </article>

               <article class="cart">
        <img src="images/Strela.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Стрела</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>29 ₽</span></li>
            <li>Количество: 9999 шт <span class="sale">2X</span></li>
            <li>Редкость: ★★☆☆☆</li>
            <li>Особенность: Тихое, быстрое и точное оружие ближнего боя.</li>
            <li><button class="open-menu" onclick="openMenu('menu17')">Подробнее</button></li>
          </ul>
        </div>
      </article>
       <!--        <article class="cart">
        <img src="images/cirkaT.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Кирка Туманности</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>39 ₽</span></li>
            <li>Количество: 1 шт</li>
            <li>Редкость: ★★★★☆</li>
            <li>Особенность: Мистический инструмент, напитанный энергией звёзд.</li>
            <li><button class="open-menu" onclick="openMenu('menu20')">Подробнее</button></li>
          </ul>
        </div>
      </article>

            <article class="cart">
        <img src="images/Group 17.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Легендарный Меч</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>35 ₽</span></li>
            <li>Урон: 42 ед. урона</li>
            <li>Отдача: Средняя</li>
            <li>Скорость атаки: Быстрая</li>
            <li>Редкость: ★★★★☆</li>
            <li>Особенность: Наносит урон огнём</li>
            <li><button class="open-menu" onclick="openMenu('menu1')">Подробнее</button></li>
          </ul>
        </div>
      </article>

      <article class="cart">
        <img src="images/armorsun.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Броня солнечной вспышки</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>49 ₽ за комплект</span></li>
            <li>Защита: 78 ед.</li>
            <li>Уровень защиты: высокий</li>
            <li>Уменьшение получ. урона: 26%</li>
            <li>Редкость: ★★★★★</li>
            <li>Особенность: создаёт солнечный щит</li>
            <li><button class="open-menu" onclick="openMenu('menu2')">Подробнее</button></li>
          </ul>
        </div>
      </article>
      
               <article class="cart">
        <img src="images/.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Броня Туманности</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>49 ₽ За комплект</span></li>
            <li>Количество: польный сет</li>
            <li>Редкость: ★★★★★</li>
            <li>Особенность: Источник космической силы и магической мощи.</li>
            <li><button class="open-menu" onclick="openMenu('menu18')">Подробнее</button></li>
          </ul>
        </div>
      </article>

               <article class="cart">
        <img src="images/.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Кирка Солнечной вспышки</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>49 ₽</span></li>
            <li>Количество: 1 шт</li>
            <li>Редкость: ★★★★★</li>
            <li>Особенность: Могущественный инструмент, сияющий энергией солнца.</li>
            <li><button class="open-menu" onclick="openMenu('menu19')">Подробнее</button></li>
          </ul>
        </div>
      </article>



               <article class="cart">
        <img src="images/.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Бур Солнечной вспышки</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>49 ₽</span></li>
            <li>Количество: 1 шт</li>
            <li>Редкость: ★★★★★</li>
            <li>Особенность: Скорость, мощь и разрушительная энергия в одном инструменте.</li>
            <li><button class="open-menu" onclick="openMenu('menu21')">Подробнее</button></li>
          </ul>
        </div>
      </article>
                     <article class="cart">
        <img src="images/.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Тот самый топор</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>39 ₽</span></li>
            <li>Количество: 1 шт</li>
            <li>Редкость: ★★★★☆</li>
            <li>Особенность: Легендарный инструмент, о котором слагают легенды.</li>
            <li><button class="open-menu" onclick="openMenu('menu22')">Подробнее</button></li>
          </ul>
        </div>
      </article>
                     <article class="cart">
        <img src="images/.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Метательный нож</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>29 ₽</span></li>
            <li>Количество: </li>
            <li>Редкость: ★v☆☆☆</li>
            <li>Особенность: Тихое, быстрое и точное оружие ближнего боя.</li>
            <li><button class="open-menu" onclick="openMenu('menu23')">Подробнее</button></li>
          </ul>
        </div>
      </article>

               <article class="cart">
        <img src="images/.png" alt="Terraria" class="cart-img">
        <div class="item-card">
          <h3>Земля</h3>
          <ul class="item-stats">
            <li class="price">Цена: <span>29 ₽</span></li>
            <li>Количество: </li>
            <li>Редкость: ★☆☆☆☆</li>
            <li>Особенность: Основа любого мира — подходит для строительства и озеленения.</li>
            <li><button class="open-menu" onclick="openMenu('menu')">Подробнее</button></li>
          </ul>
        </div>
      </article>
      -->


</section>
</main>

  <footer class="site-footer">
    <div class="container">
      <p id="footerp" data-i18n="footer_text">© 2025 — Гайд по Terraria — сделано с любовью к пиксельам. Изображения: официальные ресурсы и фан-сайты.</p>
    </div>
  </footer>

  <script src="translator.js"></script>
  <script src="script.js"></script>

  <!-- Модальные окна -->
<div class="overlay" id="menu1">
  <div class="menu">
    <article>
      <h3 id="y121">Легендарный Меч</h3>
      <img src="images/Group 17.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Звёздная Ярость — мощный меч ближнего боя, который при каждом взмахе вызывает падающие с неба звёзды. Идеально подходит для сражений с толпами врагов и боссами, сочетая высокий урон с эффектным визуальным стилем. Отличается редкостью и становится серьёзным подспорьем на среднем и позднем этапах игры.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu1')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu2">
  <div class="menu">
    <article>
      <h3 id="y121">Броня солнечной вспышки</h3>
      <img src="images/armorsun.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Броня солнечной вспышки — высокоэффективная защита, создающая солнечный щит. Отличается высокой редкостью и даёт преимущество в боях с сильными противниками.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu2')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu3">
  <div class="menu">
    <article>
      <h3 id="y121">Медная монета</h3>
      <img src="images/medmon.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Медная монета — первая валюта, с которой начинается путь каждого героя. Её звон сопровождает первые победы, сделки и открытия.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu3')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu4">
  <div class="menu">
    <article>
      <h3 id="y121">Серебряная монета</h3>
      <img src="images/sermon.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Серебряная монета — знак прогресса и мастерства. С ней открываются новые возможности: лучшие зелья, материалы и аксессуары.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu4')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu5">
  <div class="menu">
    <article>
      <h3 id="y121">Золотая монета</h3>
      <img src="images/goldmon.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Золотая монета — валюта истинных искателей приключений. Её ценят торговцы, уважают герои и хранят как символ удачи. С её помощью можно приобрести лучшие предметы и редкие ресурсы, способные изменить ход сражений.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu5')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu6">
  <div class="menu">
    <article>
      <h3 id="y121">Платиновая монета</h3>
      <img src="images/planmon.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Платиновая монета — вершина богатства в мире Terraria. Лишь самые опытные исследователи и хранители сокровищ могут позволить себе держать её в руках.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu6')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu7">
  <div class="menu">
    <article>
      <h3 id="y121">Песок</h3>
      <img src="images/SEND.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Песок кажется простым, но в умелых руках он превращается в источник возможностей. Из него создают стекло, зелья и хитрые ловушки. Он живёт по законам гравитации, что делает его и опасным, и полезным одновременно.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu7')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu8">
  <div class="menu">
    <article>
      <h3 id="y121">Земля</h3>
      <img src="images/DIRT.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Земля — первооснова любого мира. Она мягкая, тёплая и полна возможностей. Её можно превратить в уютный сад, мощную платформу или фундамент для дома. Простая, но незаменимая — с неё начинается каждая история в Terraria.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu8')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu9">
  <div class="menu">
    <article>
      <h3 id="y121">Камень</h3>
      <img src="images/STOYNE.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Камень — сердце подземелий и символ прочности. Он выдерживает взрывы, служит для крафта механизмов и постройки величественных сооружений. Его холодная текстура хранит память о глубинах, где рождались первые герои.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu9')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu10">
  <div class="menu">
    <article>
      <h3 id="y121">Зелье Маны</h3>
      <img src="images/MANA.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Зелье маны — источник силы для магов и волшебников. Оно восполняет энергию заклинаний, позволяя выпускать сгустки магии без остановки. Незаменимо для тех, кто полагается на волшебство в мире, полном чудес и опасностей.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu10')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu11">
  <div class="menu">
    <article>
      <h3 id="y121">Зелье исцеления</h3>
      <img src="images/REGENERATION.png" alt="Terraria" class="cart-img">
      <div class="item-card">
        <p>Зелье исцеления — спасение в отчаянные минуты. Один глоток способен вернуть силы и подарить второе дыхание даже в схватке с сильнейшими врагами. Всегда держи его под рукой — ведь в Terraria каждая секунда может решить исход битвы.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu11')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu12">
  <div class="menu">
    <article>
      <h3 id="y121">Факел</h3>
      <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Факел — твой верный спутник в темноте. Он освещает путь в пещерах, отпугивает монстров и создаёт уют в доме. Без него не обходится ни одно приключение, ведь даже маленький огонёк может разогнать тьму целого мира.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu12')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu13">
  <div class="menu">
    <article>
      <h3 id="y121">Зелье возврата</h3>
      <img src="images/zelhou.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Зелье возврата — одно из самых полезных снадобий для путешественников Terraria. Одним глотком оно переносит вас прямо к точке возрождения, спасая в минуты смертельной опасности. Лёгкий аромат магической пыли и слабое голубое свечение делают его незаменимым спутником исследователей и охотников на боссов.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu13')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu14">
  <div class="menu">
    <article>
      <h3 id="y121">Деревянная стена</h3>
      <img src="images/stena.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Простая, но практичная деревянная стена защищает жилище от назойливых существ и завершает интерьер вашего первого убежища. Её тёплый оттенок и фактура придают постройке естественность, а лёгкость крафта делает её идеальной основой для начинающих строителей Terraria.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu14')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu15">
  <div class="menu">
    <article>
      <h3 id="y121">Верёвка</h3>
      <img src="images/verevka.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Верёвка — верный спутник любого исследователя пещер. Лёгкая, прочная и удобная, она спасает жизнь там, где каждый шаг вниз может стать последним. Свяжите несколько вместе — и откройте себе путь к сокровищам, скрытым в недрах Terraria.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu15')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu16">
  <div class="menu">
    <article>
      <h3 id="y121">Древесина</h3>
      <img src="images/drev.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Древесина — основа Terraria. Из неё создают первые инструменты, дома, мебель и даже оружие. Её запах наполняет воздух после первых ударов топора, а звук падающего дерева всегда напоминает о начале большого путешествия. Без древесины не построишь даже мечты.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu16')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu17">
  <div class="menu">
    <article>
      <h3 id="y121">Стрела</h3>
      <img src="images/Strela.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Простая, но смертоносная — стрела способна решить исход боя с любым врагом. Изготовленная вручную из дерева и камня, она идеально подходит для первых приключений. А с улучшениями превращается в грозу монстров и небесных созданий.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu17')">Закрыть</button>
  </div>
</div>



<div class="overlay" id="menu18">
  <div class="menu">
    <article>
      <h3 id="y121">Броня Туманности</h3>
      <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Полный сет брони Туманности — вершина мастерства мага. Его переливающиеся ткани будто сотканы из самой энергии звёзд. Надев этот доспех, вы чувствуете, как через вас проходит сила древних небесных стихий: разум обостряется, заклинания усиливаются, а сама магия послушно подчиняется вашей воле.Этот сет не просто защищает — он возвышает, превращая мага в воплощение космоса.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu18')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu19">
  <div class="menu">
    <article>
      <h3 id="y121">Кирка Солнечной вспышки</h3>
      <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Кирка Солнечной вспышки создана из чистой солнечной эссенции. Её лезвие оставляет за собой след света, разрубая камни, как бумагу. Каждый удар этой кирки напоминает удар божественного молота, а тепло от неё чувствуется даже в глубинах ада. Символ силы и несгибаемой воли героя.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu19')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu20">
  <div class="menu">
    <article>
      <h3 id="y121">Кирка Туманности</h3>
      <img src="images/cirkaT.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Кирка Туманности создана для тех, кто ищет гармонию между магией и мастерством. Её форма изящна, а удары — точны. Она излучает мягкое фиолетовое сияние, которое кажется живым. С её помощью можно добывать редчайшие руды и вскрывать тайны древних небесных металлов.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu20')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu21">
  <div class="menu">
    <article>
      <h3 id="y121">Бур Солнечной вспышки</h3>
      <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Бур Солнечной вспышки — это воплощение солнечной ярости. Он пронзает камень быстрее, чем можно моргнуть. Искры, летящие при работе, освещают путь даже в самых мрачных глубинах мира. Только истинный герой способен удержать такой инструмент, ведь в его сердце горит само солнце.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu21')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu22">
  <div class="menu">
    <article>
      <h3 id="y121">Тот самый топор</h3>
      <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>«Тот самый топор» — предмет, ставший мифом среди всех исследователей Terraria. Его рубящее лезвие не знает усталости, а древесина падает перед ним с благоговением. Лёгкий, сбалансированный и невероятно мощный, он соединяет в себе силу богов и мастерство кузнеца.Мало кто видел его в действии, но те, кто держал его в руках, никогда не забывали этот звук — звук настоящего совершенства.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu22')">Закрыть</button>
  </div>
</div>

<div class="overlay" id="menu23">
  <div class="menu">
    <article>
      <h3 id="y121">Метательный нож</h3>
      <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Метательный нож — выбор тех, кто предпочитает скорость и ловкость силе. Острые лезвия, сверкающие в лунном свете, позволяют уничтожать врагов с расстояния. Компактное, но смертоносное оружие, достойное опытного воина Terraria.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu23')">Закрыть</button>
  </div>
</div>
<!---
<div class="overlay" id="menu24">
  <div class="menu">
    <article>
      <h3 id="y121">Факел</h3>
      <img src="images/torch.png" alt="Terraria Torch" class="cart-img">
      <div class="item-card">
        <p>Факел — твой верный спутник в темноте. Он освещает путь в пещерах, отпугивает монстров и создаёт уют в доме. Без него не обходится ни одно приключение, ведь даже маленький огонёк может разогнать тьму целого мира.</p>
      </div>
    </article>
    <button class="btn"><a href="oplata.html">Купить</a></button><br>
    <button class="close-btn" onclick="closeMenu('menu25')">Закрыть</button>
  </div>
</div>
-->
  <script>// script.js
(function(){
  // Mobile menu toggle
  const menuBtn = document.querySelector('.mobile-menu');
  const nav = document.querySelector('.top-nav');
  menuBtn && menuBtn.addEventListener('click', ()=>{
    if(nav.style.display === 'flex') nav.style.display = '';
    else nav.style.display = 'flex';
  });

  // Smooth scroll for anchor links
  document.querySelectorAll('a[href^="#"]').forEach(a=>{
    a.addEventListener('click', function(e){
      const target = document.querySelector(this.getAttribute('href'));
      if(target){
        e.preventDefault();
        target.scrollIntoView({behavior:'smooth',block:'start'});
      }
    })
  })

  // Intersection Observer for reveal elements
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(entry=>{
      if(entry.isIntersecting){
        entry.target.classList.add('visible');
      }
    })
  },{threshold:0.12});
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));

  // Tiny image lightbox (delegated)
  document.addEventListener('click', (e)=>{
    const t = e.target;
    if(t.tagName === 'IMG' && t.closest('.boss-hero, .craft-grid, .hero-right')){
      const modal = document.createElement('div');
      modal.style.position='fixed';
      modal.style.inset=0;
      modal.style.display='flex';
      modal.style.alignItems='center';
      modal.style.justifyContent='center';
      modal.style.background='rgba(2,6,10,0.86)';
      modal.style.zIndex=9999;
      const img = document.createElement('img');
      img.src=t.src;
      img.style.maxWidth='92%';
      img.style.maxHeight='92%';
      img.style.borderRadius='10px';
      modal.appendChild(img);
      document.body.appendChild(modal);
      modal.addEventListener('click', ()=>modal.remove());
    }
  });

})();

// Функции для модальных окон
function openMenu(menuId) {
  const el = document.getElementById(menuId);
  if (el) el.style.display = 'flex';
}

function closeMenu(menuId) {
  const el = document.getElementById(menuId);
  if (el) el.style.display = 'none';
}

// Закрытие по клику вне содержимого модалки
document.addEventListener('click', (e) => {
  if (e.target.classList.contains('overlay')) {
    e.target.style.display = 'none';
  }
});</script>
<script>// translator.js
class Translator {
    constructor() {
        this.currentLang = localStorage.getItem('preferred-language') || 'ru';
        this.translations = {
            ru: {
                // Основные элементы
                "page_title": "Подробный гайд — Terraria (прохождение, боссы, крафт)",
                "main_title": "Terraria — Подробный гайд",
                "main_subtitle": "Прохождение, крафт, магазин, и битва с главным боссом",
                "lang_button": "EN",
                "mobile_menu": "☰",
                
                // Навигация
                "nav_shop": "Магазин",
                "nav_start": "Начало",
                "nav_craft": "Крафт",
                "nav_bosses": "Боссы",
                "nav_moonlord": "Moon Lord",
                
                // Герой секция
                "hero_title": "Погрузись в мир пиксельного приключения",
                "hero_description": "Terraria — игра о творчестве, исследовании и сражениях. Здесь мы пройдем путь от первой кирки до финального столкновения с Moon Lord — шагая по биомам, собирая ресурсы и создавая арсенал, способный изменить судьбу мира.",
                "hero_button_start": "Начать читать",
                "hero_button_shop": "Магазин",
                
                // Мир Terraria
                "world_title": "О мире Terraria",
                "world_desc1": "Мир Terraria — живой и постоянно меняющийся. Каждый новый мир генерируется случайно: от расположения биомов до глубины подземелий. Здесь вас ждут джунгли, пустыни, океаны, подземные пещеры и даже подземный ад.",
                "world_desc2": "Исследуйте мир шаг за шагом, создавайте карты и метки, изучайте биомы. Terraria награждает тех, кто ищет приключения — редкие сундуки, ресурсы и события скрыты в самых неожиданных местах.",
                
                // Содержание
                "toc_title": "Содержание",
                "toc_item1": "Начало игры и первое снаряжение",
                "toc_item2": "Исследование мира и ресурсы",
                "toc_item3": "Крафт и важные станции",
                "toc_item4": "Сборки (mage/ranged/melee/summon)",
                "toc_item5": "Боссы по этапам",
                "toc_item6": "Тактика для Moon Lord",
                "toc_item7": "Полезные советы и чек-лист",
                "toc_item8": "Магазин",
                
                // Начало игры
                "start_title": "1. Начало игры — первые шаги",
                "start_desc": "Первые минуты в Terraria — это шаг в бескрайний мир приключений! Начни с простого: собери дерево, чтобы создать свои первые инструменты и построить укрытие. Используй кирку, чтобы добывать руду, и создавай броню для защиты от монстров, выходящих по ночам. Постепенно осваивай крафт, улучшай снаряжение и исследуй подземелья, где тебя ждут сокровища и опасности. Каждый новый день — шанс стать сильнее и построить мир своей мечты!",
                "start_check1": "Собрать 10+ дерева",
                "start_check2": "Создать броню для защиты от монстров",
                "start_check3": "Сделать верстак и факелы",
                "start_check4": "Построить первую простую базу",
                "start_check5": "Пережить первую ночь",
                
                // Исследование
                "explore_title": "2. Исследование и ресурсы",
                "explore_desc1": "Исследование — ключ к успеху. Копайте по горизонтали и вертикали, ищите руды (железо/свинец → серебро/золото → демоническая руда в аду и т.д.). Не забывайте об уникальных биомах: джунгли, подземелье, ада. Каждый зона дарит свои материалы и угрозы.",
                "explore_desc2": "Для начала будет достаточно железа и меди, потом можно переходить к более ценным рудам.",
                "explore_desc3": "Все эти ресурсы находятся в шахтах и необходимы для выживания в Terraria. Также в пещерах можно встретить разные структуры в которых находятся ценные вещи, руды, оружие и броня.",
                
                // Карточки исследования
                "card1_title": "Руды и прогресс",
                "card1_desc": "Сначала: медь/железо (эти руды лежат ближе к поверхности): не особо ценные, но и легко добываемые → промежуточная руда (например вольфрам): лежит уже поглубже, нужен в редких крафтах → золото (особо ценная руда): лежит еще глубже, можно делать золотые монеты для торговли. В Хардмоде — мифрил/орихалк и т. п.",
                "card2_title": "Биомы",
                "biome1": "Лес — спокойное место для начала.",
                "biome2": "Пустыня — жара и опасные враги.",
                "biome3": "Подземелье — мрак и сокровища.",
                "biome4": "Ад (Преисподняя) — лавовые реки и демоны.",
                "biome5": "Джунгли — густая растительность и ловушки.",
                "biome6": "Crimson — искажённые земли зла.",
                "biome7": "Святые земли — сияние и волшебные существа.",
                "card3_title": "Ресурсы для боя",
                "armor_title": "Броня:",
                "armor1": "Для начала подойдет: деревянная, тыквенная или кактусовая броня",
                "armor2": "Для более продвинутых игроков: обсидиановая/ниндзя броня",
                "armor3": "Для самых топовых игроков: Броня солнечной вспышки/Броня мага",
                
                // Крафт
                "craft_title": "3. Крафты в Terraria — путь к выживанию и могуществу",
                "craft_desc1": "Каждый герой в Terraria начинает с простых инструментов и пустыми руками, но именно система крафта превращает его из обычного выжившего в истинного мастера приключений. Первые шаги просты: собери немного древесины, построй верстак и начни создавать базовые инструменты. Верстак станет твоим первым помощником, ведь с его помощью ты сможешь делать двери, факелы, оружие и даже мебель для своего дома.",
                "craft_desc2": "Когда первые предметы готовы, пора задуматься о прогрессе. Найди залежи руды, расплавь её в печи и выкуй себе броню и меч. Каждая новая руда открывает целую ветку рецептов: медь, железо, серебро, золото — и это только начало. Со временем появятся новые станции: наковальни для металлов, алхимические столы для зелий, кузницы для редких материалов из ада.",
                "craft_desc3": "Создание предметов в Terraria — это не просто необходимость, а настоящее творчество. Некоторые вещи можно улучшать, объединяя аксессуары или усиливая их редкими материалами. Например, из обычного когтя можно сделать мощный амулет, а из простого крюка — легендарный «Крюк Грозы». Важно экспериментировать и использовать Справочник Гида — он покажет все возможные рецепты для любого предмета, который окажется у тебя в инвентаре.",
                "craft_tips_title": "Полезные советы для начинающих крафтеров:",
                "craft_tip1": "Собирай разные типы руд и материалов — даже ненужные на первый взгляд вещи могут пригодиться позже.",
                "craft_tip2": "Создавай зелья перед сражениями: даже простое зелье железной кожи может изменить исход боя.",
                "craft_tip3": "Не забывай проверять новые станции — многие предметы доступны только у определённых верстаков.",
                "craft_tip4": "Если видишь редкий биом — исследуй его! Там можно найти уникальные ресурсы для крафта.",
                "craft_tip5": "Храни излишки предметов в сундуках — они могут пригодиться для редких комбинаций.",
                "craft_facts_title": "Интересные факты:",
                "craft_fact1": "В Terraria более 4000 рецептов крафта — от простых факелов до легендарного оружия.",
                "craft_fact2": "Некоторые предметы можно создать только во время определённых событий, например, Кровавой Луны.",
                "craft_fact3": "Магические артефакты часто требуют редких материалов вроде Душ Света или Душ Тьмы.",
                "craft_fact4": "Существуют даже предметы, которые крафтятся исключительно из других скрафченных вещей — цепочка может достигать десятков шагов!",
                "craft_conclusion": "Крафт — это суть прогресса в Terraria. Каждый новый рецепт открывает перед тобой больше возможностей, каждая станция — новые идеи. В какой-то момент ты поймёшь, что весь твой мир — огромная мастерская, где каждая вещь сделана твоими руками. Создавай, экспериментируй и становись сильнее — ведь именно в этом и заключается магия Terraria.",
                
                // Сборки
                "builds_title": "4. Сборки: как собирать персонажа",
                "builds_desc": "В Terraria много стилей игры: melee, ranged, magic, summon. Сконцентрируйтесь на одном — особенно для босса Moon Lord лучше иметь специализацию и сборку, прокачанную до конца.",
                "build_melee": "Melee:",
                "build_melee_desc": "высокая выносливость и брони; мечи с критом.",
                "build_ranged": "Ranged:",
                "build_ranged_desc": "дальний бой, платформы и ракеты/стрельба.",
                "build_magic": "Magic:",
                "build_magic_desc": "способность наносить мощный DPS и управлять пространством.",
                "build_summon": "Summon:",
                "build_summon_desc": "призывать помощников, фокусироваться на прокачке прислужников.",
                
                // Боссы
                "bosses_title": "5. Боссы — этапы прогресса",
                "bosses_desc": "Боссы — вехи прогресса: от King Slime до Moon Lord. Каждый босс открывает новые материалы и станции, необходимые для следующего этапа.",
                "boss1_title": "Pre-Hardmode",
                "boss1_desc": "King Slime, Eye of Cthulhu, Eater of Worlds / Brain of Cthulhu, Skeletron — простые, но требующие подготовки.",
                "boss2_title": "Wall of Flesh — вход в Hardmode",
                "boss2_desc": "Убийство Wall of Flesh открывает Hardmode — появление новых руд и сильных врагов.",
                "boss3_title": "Hardmode и механические боссы",
                "boss3_desc": "The Twins, The Destroyer, Skeletron Prime — механические боссы, дающие доступ к мифрилу/орихалку и др.",
                "boss4_title": "Lunatic Cultist → Celestial Pillars → Moon Lord",
                "boss4_desc": "Это логическая цепочка, завершающаяся призывом Moon Lord — настоящего финального босса.",
                "boss_caption": "Moon Lord — финальный вызов. Совет: подготовьте не только DPS, но и маневренность.",
                
                // Moon Lord
                "moonlord_title": "6. Moon Lord — тактика убийства главного босса",
                "moonlord_desc": "Moon Lord — сложный финальный босс. Основные элементы тактики:",
                "tactic1_title": "Подготовка арены:",
                "tactic1_desc": "длинный \"skybridge\" (мост в небе) из асфальта/платформ с разрывами для уклонения; разместите сундуки и зелья поблизости.",
                "tactic2_title": "Зелья и зелья:",
                "tactic2_desc": "запастись Greater Healing Potions, Endurance/Regeneration, Swiftness; не забудьте Ironskin и Lifeforce при возможности.",
                "tactic3_title": "Стиль боя:",
                "tactic3_desc": "лучники/волшебники обычно идут на Moon Lord (удобно держать дистанцию); призывной билд хорош при наличии танков-прислужников.",
                "tactic4_title": "Приоритеты целей:",
                "tactic4_desc": "сначала уничтожьте глаз на руках, затем глаз в лбу — после этого наносите основной урон сердцу (core) когда оно открыто.",
                "tactic5_title": "Резервные жизни:",
                "tactic5_desc": "запастись резервом бинтов (Panic, Restore), а также NPC — Nurse может лечить в сумбурной ситуации (ремот).",
                "pro_tips_title": "Про-лайфхаки",
                "pro_tip1": "Проверьте ваш бой на манекене/тренировочной арене — особенно стоит потренироваться в уклонении.",
                "pro_tip2": "Используйте аксессуары с иммунитетом к knockback и дополнительной выносливостью.",
                "pro_tip3": "Собирать Luminite после победы — он нужен для топовой экипировки.",
                
                // Советы
                "tips_title": "7. Чек-лист перед боем с финальным боссом",
                "tip1": "Полный инвентарь зелий (50+ healing, 20+ mana)",
                "tip2": "Надёжная арена — skybridge и укрытия",
                "tip3": "Оптимальные аксессуары и броня",
                "tip4": "Запасные планы: телепорт/зелья невидимости/исцеления",
                "tip5": "Проверьте ключевых NPC (Nurse, Merchant) в базе",
                
                // Магазин
                "shop_hero_title": "Погрузись в мир пиксельного приключения",
                "shop_hero_desc": "Наш магазин — это ваш личный портал в богатый мир Terraria. Здесь вы найдёте всё необходимое: от простых материалов для первых шагов до легендарных предметов, способных изменить ход любой битвы. Хотите быстрее развиваться, уверенно побеждать врагов или придать своему миру уникальный облик? У нас есть всё для этого! Исследуйте ассортимент и создайте собственный стиль игры, превращая каждое приключение в незабываемую историю.",
                "shop_hero_button": "За покупками",
                "shop_welcome_title": "Добро пожаловать в лавку чудес Terraria",
                "shop_welcome_desc": "Здесь собраны самые редкие ресурсы, оружие, аксессуары и декоративные предметы, которые помогут вам сделать своё путешествие по пиксельному миру ещё более увлекательным и комфортным. Неважно, отправляетесь ли вы вглубь подземелий, готовитесь к встрече с грозными боссами или хотите украсить свой дом — в нашем Маркетплейсе найдётся всё, чтобы вы чувствовали себя настоящим героем. Погрузитесь в разнообразие товаров и подберите то, что сделает вашу игру по-настоящему уникальной!",
                "shop_products_title": "Товары",
                
                // Товары
                "product1_name": "Легендарный Меч",
                "product1_price": "Цена:",
                "product1_damage": "Урон: 42 ед. урона",
                "product1_knockback": "Отдача: Средняя",
                "product1_speed": "Скорость атаки: Быстрая",
                "product1_rarity": "Редкость: ★★★★☆",
                "product1_special": "Особенность: Наносит урон огнём",
                "product1_full_desc": "Звёздная Ярость — мощный меч ближнего боя, который при каждом взмахе вызывает падающие с неба звёзды. Идеально подходит для сражений с толпами врагов и боссами, сочетая высокий урон с эффектным визуальным стилем. Отличается редкостью и становится серьёзным подспорьем на среднем и позднем этапах игры.",
                
                "product2_name": "Броня солнечной вспышки",
                "product2_price": "Цена:",
                "product2_defense": "Защита: 78 ед.",
                "product2_level": "Уровень защиты: высокий",
                "product2_reduction": "Уменьшение получ. урона: 26%",
                "product2_rarity": "Редкость: ★★★★★",
                "product2_special": "Особенность: создаёт солнечный щит",
                "product2_full_desc": "Броня Солнечной Вспышки — легендарный комплект ближнего боя, созданный из самой энергии солнца. Обладает невероятной защитой и способностью отражать урон, превращая владельца в живое воплощение света и мощи. При активации её силы вокруг героя возникает ослепительная аура, способная уничтожать врагов на подлёте. Эта броня — вершина мастерства террарийских кузнецов и надёжный щит в сражениях против самых сильных боссов.",
                
                // Кнопки
                "details_button": "Подробнее",
                "buy_button": "Купить",
                "close_button": "Закрыть",
                
                // Футер
                "footer_text": "© 2025 — Гайд по Terraria — сделано с любовью к пиксельам. Изображения: официальные ресурсы и фан-сайты."
            },
            en: {
                // Основные элементы
                "page_title": "Detailed Guide — Terraria (walkthrough, bosses, crafting)",
                "main_title": "Terraria — Detailed Guide",
                "main_subtitle": "Walkthrough, crafting, shop, and final boss battle",
                "lang_button": "RU",
                "mobile_menu": "☰",
                
                // Навигация
                "nav_shop": "Shop",
                "nav_start": "Start",
                "nav_craft": "Crafting",
                "nav_bosses": "Bosses",
                "nav_moonlord": "Moon Lord",
                
                // Герой секция
                "hero_title": "Dive into the world of pixel adventure",
                "hero_description": "Terraria is a game about creativity, exploration, and combat. Here we'll journey from the first pickaxe to the final confrontation with Moon Lord — traversing biomes, gathering resources, and creating an arsenal capable of changing the world's fate.",
                "hero_button_start": "Start Reading",
                "hero_button_shop": "Shop",
                
                // Мир Terraria
                "world_title": "About Terraria World",
                "world_desc1": "Terraria's world is alive and constantly changing. Each new world is randomly generated: from biome placement to dungeon depths. Here you'll find jungles, deserts, oceans, underground caves, and even the underworld.",
                "world_desc2": "Explore the world step by step, create maps and markers, study biomes. Terraria rewards those who seek adventure — rare chests, resources, and events are hidden in the most unexpected places.",
                
                // Содержание
                "toc_title": "Table of Contents",
                "toc_item1": "Game start and first equipment",
                "toc_item2": "World exploration and resources",
                "toc_item3": "Crafting and important stations",
                "toc_item4": "Builds (mage/ranged/melee/summon)",
                "toc_item5": "Bosses by stages",
                "toc_item6": "Moon Lord tactics",
                "toc_item7": "Useful tips and checklist",
                "toc_item8": "Shop",
                
                // Начало игры
                "start_title": "1. Game Start — First Steps",
                "start_desc": "The first minutes in Terraria are a step into a boundless world of adventure! Start simple: gather wood to create your first tools and build shelter. Use the pickaxe to mine ore, and create armor to protect against monsters that come out at night. Gradually master crafting, improve equipment, and explore dungeons where treasures and dangers await. Each new day is a chance to become stronger and build the world of your dreams!",
                "start_check1": "Gather 10+ wood",
                "start_check2": "Create armor for monster protection",
                "start_check3": "Make workbench and torches",
                "start_check4": "Build first simple base",
                "start_check5": "Survive the first night",
                
                // Исследование
                "explore_title": "2. Exploration and Resources",
                "explore_desc1": "Exploration is key to success. Dig horizontally and vertically, look for ores (iron/lead → silver/gold → demonite ore in hell, etc.). Don't forget about unique biomes: jungle, dungeon, underworld. Each zone offers its own materials and threats.",
                "explore_desc2": "For starters, iron and copper will be enough, then you can move to more valuable ores.",
                "explore_desc3": "All these resources are found in mines and are necessary for survival in Terraria. Also in caves you can find various structures containing valuable items, ores, weapons and armor.",
                
                // Карточки исследования
                "card1_title": "Ores and Progress",
                "card1_desc": "First: copper/iron (these ores are closer to surface): not very valuable but easily mined → intermediate ore (like tungsten): deeper, needed for rare crafts → gold (especially valuable ore): even deeper, can make gold coins for trading. In Hardmode — mythril/orichalcum etc.",
                "card2_title": "Biomes",
                "biome1": "Forest — peaceful place to start.",
                "biome2": "Desert — heat and dangerous enemies.",
                "biome3": "Dungeon — darkness and treasures.",
                "biome4": "Hell (Underworld) — lava rivers and demons.",
                "biome5": "Jungle — dense vegetation and traps.",
                "biome6": "Crimson — corrupted evil lands.",
                "biome7": "Hallow — radiance and magical creatures.",
                "card3_title": "Combat Resources",
                "armor_title": "Armor:",
                "armor1": "For start: wooden, pumpkin or cactus armor",
                "armor2": "For more advanced players: obsidian/ninja armor",
                "armor3": "For top players: Solar Flare Armor/Mage Armor",
                
                // Крафт
                "craft_title": "3. Terraria Crafting — Path to Survival and Power",
                "craft_desc1": "Every hero in Terraria starts with simple tools and empty hands, but it's the crafting system that turns them from an ordinary survivor into a true adventure master. First steps are simple: gather some wood, build a workbench and start creating basic tools. The workbench will be your first helper, as with it you can make doors, torches, weapons, and even furniture for your home.",
                "craft_desc2": "When the first items are ready, it's time to think about progress. Find ore deposits, smelt them in a furnace, and forge yourself armor and a sword. Each new ore opens a whole branch of recipes: copper, iron, silver, gold — and that's just the beginning. Over time, new stations will appear: anvils for metals, alchemy tables for potions, forges for rare materials from hell.",
                "craft_desc3": "Creating items in Terraria is not just a necessity, but true creativity. Some things can be improved by combining accessories or enhancing them with rare materials. For example, from an ordinary claw you can make a powerful amulet, and from a simple hook — the legendary 'Thunder Hook'. It's important to experiment and use the Guide's help — he will show all possible recipes for any item in your inventory.",
                "craft_tips_title": "Useful Tips for Beginner Crafters:",
                "craft_tip1": "Collect different types of ores and materials — even things that seem unnecessary at first may be useful later.",
                "craft_tip2": "Create potions before battles: even a simple Ironskin potion can change the outcome of a fight.",
                "craft_tip3": "Don't forget to check new stations — many items are only available at specific workbenches.",
                "craft_tip4": "If you see a rare biome — explore it! You can find unique resources for crafting there.",
                "craft_tip5": "Store excess items in chests — they may be useful for rare combinations.",
                "craft_facts_title": "Interesting Facts:",
                "craft_fact1": "Terraria has over 4000 crafting recipes — from simple torches to legendary weapons.",
                "craft_fact2": "Some items can only be created during certain events, like Blood Moon.",
                "craft_fact3": "Magic artifacts often require rare materials like Souls of Light or Souls of Night.",
                "craft_fact4": "There are even items that are crafted exclusively from other crafted things — the chain can reach dozens of steps!",
                "craft_conclusion": "Crafting is the essence of progress in Terraria. Each new recipe opens more possibilities before you, each station — new ideas. At some point you'll understand that your entire world is a huge workshop where every thing is made by your hands. Create, experiment and become stronger — because this is exactly the magic of Terraria.",
                
                // Сборки
                "builds_title": "4. Builds: How to Build Your Character",
                "builds_desc": "Terraria has many playstyles: melee, ranged, magic, summon. Focus on one — especially for Moon Lord boss it's better to have specialization and a build upgraded to the end.",
                "build_melee": "Melee:",
                "build_melee_desc": "high endurance and armor; swords with crit.",
                "build_ranged": "Ranged:",
                "build_ranged_desc": "long-range combat, platforms and rockets/shooting.",
                "build_magic": "Magic:",
                "build_magic_desc": "ability to deal powerful DPS and control space.",
                "build_summon": "Summon:",
                "build_summon_desc": "summon helpers, focus on minion upgrades.",
                
                // Боссы
                "bosses_title": "5. Bosses — Progress Stages",
                "bosses_desc": "Bosses are progress milestones: from King Slime to Moon Lord. Each boss opens new materials and stations necessary for the next stage.",
                "boss1_title": "Pre-Hardmode",
                "boss1_desc": "King Slime, Eye of Cthulhu, Eater of Worlds / Brain of Cthulhu, Skeletron — simple but requiring preparation.",
                "boss2_title": "Wall of Flesh — Hardmode Entry",
                "boss2_desc": "Killing Wall of Flesh opens Hardmode — appearance of new ores and stronger enemies.",
                "boss3_title": "Hardmode and Mechanical Bosses",
                "boss3_desc": "The Twins, The Destroyer, Skeletron Prime — mechanical bosses giving access to mythril/orichalcum etc.",
                "boss4_title": "Lunatic Cultist → Celestial Pillars → Moon Lord",
                "boss4_desc": "This is the logical chain ending with summoning Moon Lord — the true final boss.",
                "boss_caption": "Moon Lord — the final challenge. Advice: prepare not only DPS but also maneuverability.",
                
                // Moon Lord
                "moonlord_title": "6. Moon Lord — Tactics for Defeating the Main Boss",
                "moonlord_desc": "Moon Lord is a difficult final boss. Main tactical elements:",
                "tactic1_title": "Arena Preparation:",
                "tactic1_desc": "long \"skybridge\" (bridge in the sky) from asphalt/platforms with gaps for dodging; place chests and potions nearby.",
                "tactic2_title": "Potions and Items:",
                "tactic2_desc": "stock up on Greater Healing Potions, Endurance/Regeneration, Swiftness; don't forget Ironskin and Lifeforce when possible.",
                "tactic3_title": "Combat Style:",
                "tactic3_desc": "archers/mages usually go for Moon Lord (convenient to keep distance); summon build is good with tank minions.",
                "tactic4_title": "Target Priorities:",
                "tactic4_desc": "first destroy the eye on hands, then the eye on forehead — after that deal main damage to heart (core) when it's open.",
                "tactic5_title": "Backup Lives:",
                "tactic5_desc": "stock up on backup accessories (Panic, Restore), also NPC — Nurse can heal in chaotic situations (remote).",
                "pro_tips_title": "Pro Lifehacks",
                "pro_tip1": "Test your fight on dummy/training arena — especially practice dodging.",
                "pro_tip2": "Use accessories with knockback immunity and additional endurance.",
                "pro_tip3": "Collect Luminite after victory — it's needed for top equipment.",
                
                // Советы
                "tips_title": "7. Checklist Before Final Boss Fight",
                "tip1": "Full inventory of potions (50+ healing, 20+ mana)",
                "tip2": "Reliable arena — skybridge and shelters",
                "tip3": "Optimal accessories and armor",
                "tip4": "Backup plans: teleport/invisibility/healing potions",
                "tip5": "Check key NPCs (Nurse, Merchant) at base",
                
                // Магазин
                "shop_hero_title": "Dive into the world of pixel adventure",
                "shop_hero_desc": "Our shop is your personal portal to the rich world of Terraria. Here you'll find everything you need: from simple materials for first steps to legendary items capable of changing the course of any battle. Want to develop faster, confidently defeat enemies, or give your world a unique look? We have everything for this! Explore the assortment and create your own playstyle, turning every adventure into an unforgettable story.",
                "shop_hero_button": "Go Shopping",
                "shop_welcome_title": "Welcome to Terraria Wonder Shop",
                "shop_welcome_desc": "Here are collected the rarest resources, weapons, accessories and decorative items that will help make your journey through the pixel world even more exciting and comfortable. Whether you're heading deep into dungeons, preparing to meet formidable bosses, or want to decorate your home — our Marketplace has everything to make you feel like a true hero. Immerse yourself in the variety of goods and find what will make your game truly unique!",
                "shop_products_title": "Products",
                
                // Товары
                "product1_name": "Legendary Sword",
                "product1_price": "Price:",
                "product1_damage": "Damage: 42 damage",
                "product1_knockback": "Knockback: Medium",
                "product1_speed": "Attack speed: Fast",
                "product1_rarity": "Rarity: ★★★★☆",
                "product1_special": "Special: Deals fire damage",
                "product1_full_desc": "Star Wrath — a powerful melee sword that calls falling stars with every swing. Perfect for battles with crowds of enemies and bosses, combining high damage with spectacular visual style. Distinguished by rarity and becomes a serious aid in middle and late game stages.",
                
                "product2_name": "Solar Flare Armor",
                "product2_price": "Price:",
                "product2_defense": "Defense: 78 pts",
                "product2_level": "Protection level: high",
                "product2_reduction": "Damage reduction: 26%",
                "product2_rarity": "Rarity: ★★★★★",
                "product2_special": "Special: creates solar shield",
                "product2_full_desc": "Solar Flare Armor — a legendary melee set created from the very energy of the sun. Possesses incredible protection and ability to reflect damage, turning the owner into a living embodiment of light and power. When its power is activated, a dazzling aura appears around the hero, capable of destroying enemies on approach. This armor is the pinnacle of Terrarian blacksmithing mastery and a reliable shield in battles against the strongest bosses.",
                
                // Кнопки
                "details_button": "Details",
                "buy_button": "Buy",
                "close_button": "Close",
                
                // Футер
                "footer_text": "© 2025 — Terraria Guide — made with love for pixels. Images: official resources and fan sites."
            }
        };
        
        this.init();
    }

    init() {
        this.loadLanguage();
        this.setupEventListeners();
    }

    getSavedLanguage() {
        return localStorage.getItem('preferred-language');
    }

    saveLanguage(lang) {
        localStorage.setItem('preferred-language', lang);
    }

    loadLanguage() {
        this.translatePage(this.currentLang);
        this.updateLanguageButton();
    }

    setupEventListeners() {
        const langToggle = document.getElementById('lang-toggle');
        if (langToggle) {
            langToggle.addEventListener('click', () => {
                this.toggleLanguage();
            });
        }
    }

    toggleLanguage() {
        this.currentLang = this.currentLang === 'ru' ? 'en' : 'ru';
        this.translatePage(this.currentLang);
        this.updateLanguageButton();
        this.saveLanguage(this.currentLang);
    }

    updateLanguageButton() {
        const langToggle = document.getElementById('lang-toggle');
        if (langToggle) {
            const buttonText = this.currentLang === 'ru' ? 'EN' : 'RU';
            langToggle.textContent = buttonText;
        }
    }

    translatePage(lang) {
        const elements = document.querySelectorAll('[data-i18n]');

        elements.forEach(element => {
            const key = element.getAttribute('data-i18n');
            if (this.translations[lang] && this.translations[lang][key]) {
                if (element.tagName === 'INPUT' || element.tagName === 'TEXTAREA') {
                    element.placeholder = this.translations[lang][key];
                } else if (element.tagName === 'IMG') {
                    element.alt = this.translations[lang][key];
                } else {
                    element.textContent = this.translations[lang][key];
                }
            }
        });

        // Обновляем атрибут lang у html элемента
        document.documentElement.lang = lang;
        // Обновляем title страницы
        const title = this.translations[lang] && this.translations[lang]["page_title"];
        if (title) {
            document.title = title;
        }
    }
}

// Инициализация переводчика когда DOM загружен
document.addEventListener('DOMContentLoaded', () => {
    window.translator = new Translator();
});</script>
</body>
</html>
