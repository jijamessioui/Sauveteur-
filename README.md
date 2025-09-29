<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sauveteur - Protecting Spaces. Empowering Lives.</title>
    <style>
        body {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: #0a0a0a;
            color: #ffffff;
            overflow-x: hidden;
        }

        * {
            box-sizing: border-box;
        }

        /* Animated Grid Background */
        .grid-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(0, 255, 157, 0.1) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 255, 157, 0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: gridMove 20s linear infinite;
            z-index: -1;
        }

        @keyframes gridMove {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 2rem;
            background: rgba(10, 10, 10, 0.9);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid rgba(0, 255, 157, 0.2);
        }

        .nav-content {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: #00ff9d;
            text-decoration: none;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
            margin: 0;
            padding: 0;
        }

        .nav-links a {
            color: #ffffff;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: #00ff9d;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            padding: 0 2rem;
        }

        .hero-content {
            max-width: 800px;
            z-index: 2;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 5vw, 4rem);
            font-weight: 700;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, #ffffff, #00ff9d);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: 1.25rem;
            margin-bottom: 2rem;
            color: #cccccc;
            line-height: 1.6;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2rem;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }

        .btn-primary {
            background: linear-gradient(135deg, #00ff9d, #00cc7a);
            color: #000000;
            box-shadow: 0 4px 20px rgba(0, 255, 157, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 30px rgba(0, 255, 157, 0.4);
        }

        .btn-secondary {
            background: transparent;
            color: #ffffff;
            border: 2px solid #00ff9d;
        }

        .btn-secondary:hover {
            background: #00ff9d;
            color: #000000;
        }

        /* Floating Sensor Animation */
        .sensor-animation {
            position: absolute;
            right: 10%;
            top: 50%;
            transform: translateY(-50%);
            width: 200px;
            height: 200px;
        }

        .sensor {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #333, #555);
            border-radius: 12px;
            position: relative;
            margin: 0 auto;
            animation: float 3s ease-in-out infinite;
            box-shadow: 0 0 30px rgba(0, 255, 157, 0.3);
        }

        .sensor::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 20px;
            height: 20px;
            background: #00ff9d;
            border-radius: 50%;
            animation: pulse 2s ease-in-out infinite;
        }

        .data-points {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }

        .data-point {
            position: absolute;
            width: 6px;
            height: 6px;
            background: #00ff9d;
            border-radius: 50%;
            animation: dataFloat 4s ease-in-out infinite;
        }

        .data-point:nth-child(1) { top: 20%; left: 30%; animation-delay: 0s; }
        .data-point:nth-child(2) { top: 60%; left: 70%; animation-delay: 1s; }
        .data-point:nth-child(3) { top: 80%; left: 20%; animation-delay: 2s; }

        @keyframes float {
            0%, 100% { transform: translateY(-50%) translateX(0); }
            50% { transform: translateY(-50%) translateX(10px); }
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; transform: translate(-50%, -50%) scale(1); }
            50% { opacity: 0.7; transform: translate(-50%, -50%) scale(1.2); }
        }

        @keyframes dataFloat {
            0% { opacity: 0; transform: translateY(0); }
            50% { opacity: 1; }
            100% { opacity: 0; transform: translateY(-50px); }
        }

        /* Section Styles */
        .section {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section h2 {
            font-size: clamp(2rem, 4vw, 3rem);
            font-weight: 700;
            margin-bottom: 2rem;
            text-align: center;
            color: #00ff9d;
        }

        .section p {
            font-size: 1.1rem;
            line-height: 1.7;
            color: #cccccc;
            margin-bottom: 1.5rem;
        }

        /* Mission Section */
        .mission-points {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .mission-point {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1.5rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            border: 1px solid rgba(0, 255, 157, 0.2);
        }

        .mission-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, #00ff9d, #00cc7a);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            flex-shrink: 0;
        }

        /* Problem Section */
        .problem {
            background: linear-gradient(135deg, rgba(255, 0, 0, 0.1), rgba(255, 100, 100, 0.05));
            border-radius: 20px;
            padding: 3rem;
            margin: 2rem 0;
        }

        .split-visual {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            margin-top: 2rem;
        }

        .visual-side {
            padding: 2rem;
            border-radius: 12px;
            text-align: center;
        }

        .unmonitored {
            background: linear-gradient(135deg, rgba(100, 100, 100, 0.3), rgba(50, 50, 50, 0.3));
            color: #999;
        }

        .optimized {
            background: linear-gradient(135deg, rgba(0, 255, 157, 0.2), rgba(0, 200, 120, 0.1));
            border: 1px solid rgba(0, 255, 157, 0.3);
        }

        /* How It Works */
        .steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .step {
            text-align: center;
            padding: 2rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            border: 1px solid rgba(0, 255, 157, 0.2);
            position: relative;
        }

        .step-number {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #00ff9d, #00cc7a);
            color: #000;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            font-weight: 700;
            margin: 0 auto 1rem;
        }

        .step h3 {
            color: #00ff9d;
            margin-bottom: 1rem;
        }

        /* Pilot Program */
        .pilot {
            background: linear-gradient(135deg, rgba(0, 255, 157, 0.1), rgba(0, 200, 120, 0.05));
            border-radius: 20px;
            padding: 3rem;
            text-align: center;
            margin: 2rem 0;
        }

        /* Features Grid */
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .feature-card {
            background: rgba(255, 255, 255, 0.05);
            padding: 2rem;
            border-radius: 12px;
            border: 1px solid rgba(0, 255, 157, 0.2);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 255, 157, 0.2);
        }

        .feature-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #00ff9d, #00cc7a);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        /* Contact Section */
        .contact {
            background: linear-gradient(135deg, rgba(0, 255, 157, 0.1), rgba(0, 200, 120, 0.05));
            border-radius: 20px;
            padding: 3rem;
            text-align: center;
            margin: 2rem 0;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 2rem 0;
            flex-wrap: wrap;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: #00ff9d;
            font-weight: 600;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .sensor-animation {
                display: none;
            }

            .split-visual {
                grid-template-columns: 1fr;
            }

            .contact-info {
                flex-direction: column;
                align-items: center;
            }

            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }
        }

        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.6s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <div class="grid-bg"></div>

    <nav>
        <div class="nav-content">
            <a href="#" class="logo">Sauveteur</a>
            <ul class="nav-links">
                <li><a href="#mission">Mission</a></li>
                <li><a href="#how-it-works">How It Works</a></li>
                <li><a href="#pilot">Pilot Program</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content fade-in">
            <h1>Sauveteur</h1>
            <p>Protecting Spaces. Empowering Lives.<br>Real-time environmental monitoring for healthier, safer spaces.</p>
            <div class="cta-buttons">
                <a href="#pilot" class="btn btn-primary">Join Pilot Program</a>
                <a href="#mission" class="btn btn-secondary">Learn More</a>
            </div>
        </div>
        <div class="sensor-animation">
            <div class="sensor"></div>
            <div class="data-points">
                <div class="data-point"></div>
                <div class="data-point"></div>
                <div class="data-point"></div>
            </div>
        </div>
    </section>

    <!-- Mission Section -->
    <section id="mission" class="section fade-in">
        <h2>Healthy Spaces Are Essential</h2>
        <div class="mission-points">
            <div class="mission-point">
                <div class="mission-icon">🛡️</div>
                <div>
                    <h3>Protect the people who matter most</h3>
                    <p>Safeguard your family, employees, and visitors with continuous monitoring.</p>
                </div>
            </div>
            <div class="mission-point">
                <div class="mission-icon">📊</div>
                <div>
                    <h3>Make informed decisions with real-time data</h3>
                    <p>Access instant insights to optimize your environment proactively.</p>
                </div>
            </div>
            <div class="mission-point">
                <div class="mission-icon">👁️</div>
                <div>
                    <h3>Turn invisible risks into visible, actionable insights</h3>
                    <p>See what you can't see and act before problems become health hazards.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Problem Section -->
    <section class="section fade-in">
        <div class="problem">
            <h2>Invisible Risks, Real Consequences</h2>
            <p>Poor indoor air quality affects health, productivity, and comfort. Contaminants can lead to fatigue, allergies, and long-term health issues. Most spaces lack proactive solutions—until now.</p>
            
            <div class="split-visual">
                <div class="visual-side unmonitored">
                    <h3>Unmonitored Environment</h3>
                    <p>Hidden pollutants<br>Unknown air quality<br>Reactive solutions</p>
                </div>
                <div class="visual-side optimized">
                    <h3>Sauveteur Optimized</h3>
                    <p>Clean, monitored air<br>Real-time insights<br>Proactive protection</p>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section id="how-it-works" class="section fade-in">
        <h2>Smart. Simple. Effective.</h2>
        <div class="steps">
            <div class="step">
                <div class="step-number">1</div>
                <h3>Deploy Smart Sensors</h3>
                <p>Sleek, compact devices measuring air quality, temperature, humidity, and particulates.</p>
            </div>
            <div class="step">
                <div class="step-number">2</div>
                <h3>Monitor in Real-Time</h3>
                <p>App-based dashboards, trend analysis, and instant alerts.</p>
            </div>
            <div class="step">
                <div class="step-number">3</div>
                <h3>Get Actionable Insights</h3>
                <p>AI-driven recommendations tailored to your space.</p>
            </div>
            <div class="step">
                <div class="step-number">4</div>
                <h3>Optimize Your Environment</h3>
                <p>Make data-driven decisions for health and safety.</p>
            </div>
        </div>
    </section>

    <!-- Pilot Program -->
    <section id="pilot" class="section fade-in">
        <div class="pilot">
            <h2>Be Part of the Future of Indoor Safety</h2>
            <div class="mission-points">
                <div class="mission-point">
                    <div class="mission-icon">🧪</div>
                    <div>
                        <p>Test our sensors and app in your facility</p>
                    </div>
                </div>
                <div class="mission-point">
                    <div class="mission-icon">📋</div>
                    <div>
                        <p>Receive personalized reports and recommendations</p>
                    </div>
                </div>
                <div class="mission-point">
                    <div class="mission-icon">🚀</div>
                    <div>
                        <p>Help refine our technology and improve lives</p>
                    </div>
                </div>
            </div>
            <div style="margin-top: 2rem;">
                <a href="#contact" class="btn btn-primary">Sign Up Today</a>
            </div>
        </div>
    </section>

    <!-- Features -->
    <section class="section fade-in">
        <h2>Premium Technology, Real Impact</h2>
        <div class="features">
            <div class="feature-card">
                <div class="feature-icon">⚡</div>
                <h3>Real-Time Data</h3>
                <p>Instant insights for faster decisions</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">❤️</div>
                <h3>Health-Focused</h3>
                <p>Designed to protect people, not just monitor metrics</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🏢</div>
                <h3>Scalable & Flexible</h3>
                <p>From a single room to entire buildings</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🛡️</div>
                <h3>Trusted Technology</h3>
                <p>Industry-leading sensors and AI analytics</p>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="section fade-in">
        <div class="contact">
            <h2>Take Control of Your Environment</h2>
            <p>Every space deserves to be safe. Every person deserves to breathe freely. Sauveteur gives you the tools to protect both.</p>
            
            <div class="contact-info">
                <div class="contact-item">
                    <span>📞</span>
                    <span>651-410-6931</span>
                </div>
                <div class="contact-item">
                    <span>✉️</span>
                    <span>contact@sauve-t-eur.com</span>
                </div>
                <div class="contact-item">
                    <span>🌐</span>
                    <span>www.sauve-t-eur.com</span>
                </div>
            </div>
            
            <div class="cta-buttons">
                <a href="#pilot" class="btn btn-primary">Join Pilot Program</a>
                <a href="mailto:contact@sauve-t-eur.com" class="btn btn-secondary">Contact Us</a>
            </div>
        </div>
    </section>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        // Observe all fade-in elements
        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Make hero visible immediately
        document.querySelector('.hero .fade-in').classList.add('visible');
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'986804f6032f5116',t:'MTc1OTExMjYxNS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
# Sauveteur-
