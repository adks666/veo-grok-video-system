[index.html](https://github.com/user-attachments/files/27305853/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Veo 3.1 Fast × Grok Imagine - 双引擎 AI 视频生成系统</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans SC", sans-serif;
            background: linear-gradient(135deg, #0f0c29, #0d0a27, #0a081f);
            color: #f0f0f0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 2rem 1.5rem;
            line-height: 1.6;
        }

        .container {
            max-width: 960px;
            width: 100%;
            background: rgba(16, 12, 40, 0.75);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 2.5rem;
            padding: 3rem 2.5rem;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.5), 0 0 0 1px rgba(99, 102, 241, 0.15) inset;
            transition: all 0.3s ease;
        }

        .badge {
            display: inline-block;
            background: rgba(99, 102, 241, 0.2);
            border: 1px solid rgba(129, 140, 248, 0.4);
            color: #c7d2fe;
            padding: 0.3rem 1.2rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 500;
            letter-spacing: 0.5px;
            margin-bottom: 1.8rem;
            backdrop-filter: blur(10px);
        }

        h1 {
            font-size: 2.8rem;
            font-weight: 700;
            background: linear-gradient(to right, #a78bfa, #818cf8, #c4b5fd);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 1.2rem;
            letter-spacing: -0.5px;
            line-height: 1.3;
        }

        .subtitle {
            font-size: 1.1rem;
            color: #a5b4fc;
            margin-bottom: 2.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            flex-wrap: wrap;
        }

        .subtitle .dot {
            width: 8px;
            height: 8px;
            background: #818cf8;
            border-radius: 50%;
            display: inline-block;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 0.4; transform: scale(0.9); }
            50% { opacity: 1; transform: scale(1.3); }
            100% { opacity: 0.4; transform: scale(0.9); }
        }

        .stats {
            display: flex;
            gap: 1.5rem;
            flex-wrap: wrap;
            margin-bottom: 3rem;
            background: rgba(255, 255, 255, 0.03);
            border-radius: 1.5rem;
            padding: 1.5rem;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        .stat-item {
            flex: 1 1 150px;
            text-align: center;
            padding: 0.5rem;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 700;
            background: linear-gradient(180deg, #e0e7ff 0%, #a5b4fc 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .stat-label {
            font-size: 0.9rem;
            color: #9ca3af;
            margin-top: 0.3rem;
        }

        .strategy-box {
            background: rgba(15, 12, 45, 0.6);
            border-radius: 1.8rem;
            padding: 1.8rem;
            margin: 2rem 0 2.5rem;
            border: 1px solid rgba(139, 92, 246, 0.2);
            backdrop-filter: blur(10px);
        }

        .strategy-title {
            font-size: 1.2rem;
            font-weight: 600;
            color: #c4b5fd;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .model-row {
            display: flex;
            gap: 1.5rem;
            flex-wrap: wrap;
            margin-top: 1rem;
        }

        .model-card {
            flex: 1 1 200px;
            background: rgba(20, 16, 50, 0.7);
            border-radius: 1.2rem;
            padding: 1.2rem;
            border: 1px solid rgba(255, 255, 255, 0.06);
        }

        .model-name {
            font-weight: 700;
            font-size: 1.1rem;
            margin-bottom: 0.5rem;
        }

        .veo-color { color: #a78bfa; }
        .grok-color { color: #f472b6; }

        .model-desc {
            font-size: 0.9rem;
            color: #d1d5db;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1rem;
            margin: 2.5rem 0 2rem;
        }

        .feature-tag {
            background: rgba(99, 102, 241, 0.1);
            border: 1px solid rgba(129, 140, 248, 0.25);
            padding: 0.7rem 1rem;
            border-radius: 3rem;
            text-align: center;
            font-size: 0.9rem;
            color: #d9d9f9;
            transition: 0.2s;
        }

        .feature-tag:hover {
            background: rgba(99, 102, 241, 0.2);
            border-color: #818cf8;
            color: #fff;
        }

        .highlight {
            margin-top: 2rem;
            font-size: 1.1rem;
            font-weight: 500;
            color: #e2e8f0;
            background: linear-gradient(90deg, rgba(139, 92, 246, 0.15) 0%, transparent 80%);
            padding: 1.2rem 1.5rem;
            border-radius: 1.2rem;
            border-left: 4px solid #a78bfa;
        }

        @media (max-width: 600px) {
            .container {
                padding: 2rem 1.5rem;
            }
            h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <span class="badge">⚡ AI 视频生成系统</span>
        <h1>Veo 3.1 Fast × Grok Imagine</h1>
        <div class="subtitle">
            <span class="dot"></span> 双引擎驱动 · 已服务数百用户 · 日均调用近千万 Token
        </div>

        <div class="stats">
            <div class="stat-item">
                <div class="stat-number">80%+</div>
                <div class="stat-label">制作效率提升</div>
            </div>
            <div class="stat-item">
                <div class="stat-number">分钟级</div>
                <div class="stat-label">视频制作周期</div>
            </div>
            <div class="stat-item">
                <div class="stat-number">4+</div>
                <div class="stat-label">多元创作场景</div>
            </div>
        </div>

        <div class="strategy-box">
            <div class="strategy-title">🧠 分层调度策略</div>
            <div class="model-row">
                <div class="model-card">
                    <div class="model-name veo-color">🎬 Veo 3.1 Fast</div>
                    <div class="model-desc">高质量 · 音画同步<br>正式视频生成</div>
                </div>
                <div class="model-card">
                    <div class="model-name grok-color">⚡ Grok Imagine</div>
                    <div class="model-desc">低成本 · 快速出样<br>创意测试首选</div>
                </div>
            </div>
            <p style="margin-top:1.2rem; color:#b3b8e0; font-size:0.95rem;">
                在成本、质量与效率之间实现最佳平衡
            </p>
        </div>

        <div class="features">
            <div class="feature-tag">📝 文生视频</div>
            <div class="feature-tag">🖼️ 参考图生成</div>
            <div class="feature-tag">🔁 首尾帧补全</div>
            <div class="feature-tag">📦 批量素材生产</div>
        </div>

        <div class="highlight">
            🚀 为非专业创作者打开低门槛、高效率的视频内容生产通路
        </div>
    </div>
</body>
</html>
