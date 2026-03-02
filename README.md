<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Формат — Мебель по вашим размерам</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;900&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            overflow-x: hidden;
        }

        .card-perspective {
            perspective: 1500px;
        }

        .card-inner {
            width: 380px;
            height: 220px;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            cursor: pointer;
        }

        @media (max-width: 400px) {
            .card-inner {
                width: 320px;
                height: 190px;
            }
        }

        .card-inner.is-flipped {
            transform: rotateY(180deg);
        }

        .card-face {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            border-radius: 16px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .card-front {
            background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
            color: white;
            border: 1px solid rgba(255,255,255,0.1);
        }

        .card-back {
            background: white;
            color: #1a1a1a;
            transform: rotateY(180deg);
            padding: 24px;
            border: 1px solid #e5e7eb;
        }

        /* Анимированный логотип */
        .logo-symbol {
            width: 50px;
            height: 50px;
            border: 2px solid #d4af37;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            font-size: 24px;
            position: relative;
            transition: all 0.3s ease;
        }

        .card-inner:hover .logo-symbol {
            box-shadow: 0 0 15px rgba(212, 175, 55, 0.5);
            transform: scale(1.05);
        }

        /* Эффект блика */
        .card-face::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.03), transparent);
            transform: rotate(45deg);
            transition: 0.5s;
            pointer-events: none;
        }

        .card-inner:hover .card-face::after {
            left: 100%;
        }

        #qrcode img {
            margin: 0 auto;
            border: 3px solid white;
        }

        .toast {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0,0,0,0.8);
            backdrop-filter: blur(8px);
            color: white;
            padding: 12px 24px;
            border-radius: 30px;
            opacity: 0;
            transition: all 0.3s ease;
            pointer-events: none;
            z-index: 100;
            font-size: 14px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        .interactive-btn {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .interactive-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center p-6 select-none">

    <div class="text-center mb-10 space-y-2">
        <h1 class="text-3xl font-black text-gray-900 tracking-tight">Салон мебели «Формат»</h1>
        <p class="text-gray-500 font-medium">Подвигайте мышью или коснитесь визитки</p>
    </div>

    <!-- Интерактивный контейнер -->
    <div class="card-perspective" id="scene">
        <div id="card" class="card-inner" onclick="this.classList.toggle('is-flipped')">
            
            <!-- Лицевая сторона -->
            <div class="card-face card-front items-center justify-center relative">
                <!-- Декоративный элемент -->
                <div class="absolute top-0 right-0 p-4 opacity-20">
                    <svg width="60" height="60" viewBox="0 0 100 100"><path d="M10 10H90V90H10z" fill="none" stroke="white" stroke-width="1"/></svg>
                </div>
                
                <div class="logo-symbol text-yellow-500">Ф</div>
                <h2 class="text-4xl font-black tracking-[0.3em] uppercase mt-2">Формат</h2>
                <div class="w-16 h-1 bg-yellow-600 mt-4 rounded-full"></div>
                <p class="mt-6 text-[10px] tracking-[0.4em] text-gray-400 uppercase font-bold">Мебель по вашим размерам</p>
            </div>

            <!-- Обратная сторона -->
            <div class="card-face card-back justify-between">
                <div class="w-full flex justify-between items-start">
                    <div class="flex-1">
                        <div class="flex items-center gap-2">
                            <h3 class="text-2xl font-black tracking-tighter uppercase leading-none">Андрей</h3>
                            <div class="w-2 h-2 rounded-full bg-yellow-500"></div>
                        </div>
                        <p class="text-[11px] text-yellow-600 font-bold uppercase mt-1 tracking-wider">Ведущий дизайнер</p>
                        
                        <div class="mt-6 space-y-3">
                            <!-- Телефон -->
                            <div class="flex items-center gap-3 cursor-pointer group" onclick="copyText('+375 29 944-44-22', event)">
                                <div class="w-8 h-8 rounded-full bg-gray-50 flex items-center justify-center group-hover:bg-yellow-500 group-hover:text-white transition-all">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path></svg>
                                </div>
                                <span class="font-bold text-sm tracking-tight group-hover:text-yellow-600">+375 29 944-44-22</span>
                            </div>
                            <!-- Email -->
                            <div class="flex items-center gap-3 cursor-pointer group" onclick="copyText('375299444422@yandex.by', event)">
                                <div class="w-8 h-8 rounded-full bg-gray-50 flex items-center justify-center group-hover:bg-yellow-500 group-hover:text-white transition-all">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
                                </div>
                                <span class="text-xs font-semibold group-hover:text-yellow-600">375299444422@yandex.by</span>
                            </div>
                            <!-- Адрес -->
                            <div class="flex items-center gap-3 group">
                                <div class="w-8 h-8 rounded-full bg-gray-50 flex items-center justify-center">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                                </div>
                                <span class="text-sm font-bold tracking-wide">Светлогорск</span>
                            </div>
                        </div>
                    </div>

                    <!-- QR Код -->
                    <div class="ml-4 flex flex-col items-center">
                        <div id="qrcode" class="p-1.5 rounded-xl border-2 border-dashed border-gray-100 bg-white"></div>
                        <p class="text-[7px] text-gray-400 mt-2 uppercase tracking-[0.3em] font-black">Связь в Instagram</p>
                    </div>
                </div>

                <div class="w-full flex justify-between items-end border-t border-gray-50 pt-2">
                    <span class="text-[14px] font-black text-gray-100 leading-none select-none">DESIGNED BY FORMAT</span>
                    <span class="text-[9px] text-yellow-600 uppercase font-black tracking-widest">Салон мебели</span>
                </div>
            </div>
        </div>
    </div>

    <!-- Кнопки управления -->
    <div class="mt-12 flex flex-wrap justify-center gap-4">
        <button onclick="window.print()" class="interactive-btn px-8 py-3 bg-white border border-gray-200 rounded-2xl text-sm font-bold text-gray-700 hover:border-black active:scale-95">
            Распечатать
        </button>
        <a href="tel:+375299444422" class="interactive-btn px-8 py-3 bg-black text-white rounded-2xl text-sm font-bold hover:bg-gray-800 shadow-xl active:scale-95">
            Позвонить сейчас
        </a>
    </div>

    <div id="toast" class="toast font-bold">Текст скопирован!</div>

    <script>
        // Эффект 3D наклона при движении мыши
        const card = document.getElementById('card');
        const scene = document.getElementById('scene');

        scene.addEventListener('mousemove', (e) => {
            if (card.classList.contains('is-flipped')) {
                card.style.transform = `rotateY(180deg)`; // Сбрасываем наклон при перевороте для стабильности
                return;
            };

            const rect = scene.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const y = e.clientY - rect.top;
            
            const centerX = rect.width / 2;
            const centerY = rect.height / 2;
            
            const rotateX = (y - centerY) / 10;
            const rotateY = (centerX - x) / 10;

            card.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
        });

        scene.addEventListener('mouseleave', () => {
            if (!card.classList.contains('is-flipped')) {
                card.style.transform = `rotateX(0deg) rotateY(0deg)`;
            }
        });

        // Инициализация QR-кода
        window.addEventListener('load', function() {
            new QRCode(document.getElementById("qrcode"), {
                text: "https://www.instagram.com/kuhni.i.mebel.na.zakaz/",
                width: 80,
                height: 80,
                colorDark : "#1a1a1a",
                colorLight : "#ffffff",
                correctLevel : QRCode.CorrectLevel.H
            });
        });

        // Функция копирования
        function copyText(text, event) {
            event.stopPropagation();
            
            const el = document.createElement('textarea');
            el.value = text;
            el.setAttribute('readonly', '');
            el.style.position = 'absolute';
            el.style.left = '-9999px';
            document.body.appendChild(el);
            el.select();
            
            try {
                document.execCommand('copy');
                const toast = document.getElementById('toast');
                toast.style.opacity = '1';
                toast.style.transform = 'translateX(-50%) translateY(-10px)';
                setTimeout(() => {
                    toast.style.opacity = '0';
                    toast.style.transform = 'translateX(-50%) translateY(0px)';
                }, 2000);
            } catch (err) {}
            
            document.body.removeChild(el);
        }
    </script>

</body>
</html>
