<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BMW M5 E39 - Легенда на колёсах</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background-color: #000000;
            color: #ffffff;
            line-height: 1.6;
        }

        /* ШАПКА */
        header {
            background: linear-gradient(rgba(0,0,0,0.9), rgba(0,0,0,0.7)), 
                        url('https://avatars.mds.yandex.net/get-altay/223006/2a00000161e6b5c8a2b6c7e8a9f8c8f8a5d8/orig') no-repeat center center;
            background-size: cover;
            height: 80vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            border-bottom: 5px solid #cc0000;
        }

        .header-overlay {
            background-color: rgba(0, 0, 0, 0.7);
            padding: 40px;
            border-radius: 10px;
        }

        h1 {
            font-size: 4rem;
            color: #cc0000;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 20px;
            text-shadow: 0 0 10px rgba(204, 0, 0, 0.5);
        }

        .subtitle {
            font-size: 1.5rem;
            color: #ffffff;
            margin-bottom: 30px;
        }

        /* НАВИГАЦИЯ */
        nav {
            background-color: #1a1a1a;
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 2px solid #cc0000;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        nav a {
            color: #ffffff;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1rem;
            padding: 10px 20px;
            border-radius: 5px;
            transition: all 0.3s ease;
            text-transform: uppercase;
        }

        nav a:hover {
            background-color: #cc0000;
            color: #000000;
        }

        /* ОСНОВНОЙ КОНТЕНТ */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        section {
            margin-bottom: 60px;
            background-color: #111111;
            padding: 30px;
            border-radius: 10px;
            border-left: 5px solid #cc0000;
            box-shadow: 0 5px 15px rgba(204, 0, 0, 0.1);
        }

        h2 {
            color: #cc0000;
            font-size: 2.5rem;
            margin-bottom: 25px;
            padding-bottom: 10px;
            border-bottom: 2px solid #333;
        }

        h3 {
            color: #cc0000;
            font-size: 1.8rem;
            margin: 25px 0 15px;
        }

        p {
            font-size: 1.1rem;
            margin-bottom: 20px;
            color: #dddddd;
        }

        ul {
            margin-left: 20px;
            margin-bottom: 20px;
        }

        li {
            margin-bottom: 10px;
            color: #dddddd;
        }

        strong {
            color: #cc0000;
        }

        /* ГАЛЕРЕЯ */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .photo-item {
            background-color: #1a1a1a;
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            transition: transform 0.3s ease;
            border: 1px solid #333;
        }

        .photo-item:hover {
            transform: translateY(-5px);
            border-color: #cc0000;
        }

        .photo-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 5px;
            margin-bottom: 15px;
            border: 2px solid #333;
        }

        .photo-caption {
            color: #ffffff;
            font-style: italic;
        }

        /* СПЕЦИФИКАЦИИ */
        .specs-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .spec-card {
            background-color: #1a1a1a;
            padding: 20px;
            border-radius: 8px;
            border-top: 3px solid #cc0000;
        }

        .spec-title {
            color: #cc0000;
            font-weight: bold;
            margin-bottom: 10px;
            font-size: 1.2rem;
        }

        /* ЦИТАТА */
        .quote {
            background-color: #1a1a1a;
            padding: 30px;
            border-left: 5px solid #cc0000;
            margin: 40px 0;
            font-style: italic;
            font-size: 1.2rem;
            color: #ffffff;
            border-radius: 5px;
        }

        /* ПОДВАЛ */
        footer {
            background-color: #000000;
            padding: 40px 20px;
            text-align: center;
            border-top: 5px solid #cc0000;
            margin-top: 50px;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }

        .bmw-logo {
            font-size: 2.5rem;
            color: #cc0000;
            font-weight: bold;
            letter-spacing: 5px;
            margin-bottom: 20px;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 20px 0;
            flex-wrap: wrap;
        }

        .footer-links a {
            color: #cc0000;
            text-decoration: none;
            padding: 8px 15px;
            border: 1px solid #cc0000;
            border-radius: 5px;
            transition: all 0.3s ease;
        }

        .footer-links a:hover {
            background-color: #cc0000;
            color: #000000;
        }

        .copyright {
            color: #666;
            margin-top: 30px;
            font-size: 0.9rem;
        }

        /* АДАПТИВНОСТЬ */
        @media (max-width: 768px) {
            h1 {
                font-size: 2.5rem;
            }
            
            .subtitle {
                font-size: 1.2rem;
            }
            
            nav a {
                padding: 8px 12px;
                font-size: 0.9rem;
            }
            
            .gallery {
                grid-template-columns: 1fr;
            }
            
            section {
                padding: 20px;
            }
        }

        /* АНИМАЦИИ */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        section {
            animation: fadeIn 0.8s ease-out;
        }
    </style>
