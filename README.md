<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GitHub Profile Banner</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #0d1117;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Noto Sans', Helvetica, Arial, sans-serif;
        }

        .banner-container {
            width: 100%;
            max-width: 1200px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            border-radius: 20px;
            padding: 60px 80px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
        }

        .banner-container::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: moveGrid 20s linear infinite;
        }

        @keyframes moveGrid {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        .content-wrapper {
            position: relative;
            z-index: 2;
            display: grid;
            grid-template-columns: 1fr auto;
            gap: 60px;
            align-items: center;
        }

        .text-content {
            color: white;
        }

        .greeting {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            animation: fadeInUp 0.8s ease-out;
        }

        .name-title {
            font-size: 3.5rem;
            font-weight: 900;
            margin-bottom: 10px;
            background: linear-gradient(45deg, #fff, #f0f0f0, #fff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(255, 255, 255, 0.3);
            animation: fadeInUp 0.8s ease-out 0.2s backwards;
        }

        .role {
            font-size: 1.8rem;
            font-weight: 600;
            color: #f0f0f0;
            margin-bottom: 10px;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
            animation: fadeInUp 0.8s ease-out 0.4s backwards;
        }

        .company {
            font-size: 1.3rem;
            color: #e0e0e0;
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 30px;
            animation: fadeInUp 0.8s ease-out 0.6s backwards;
        }

        .tech-stack {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            animation: fadeInUp 0.8s ease-out 0.8s backwards;
        }

        .tech-badge {
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
            border: 1px solid rgba(255, 255, 255, 0.3);
            transition: all 0.3s ease;
        }

        .tech-badge:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .image-content {
            position: relative;
            animation: fadeInRight 1s ease-out 0.4s backwards;
        }

        .dog-container {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            border: 4px solid rgba(255, 255, 255, 0.5);
            padding: 15px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
            animation: float 3s ease-in-out infinite;
        }

        .dog-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 50%;
        }

        /* Upload Section */
        .upload-section {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.95);
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            z-index: 1000;
            max-width: 300px;
        }

        .upload-section h3 {
            margin: 0 0 15px 0;
            color: #667eea;
            font-size: 1.1rem;
        }

        .upload-btn {
            display: block;
            width: 100%;
            padding: 10px 20px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            margin-bottom: 10px;
            transition: transform 0.2s;
        }

        .upload-btn:hover {
            transform: scale(1.05);
        }

        .url-input {
            width: 100%;
            padding: 10px;
            border: 2px solid #667eea;
            border-radius: 8px;
            margin-bottom: 10px;
            font-size: 0.9rem;
        }

        .info-text {
            font-size: 0.8rem;
            color: #666;
            margin-top: 10px;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInRight {
            from {
                opacity: 0;
                transform: translateX(30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .sparkle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: white;
            border-radius: 50%;
            animation: sparkle 2s ease-in-out infinite;
        }

        @keyframes sparkle {
            0%, 100% { opacity: 0; transform: scale(0); }
            50% { opacity: 1; transform: scale(1); }
        }

        .sparkle:nth-child(1) { top: 20%; left: 10%; animation-delay: 0s; }
        .sparkle:nth-child(2) { top: 40%; left: 90%; animation-delay: 0.5s; }
        .sparkle:nth-child(3) { top: 70%; left: 15%; animation-delay: 1s; }
        .sparkle:nth-child(4) { top: 85%; left: 85%; animation-delay: 1.5s; }
        .sparkle:nth-child(5) { top: 15%; left: 50%; animation-delay: 0.3s; }

        @media (max-width: 768px) {
            .banner-container {
                padding: 40px 30px;
            }

            .content-wrapper {
                grid-template-columns: 1fr;
                gap: 40px;
                text-align: center;
            }

            .greeting { font-size: 1.8rem; }
            .name-title { font-size: 2.5rem; }
            .role { font-size: 1.4rem; }
            .company { font-size: 1.1rem; justify-content: center; }
            .tech-stack { justify-content: center; }
            .image-content { margin: 0 auto; }
        }
    </style>
</head>
<body>
    <div class="banner-container">
        <div class="sparkle"></div>
        <div class="sparkle"></div>
        <div class="sparkle"></div>
        <div class="sparkle"></div>
        <div class="sparkle"></div>

        <div class="content-wrapper">
            <div class="text-content">
                <div class="greeting">Hi 👋, I'm</div>
                <div class="name-title">Ajay</div>
                <div class="role">Flutter Developer</div>
                <div class="company">
                    <span>🚀</span>
                    <span>Working at Algobotix</span>
                </div>
                <div class="tech-stack">
                    <div class="tech-badge">Flutter</div>
                    <div class="tech-badge">Dart</div>
                    <div class="tech-badge">Firebase</div>
                    <div class="tech-badge">Android</div>
                    <div class="tech-badge">Git</div>
                </div>
            </div>

            <div class="image-content">
                <div class="dog-container">
                    <img id="profileImage" src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExY2p2YnFmbHh5NDU1eGNnYjRiZWM3bzY3dnl6c3dwMW9wcHE1cW5uOCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/n5iPVLeA1fvb0IYU5W/giphy.gif" alt="Profile Image">
                </div>
            </div>
        </div>

        <!-- Upload Controls -->
        <div class="upload-section">
            <h3>Change Image 📸</h3>
            
            <input type="file" id="imageUpload" accept="image/*" style="display: none;">
            <button class="upload-btn" onclick="document.getElementById('imageUpload').click()">
                📁 Upload from Device
            </button>
            
            <input type="text" id="imageUrl" class="url-input" placeholder="Or paste image URL here">
            <button class="upload-btn" onclick="loadImageFromUrl()">
                🔗 Load from URL
            </button>
            
            <p class="info-text">Upload your photo or paste an image URL to replace the dog GIF!</p>
        </div>
    </div>

    <script>
        // Handle file upload
        document.getElementById('imageUpload').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(event) {
                    document.getElementById('profileImage').src = event.target.result;
                };
                reader.readAsDataURL(file);
            }
        });

        // Handle URL input
        function loadImageFromUrl() {
            const url = document.getElementById('imageUrl').value;
            if (url) {
                document.getElementById('profileImage').src = url;
            }
        }

        // Also allow pressing Enter in URL input
        document.getElementById('imageUrl').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                loadImageFromUrl();
            }
        });
    </script>
</body>
</html>
