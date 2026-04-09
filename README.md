<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Message</title>
    <style>
        /* Modern, soft background */
        body {
            background-color: #fff0f3;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }

        /* The Heart Container */
        .heart-container {
            position: relative;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .heart-container:hover {
            transform: scale(1.1);
        }

        /* Creating the Heart Shape using CSS */
        .heart {
            background-color: #ff4d6d;
            height: 100px;
            width: 100px;
            position: relative;
            transform: rotate(-45deg);
            box-shadow: 0 10px 30px rgba(255, 77, 109, 0.4);
            animation: beat 1.2s infinite;
        }

        .heart:before,
        .heart:after {
            content: "";
            background-color: #ff4d6d;
            border-radius: 50%;
            height: 100px;
            width: 100px;
            position: absolute;
        }

        .heart:before {
            top: -50px;
            left: 0;
        }

        .heart:after {
            left: 50px;
            top: 0;
        }

        /* Heartbeat Animation */
        @keyframes beat {
            0% { transform: scale(1) rotate(-45deg); }
            15% { transform: scale(1.1) rotate(-45deg); }
            30% { transform: scale(1) rotate(-45deg); }
            45% { transform: scale(1.15) rotate(-45deg); }
            60% { transform: scale(1) rotate(-45deg); }
        }

        /* The Hidden Message Styling */
        #message {
            margin-top: 80px;
            font-size: 2rem;
            color: #ff4d6d;
            font-weight: bold;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.5s ease;
            text-align: center;
            background: white;
            padding: 15px 30px;
            border-radius: 50px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        /* Class to reveal the message */
        .show-message {
            opacity: 1 !important;
            transform: translateY(0) !important;
        }

        .instruction {
            color: #888;
            margin-bottom: 20px;
            font-style: italic;
        }
    </style>
</head>
<body>

    <div class="instruction">Click the heart</div>

    <div class="heart-container" onclick="revealMessage()">
        <div class="heart"></div>
    </div>

    <div id="message">i love you silavm</div>

    <script>
        function revealMessage() {
            const messageDiv = document.getElementById('message');
            messageDiv.classList.add('show-message');
            
            // Add a little extra flair - changing the background color slightly
            document.body.style.backgroundColor = "#ffe3e8";
        }
    </script>

</body>
</html>