</head>
<body>
    <!-- ШАПКА -->
    <header>
        <div class="header-overlay">
            <h1>BMW M5 E39</h1>
            <p class="subtitle">Самая любимая моя марка - BMW M5 E39</p>
            <p>Легенда немецкого автопрома • Идеальное сочетание мощности и элегантности</p>
        </div>
    </header>

    <!-- НАВИГАЦИЯ -->
    <nav>
        <div class="nav-container">
            <a href="#about">Что такое BMW</a>
            <a href="#m5e39">M5 E39</a>
            <a href="#engine">Двигатель</a>
            <a href="#specs">Характеристики</a>
            <a href="#gallery">Галерея</a>
            <a href="#history">История</a>
        </div>
    </nav>

    <!-- ОСНОВНОЙ КОНТЕНТ -->
    <div class="container">
        <!-- Что такое BMW -->
        <section id="about">
            <h2>Что такое BMW?</h2>
            <p><strong>BMW (Bayerische Motoren Werke AG)</strong> — немецкий производитель автомобилей, мотоциклов, двигателей и велосипедов, основанный в 1916 году. Название переводится как "Баварские моторные заводы".</p>
            
            <p>BMW славится своим девизом <strong>"Freude am Fahren"</strong> ("С удовольствием за рулём") и известна производством автомобилей с отличной управляемостью, инновационными технологиями и узнаваемым дизайном.</p>
            
            <p>Компания является символом немецкого качества, инженерного совершенства и спортивных достижений. Автомобили BMW сочетают в себе роскошь, производительность и передовые технологии.</p>
            
            <h3>Особенности BMW:</h3>
            <ul>
                <li><strong>Задний привод</strong> (в большинстве моделей) для лучшей управляемости</li>
                <li><strong>Идеальная развесовка 50:50</strong> между передней и задней осями</li>
                <li><strong>Мощные рядные 6-цилиндровые двигатели</strong></li>
                <li><strong>Агрессивный и элегантный дизайн</strong> с узнаваемой решёткой радиатора</li>
                <li><strong>Высококачественные материалы</strong> в отделке салона</li>
            </ul>
        </section>

        <!-- BMW M5 E39 -->
        <section id="m5e39">
            <h2>BMW M5 E39 - Моя любимая модель</h2>
            <p>BMW M5 E39 (производство: 1998-2003) — это четвёртое поколение легендарного спортивного седана, которое многие считают <strong>лучшим M5 всех времён</strong>.</p>
            
            <div class="quote">
                "E39 M5 — это не просто автомобиль. Это произведение инженерного искусства, которое до сих пор вызывает восхищение даже у современных суперкаров."
            </div>
            
            <h3>Почему именно E39?</h3>
            <ul>
                <li><strong>Идеальные пропорции:</strong> Сдержанный, но агрессивный дизайн</li>
                <li><strong>Великолепная управляемость:</strong> Чувство полного контроля на любой скорости</li>
                <li><strong>Качество сборки:</strong> Немецкая надёжность и внимание к деталям</li>
                <li><strong>Комфорт:</strong> Роскошный салон с отделкой из кожи и дерева</li>
                <li><strong>Скрытность:</strong> Внешне почти не отличим от обычной "пятёрки"</li>
            </ul>
        </section>

        <!-- Двигатель -->
        <section id="engine">
            <h2>Сердце зверя: Двигатель S62B50</h2>
            
            <div class="specs-grid">
                <div class="spec-card">
                    <div class="spec-title">Тип двигателя</div>
                    <p>V8, 90°, атмосферный</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Объём</div>
                    <p>4941 см³ (5.0 литра)</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Мощность</div>
                    <p>400 л.с. при 6600 об/мин</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Крутящий момент</div>
                    <p>500 Н·м при 3800 об/мин</p>
                </div>
            </div>
            
            <h3>Особенности двигателя:</h3>
            <ul>
                <li><strong>Двойной VANOS:</strong> Система изменения фаз газораспределения на впуске и выпуске</li>
                <li><strong>Индивидуовые дроссельные заслонки:</strong> По одной на каждый цилиндр для мгновенного отклика</li>
                <li><strong>Алюминиевый блок цилиндров:</strong> Снижение веса</li>
                <li><strong>Кованые поршни и шатуны:</strong> Повышенная надёжность</li>
                <li><strong>Система смазки с сухим картером:</strong> Для работы в экстремальных условиях</li>
            </ul>
            
            <p>Этот двигатель был первым атмосферным V8 от BMW M GmbH и установил новые стандарты для спортивных седанов.</p>
        </section>

        <!-- Галерея -->
        <section id="gallery">
            <h2>Галерея BMW M5 E39</h2>
            <p>Вставьте сюда ссылки на фотографии из Яндекса (рекомендуемый размер: 600x300 пикселей)</p>
            
            <div class="gallery">
                <div class="photo-item">
                    <img src="https://avatars.mds.yandex.net/get-autoru-vos/2056781/eb7bae8c7615c11793852b65a1ddb7c7/1200x900" alt="BMW M5 E39 вид спереди">
                    <p class="photo-caption">Вид спереди - агрессивный и сдержанный</p>
                </div>
                <div class="photo-item">
                    <img src="https://avatars.mds.yandex.net/get-autoru-vos/2058600/77e22b34f40714b75ffce3dbdbb639fd/1200x900" alt="BMW M5 E39 двигатель">
                    <p class="photo-caption">Двигатель S62B50 - 400 лошадиных сил</p>
                </div>
                <div class="photo-item">
                    <img src="https://a.d-cd.net/870e7b8s-960.jpg" alt="BMW M5 E39 салон">
                    <p class="photo-caption">Роскошный салон с кожаной отделкой</p>
                </div>
                
                <!-- ФОТО 4: Вставьте ссылку из Яндекса -->
                <div class="photo-item">
                    <img src="https://a.d-cd.net/3a9656u-1920.jpg" alt="BMW M5 E39 вид сбоку">
                    <p class="photo-caption">Идеальные пропорции кузова</p>
                </div>
        </section>

        <!-- Характеристики -->
        <section id="specs">
            <h2>Технические характеристики</h2>
            
            <div class="specs-grid">
                <div class="spec-card">
                    <div class="spec-title">Разгон 0-100 км/ч</div>
                    <p>5.3 секунды</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Максимальная скорость</div>
                    <p>250 км/ч (ограничено электроникой)<br>Фактически: 280+ км/ч</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Трансмиссия</div>
                    <p>6-ступенчатая механическая КПП Getrag 420G</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Привод</div>
                    <p>Задний (RWD)</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Тормоза</div>
                    <p>Вентилируемые диски 345мм спереди, 328мм сзади</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Вес</div>
                    <p>1795 кг</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Подвеска</div>
                    <p>Независимая, с электронным управлением EDC</p>
                </div>
                <div class="spec-card">
                    <div class="spec-title">Диски</div>
                    <p>18" легкосплавные, стиль M</p>
                </div>
            </div>
        </section>

        <!-- История -->
        <section id="history">
            <h2>История и наследие</h2>
            <p>BMW M5 E39 был представлен в 1998 году на автосалоне в Женеве и произвёл революцию в классе спортивных седанов.</p>
            
            <h3>Инновации E39 M5:</h3>
            <ul>
                <li><strong>Первое поколение M5 с двигателем V8</strong></li>
                <li><strong>Первое M5 с электронной системой стабилизации DSC</strong></li>
                <li><strong>Первое M5 с навигационной системой</strong> (опционально)</li>
                <li><strong>Первое M5 с ксеноновыми фарами</strong></li>
                <li><strong>Система M Track Mode</strong> - предшественник современных систем стабилизации</li>
            </ul>
            
            <h3>Наследие:</h3>
            <p>E39 M5 установил стандарт, по которому до сих пор оценивают все спортивные седаны. Его считают последним "аналоговым" M5 - с гидроусилителем руля, механической КПП и атмосферным двигателем.</p>
            
            <p>Сегодня хорошо сохранившиеся экземпляры E39 M5 являются объектом охоты коллекционеров и продолжают расти в цене.</p>
        </section>
    </div>

    <!-- ПОДВАЛ -->
    <footer>
        <div class="footer-content">
            <div class="bmw-logo">BMW M5</div>
            <p>Самый совершенный спортивный седан своего времени</p>
            
            <div class="footer-links">
                <a href="#about">О BMW</a>
                <a href="#m5e39">M5 E39</a>
                <a href="#gallery">Фотогалерея</a>
                <a href="#specs">Характеристики</a>
            </div>
            
            <div class="quote" style="margin: 30px auto; max-width: 800px;">
                "E39 M5 - это не просто автомобиль. Это эталон, который доказал, что практичный семейный седан может быть экзотическим суперкаром."
            </div>
            
            <div class="copyright">
                © 2023 BMW M5 E39 Tribute Site | Любимая марка автомобиля | Черно-красный дизайн
            </div>
        </div>
    </footer>

    <script>
        // Плавная прокрутка для навигации
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Добавление класса активному разделу при прокрутке
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section');
            const navLinks = document.querySelectorAll('nav a');
            
            let current = '';
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                if(pageYOffset >= (sectionTop - 100)) {
                    current = section.getAttribute('id');
                }
            });
            
            navLinks.forEach(link => {
                link.classList.remove('active');
                if(link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
