<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jerron | Official Site</title>
    <style>
        /* Modern Reset & Root Variables */
        :root {
            --primary: #007aff;
            --accent: #5e5ce6;
            --bg: #0b0b0d;
            --card-bg: #1c1c1e;
            --text: #ffffff;
            --text-dim: #a1a1a6;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 10%;
            background: rgba(11, 11, 13, 0.8);
            backdrop-filter: blur(20px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }

        .logo { font-size: 24px; font-weight: 800; letter-spacing: -1px; }
        .logo span { color: var(--primary); }

        nav ul { display: flex; list-style: none; gap: 30px; }
        nav a { text-decoration: none; color: var(--text-dim); font-size: 14px; transition: 0.3s; }
        nav a:hover { color: var(--text); }

        /* Hero Section */
        header {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
            background: radial-gradient(circle at center, #1c1c1e 0%, #0b0b0d 100%);
        }

        h1 { font-size: 4rem; margin-bottom: 10px; letter-spacing: -2px; }
        header p { color: var(--text-dim); font-size: 1.2rem; max-width: 600px; margin-bottom: 30px; }

        .btn {
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: 0.3s;
            cursor: pointer;
        }

        .btn-primary { background: var(--primary); color: white; border: none; }
        .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0,122,255,0.3); }

        /* Content Grid */
        .container { padding: 80px 10%; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }

        .card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.05);
            transition: 0.3s;
        }

        .card:hover { border-color: var(--primary); transform: translateY(-5px); }
        .card h3 { margin-bottom: 15px; }
        .card p { color: var(--text-dim); font-size: 0.9rem; }

        /* Footer */
        footer {
            padding: 40px 10%;
            text-align: center;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: var(--text-dim);
            font-size: 13px;
        }

        @media (max-width: 768px) {
            h1 { font-size: 2.5rem; }
            nav ul { display: none; } /* Mobile simplicity */
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">JERRON<span>.</span></div>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <header id="home">
        <h1>Welcome to Jerron.com.in</h1>
        <p>Innovation, Design, and Digital Excellence. Explore the next generation of web experiences.</p>
        <a href="#projects" class="btn btn-primary">View My Work</a>
    </header>

    <div class="container" id="projects">
        <h2 style="margin-bottom: 40px; font-size: 2rem;">Featured Projects</h2>
        <div class="grid">
            <div class="card">
                <h3>3D Driving Game</h3>
                <p>An immersive online driving simulator built with custom physics and high-speed mechanics.</p>
            </div>
            <div class="card">
                <h3>Safari Browser</h3>
                <p>A custom web-based exploration tool designed for high-speed browsing and sleek aesthetics.</p>
            </div>
            <div class="card">
                <h3>macOS Web UI</h3>
                <p>A functional recreation of the macOS desktop environment entirely within a web browser.</p>
            </div>
        </div>
    </div>

    <footer>
        &copy; 2026 Jerron.com.in | All Rights Reserved.
    </footer>

    <script>
        // Smooth Scrolling for navigation
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
