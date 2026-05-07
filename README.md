<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AURA Perfumes | دۆکانێ بێهنێن خۆش</title>
    <style>
        :root {
            --gold: #c5a059;
            --dark: #1a1a1a;
            --cream: #f9f8f4;
            --white: #ffffff;
        }

        body {
            font-family: 'Tahoma', sans-serif;
            margin: 0;
            background-color: var(--cream);
            color: var(--dark);
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
            background: var(--white);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .cart-icon {
            background: var(--gold);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            text-decoration: none;
            font-weight: bold;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            letter-spacing: 2px;
        }

        /* Hero Section */
        .hero {
            height: 60vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), 
                        url('https://images.unsplash.com/photo-1541643600914-78b084683601?w=1200') center/cover;
            color: white;
        }

        /* Products Grid */
        .container {
            padding: 40px 5%;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }

        .product-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            text-align: center;
            padding-bottom: 20px;
            transition: 0.3s;
            border: 1px solid #eee;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        .product-card img {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }

        .price {
            color: var(--gold);
            font-size: 1.2rem;
            font-weight: bold;
            display: block;
            margin-bottom: 15px;
        }

        .buy-btn {
            background: var(--dark);
            color: white;
            padding: 10px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: 0.3s;
            font-family: 'Tahoma', sans-serif;
        }

        .buy-btn:hover {
            background: var(--gold);
        }

        /* Checkout Section */
        .checkout-section {
            background: var(--white);
            margin: 50px 0;
            padding: 40px;
            border-radius: 10px;
        }

        .form-group {
            margin-bottom: 15px;
            display: flex;
            flex-direction: column;
        }

        input, select, textarea {
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            margin-top: 5px;
            font-family: 'Tahoma', sans-serif;
        }

        .complete-order-btn {
            background: var(--gold);
            color: white;
            width: 100%;
            padding: 15px;
            border: none;
            font-size: 1.2rem;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 20px;
        }

        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">AURA PERFUMES</div>
        <a href="#" class="cart-icon" id="cart-btn">🛒 سەبەتە (0)</a>
    </nav>

    <header class="hero">
        <div>
            <h1>جوانترین بێهنێن خۆش</h1>
            <p>بێهنا خۆ ب نیشان بدە</p>
        </div>
    </header>

    <div class="container">
        <h2 style="text-align: center;">باشترین بێهنێن مە</h2>
        
        <div class="products-grid">
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1594035910387-fea47794261f?w=400" alt="perfume">
                <h3>عودێ شاهانە</h3>
                <p>بێهنەکا بهێز و شاهانە</p>
                <span class="price">75,000 دینار</span>
                <button class="buy-btn">بێخە د سەبەتێ دا</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1541643600914-78b084683601?w=400" alt="perfume">
                <h3>بێهنا فانیلا</h3>
                <p>نەرم و هێمن بۆ ئێڤاریان</p>
                <span class="price">50,000 دینار</span>
                <button class="buy-btn">بێخە د سەبەتێ دا</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1557170334-a9632e77c6e4?w=400" alt="perfume">
                <h3>گولێن لوتس</h3>
                <p>بۆ پتر هەستکرن ب تەنایێ</p>
                <span class="price">40,000 دینار</span>
                <button class="buy-btn">بێخە د سەبەتێ دا</button>
            </div>
        </div>

        <div class="checkout-section">
            <h2 style="text-align: center;">داواکاریێ تمام بکە</h2>
            <form id="orderForm">
                <div class="form-group">
                    <label>ناڤێ تە یێ تەمام</label>
                    <input type="text" placeholder="ناڤێ خۆ بنڤیسە..." required>
                </div>
                
                <div class="form-group">
                    <label>ژمارا موبایلێ</label>
                    <input type="tel" placeholder="0750 xxx xxxx" required>
                </div>

                <div class="form-group">
                    <label>ناڤنیشان (باژێر - گەڕەک)</label>
                    <input type="text" placeholder="بۆ نموونە: دهۆک، مالتا" required>
                </div>

                <div class="form-group">
                    <label>شێوازێ پارەدانێ</label>
                    <select>
                        <option>دەمێ وەرگرتنێ (Cash on Delivery)</option>
                        <option>Fast Pay</option>
                        <option>نقد</option>
                    </select>
                </div>

                <button type="submit" class="complete-order-btn">پشتراستکرنا داواکاریێ</button>
            </form>
        </div>
    </div>

    <footer>
        <p>هەمی ماف پاراستینە بۆ دۆکانێ ئۆرا © 2026</p>
    </footer>

    <script>
        let count = 0;
        const btns = document.querySelectorAll('.buy-btn');
        const cartText = document.getElementById('cart-btn');

        btns.forEach(btn => {
            btn.addEventListener('click', () => {
                count++;
                cartText.innerText = `🛒 سەبەتە (${count})`;
                alert('هاتە زێدەکرن بۆ سەبەتێ!');
            });
        });

        document.getElementById('orderForm').addEventListener('submit', (e) => {
            e.preventDefault();
            alert('سۆپاس! داواکاریا تە هاتە وەرگرتن. دێ پەیوەندیێ ب تە کەین.');
        });
    </script>

</body>
</html>
<script>
    // 1. کۆدێ زێدەکرنا عەترا بۆ سەبەتێ
    let count = 0;
    const btns = document.querySelectorAll('.buy-btn');
    const cartText = document.getElementById('cart-btn');

    btns.forEach(btn => {
        btn.addEventListener('click', () => {
            count++;
            cartText.innerText = `🛒 سەبەتە (${count})`;
            alert('ب سەرکەفتی هاتە زێدەکرن بۆ سەبەتێ! ✅');
        });
    });

    // 2. کۆدێ واتساپێ (WhatsApp API)
    document.getElementById('orderForm').addEventListener('submit', function(e) {
        e.preventDefault();

        // لێرە ژمارا مۆبایلا خۆ بنڤیسە (ب کۆدێ دەولەتێ ڤە، بێ سفر)
        // بۆ نموونە بۆ عیراقێ: 964750xxxxxxx
        const myPhoneNumber = "9647501667907"; 

        // وەرگرتنا زانیاریان ژ فۆرمی
        const name = this.querySelectorAll('input')[0].value;
        const phone = this.querySelectorAll('input')[1].value;
        const address = this.querySelectorAll('input')[2].value;
        const payment = this.querySelector('select').value;

        // دروستکرنا نامێ بۆ واتساپێ
        const message = `سڵاو ئۆرا پۆرفیۆم، من داواکاریەکا نوو یا هەی:%0A%0A` + 
                        `👤 ناڤ: ${name}%0A` +
                        `📞 مۆبایل: ${phone}%0A` +
                        `📍 ناڤنیشان: ${address}%0A` +
                        `💳 شێوازێ پارەدانێ: ${payment}%0A` +
                        `🛍️ ژمارا عەتران: ${count}`;

        // ڤەکرنا لینکێ واتساپێ
        const whatsappURL = `https://api.whatsapp.com/send?phone=${myPhoneNumber}&text=${message}`;
        
        window.open(whatsappURL, '_blank');
    });
</body>
</html>
