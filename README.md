# Hi
Hi title
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jangan Tekan Tombol Ini!</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #1a1a1a;
            margin: 0;
            overflow: hidden;
            font-family: sans-serif;
        }

        /* Gaya Tombol Merah */
        #btn-merah {
            padding: 20px 40px;
            font-size: 24px;
            font-weight: bold;
            color: white;
            background-color: #ff4d4d;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            box-shadow: 0 9px #990000;
            transition: all 0.1s;
            z-index: 10;
        }

        #btn-merah:active {
            box-shadow: 0 5px #660000;
            transform: translateY(4px);
        }

        /* Partikel Ledakan */
        .partikel {
            position: absolute;
            width: 10px;
            height: 10px;
            background-color: #ff4d4d;
            border-radius: 50%;
            pointer-events: none;
        }

        @keyframes meletus {
            to {
                transform: translate(var(--x), var(--y)) scale(0);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <button id="btn-merah">TEKAN SAYA!</button>

    <script>
        const tombol = document.getElementById('btn-merah');

        tombol.addEventListener('click', (e) => {
            // Sembunyikan tombol saat meletus
            tombol.style.display = 'none';

            // Buat efek suara (opsional, menggunakan synthesizer browser)
            const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            const oscillator = audioCtx.createOscillator();
            const gainNode = audioCtx.createGain();
            
