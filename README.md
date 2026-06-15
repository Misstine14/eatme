<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eat Mi - Chaomian Pei Shaomai</title>
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #0d0d0d;
            color: #ffffff;
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(180deg, #1f1f1f 0%, #0d0d0d 100%);
            text-align: center;
            padding: 40px 20px;
            border-bottom: 3px solid #ffcc00;
        }
        .logo-area {
            display: inline-block;
            background-color: #000;
            padding: 15px 30px;
            border-radius: 50px;
            border: 2px dashed #ff3333;
            margin-bottom: 15px;
        }
        .logo-text {
            font-size: 3rem;
            font-weight: 900;
            color: #ffcc00;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin: 0;
            text-shadow: 3px 3px 0px #ff3333;
        }
        .logo-subtext {
            font-size: 1rem;
            color: #ffffff;
            letter-spacing: 4px;
            text-transform: uppercase;
            margin-top: 5px;
            font-weight: bold;
        }
        .tagline {
            font-size: 1.3rem;
            color: #ffcc00;
            font-weight: bold;
            margin: 15px 0 5px 0;
            text-transform: uppercase;
        }
        .sub-tagline {
            font-size: 1rem;
            color: #cccccc;
            max-width: 600px;
            margin: 0 auto 25px auto;
        }
        .cta-btn {
            display: inline-block;
            background-color: #ff3333;
            color: #ffffff;
            text-decoration: none;
            padding: 12px 35px;
            font-weight: bold;
            border-radius: 30px;
            font-size: 1.1rem;
            text-transform: uppercase;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255, 51, 51, 0.4);
            border: 2px solid #ffcc00;
        }
        .cta-btn:hover {
            background-color: #ffcc00;
            color: #000000;
            box-shadow: 0 4px 15px rgba(255, 204, 0, 0.6);
            transform: translateY(-2px);
        }
        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }
        .section-title {
            text-align: center;
            font-size: 1.8rem;
            color: #ffcc00;
            text-transform: uppercase;
            margin: 40px 0 20px 0;
            padding-bottom: 10px;
            border-bottom: 2px solid #ff3333;
            letter-spacing: 1px;
        }
        .section-subtitle {
            text-align: center;
            font-size: 1rem;
            color: #aaaaaa;
            margin-top: -15px;
            margin-bottom: 25px;
            font-style: italic;
        }
        .menu-table {
            width: 100%;
            border-collapse: collapse;
            background-color: #1a1a1a;
            border-radius: 12px;
            overflow: hidden;
            margin-bottom: 30px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.5);
        }
        .menu-table th {
            background-color: #ffcc00;
            color: #000000;
            padding: 15px;
            font-size: 1.1rem;
            text-transform: uppercase;
            text-align: left;
        }
        .menu-table th.center, .menu-table td.center {
            text-align: center;
        }
        .menu-table td {
            padding: 15px;
            border-bottom: 1px solid #2a2a2a;
            font-size: 1.1rem;
        }
        .menu-table tr:last-child td {
            border-bottom: none;
        }
        .menu-table tr:hover td {
            background-color: #222222;
        }
        .item-name {
            font-weight: bold;
            color: #ffffff;
            text-transform: uppercase;
        }
        .price-tag {
            color: #ffcc00;
            font-weight: bold;
        }
        .menu-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 30px;
        }
        .menu-card {
            flex: 1;
            min-width: 280px;
            background-color: #1a1a1a;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            border: 1px solid #2a2a2a;
        }
        .menu-card h3 {
            color: #ffcc00;
            margin-top: 0;
            text-transform: uppercase;
            font-size: 1.3rem;
        }
        .menu-card .price {
            font-size: 1.5rem;
            color: #ff3333;
            font-weight: bold;
            margin: 10px 0;
        }
        .menu-card ul {
            list-style: none;
            padding: 0;
            margin: 15px 0 0 0;
        }
        .list-item {
            display: flex;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px solid #2a2a2a;
            font-size: 1.1rem;
        }
        .list-item:last-child {
            border-bottom: none;
        }
        .list-item .left {
            font-weight: bold;
            text-transform: uppercase;
            text-align: left;
        }
        .list-item .right {
            color: #ffcc00;
            font-weight: bold;
            text-align: right;
        }
        .promo-banner {
            background: linear-gradient(90deg, #ff3333 0%, #ffcc00 100%);
            color: #000000;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            font-weight: bold;
            font-size: 1.4rem;
            margin: 30px 0;
            text-transform: uppercase;
            box-shadow: 0 4px 15px rgba(255, 204, 0, 0.3);
        }
        footer {
            background-color: #111111;
            text-align: center;
            padding: 40px 20px;
            margin-top: 50px;
            border-top: 3px solid #ff3333;
        }
        footer p {
            color: #888888;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo-area">
            <h1 class="logo-text">Eat Mi</h1>
            <div class="logo-subtext">Chaomian Pei Shaomai</div>
        </div>
        <div class="tagline">Fried Noodles with Siomai</div>
        <div class="sub-tagline">Fresh, hot, and heavy meals crafted perfectly to satisfy your street food & dimsum cravings!</div>
        <a href="https://m.me/61589455682391" target="_blank" class="cta-btn">📱 Order via Messenger</a>
    </header>

    <div class="container">
        
        <div class="section-title">Fried Noodles with Siomai Combo</div>
        <div class="section-subtitle">(Fried Noodles served with high quality Siomai)</div>
        
        <table class="menu-table">
            <thead>
                <tr>
                    <th>Flavor Option</th>
                    <th class="center">Small (2 PCS)</th>
                    <th class="center">Large (4 PCS)</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td class="item-name">Pork</td>
                    <td class="center price-tag">₱39.00</td>
                    <td class="center price-tag">₱69.00</td>
                </tr>
                <tr>
                    <td class="item-name">Beef</td>
                    <td class="center price-tag">₱39.00</td>
                    <td class="center price-tag">₱69.00</td>
                </tr>
                <tr>
                    <td class="item-name">Japanese</td>
                    <td class="center price-tag">₱39.00</td>
                    <td class="center price-tag">₱69.00</td>
                </tr>
                <tr>
                    <td class="item-name">Sharksfin</td>
                    <td class="center price-tag">₱39.00</td>
                    <td class="center price-tag">₱69.00</td>
                </tr>
                <tr>
                    <td class="item-name">Plain Noodles</td>
                    <td class="center price-tag">₱20.00</td>
                    <td class="center price-tag">₱35.00</td>
                </tr>
            </tbody>
        </table>

        <div class="promo-banner">
            🥟 Siomai Only (Fried or Steamed) <br>
            <span style="font-size: 1.8rem; font-weight: 900;">5 PCS — ₱35.00</span>
            <div style="font-size: 0.9rem; margin-top: 5px; font-weight: normal; text-transform: none;">
                Available in: Pork Shaomai • Beef Shaomai • Japanese Shaomai • Sharksfin/Gyoza Dumplings
            </div>
        </div>

        <div class="menu-grid">
            <div class="menu-card">
                <h3>🍚 Heavy Rice Meals</h3>
                <ul>
                    <li><div class="list-item"><span class="left">Luncheon Meat Rice</span><span class="right">₱75.00</span></div></li>
                    <li><div class="list-item"><span class="left">Sharksfin Rice</span><span class="right">₱49.00</span></div></li>
                    <li><div class="list-item"><span class="left">Gyoza Rice</span><span class="right">₱49.00</span></div></li>
                    <li><div class="list-item"><span class="left">Hotdog Rice</span><span class="right">₱45.00</span></div></li>
                    <li><div class="list-item"><span class="left">Siomai Rice</span><span class="right">₱39.00</span></div></li>
                    <li><div class="list-item"><span class="left">Siopao (2 PCS)</span><span class="right">₱25.00</span></div></li>
                </ul>
            </div>
            
            <div class="menu-card">
                <h3>🍢 Jin You Zha (Fried Only)</h3>
                <ul>
                    <li><div class="list-item"><span class="left">Hotdog Jumbo</span><span class="right">₱25.00</span></div></li>
                    <li><div class="list-item"><span class="left">Kikiam (4 PCS)</span><span class="right">₱25.00</span></div></li>
                    <li><div class="list-item"><span class="left">Squidball (3 PCS)</span><span class="right">₱25.00</span></div></li>
                    <li><div class="list-item"><span class="left">Chickenball (3 PCS)</span><span class="right">₱25.00</span></div></li>
                    <li><div class="list-item"><span class="left">Cheese Stick</span><span class="right">₱15.00</span></div></li>
                    <li><div class="list-item"><span class="left">Fishball (12 PCS)</span><span class="right">₱15.00</span></div></li>
                </ul>
            </div>
        </div>

        <div class="section-title">🍟 Sides & Extras</div>
        
        <div class="menu-grid">
            <div class="menu-card">
                <h3>Shu Tiao (French Fries)</h3>
                <p style="margin: 5px 0; color: #aaa;">Crispy and seasoned to perfection</p>
                <div style="margin-top: 15px;">
                    <div class="list-item"><span class="left">Small Size</span><span class="right">₱59.00</span></div>
                    <div class="list-item"><span class="left">Medium Size</span><span class="right">₱79.00</span></div>
                    <div class="list-item"><span class="left">Large Size</span><span class="right">₱99.00</span></div>
                </div>
            </div>
            
            <div class="menu-card">
                <h3>Signature Chili Garlic</h3>
                <p style="margin: 5px 0; color: #aaa;">Take home our signature heat jar</p>
                <div class="price" style="margin-top: 25px;">₱130.00</div>
                <p style="font-size: 0.9rem; color: #ffcc00; font-weight: bold; margin-top: 10px;">🌶️ Perfect pair for our Noodles & Siomai!</p>
            </div>
        </div>

    </div>

    <footer>
        <p>Craving satisfied? We are open for orders!</p>
        <a href="https://m.me/61589455682391" target="_blank" class="cta-btn">🛒 Send Your Order List Now</a>
        <p style="margin-top: 25px; font-size: 0.8rem; color: #444;">&copy; 2026 Eat Mi (Chaomian Pei Shaomai). All Rights Reserved.</p>
    </footer>

</body>
</html>
