# psppower63.github.io
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>PSP POWER63 CO., LTD.</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;700;800&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Kanit',sans-serif;
}

body{
    background:#f5f7fb;
    color:#222;
    line-height:1.6;
}

header{
    background:
    linear-gradient(rgba(0,0,0,.65),rgba(0,0,0,.65)),
    url('https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=1600&auto=format&fit=crop');
    background-size:cover;
    background-position:center;
    height:100vh;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:20px;
}

.hero{
    max-width:1000px;
}

.hero h1{
    font-size:64px;
    font-weight:800;
    margin-bottom:20px;
    line-height:1.2;
}

.hero p{
    font-size:24px;
    margin-bottom:15px;
}

.highlight{
    color:#ffb400;
    font-weight:700;
}

.phone{
    font-size:48px;
    font-weight:800;
    color:#ff3b3b;
    margin:25px 0;
    text-shadow:0 0 15px rgba(255,0,0,.4);
}

.open-time{
    font-size:22px;
    background:#ffb400;
    color:#111;
    display:inline-block;
    padding:10px 25px;
    border-radius:50px;
    font-weight:700;
}

.btn-group{
    margin-top:35px;
    display:flex;
    gap:20px;
    justify-content:center;
    flex-wrap:wrap;
}

.btn{
    padding:16px 35px;
    border-radius:50px;
    text-decoration:none;
    font-size:18px;
    font-weight:700;
    transition:.3s;
}

.btn-call{
    background:#ff3b3b;
    color:white;
}

.btn-line{
    background:#00c853;
    color:white;
}

.btn:hover{
    transform:translateY(-4px);
}

section{
    padding:90px 8%;
}

.section-title{
    text-align:center;
    margin-bottom:60px;
}

.section-title h2{
    font-size:42px;
    color:#0d2c54;
    margin-bottom:10px;
}

.section-title p{
    color:#666;
    font-size:18px;
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:30px;
}

.card{
    background:white;
    border-radius:20px;
    overflow:hidden;
    box-shadow:0 10px 30px rgba(0,0,0,.08);
    transition:.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card img{
    width:100%;
    height:240px;
    object-fit:cover;
}

.card-content{
    padding:30px;
}

.card-content h3{
    font-size:28px;
    color:#0d2c54;
    margin-bottom:15px;
}

.card-content ul{
    padding-left:20px;
}

.card-content li{
    margin-bottom:10px;
}

.why-us{
    background:#0d2c54;
    color:white;
}

.features{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:25px;
    margin-top:50px;
}

.feature{
    background:rgba(255,255,255,.08);
    padding:30px;
    border-radius:20px;
    text-align:center;
}

.feature h4{
    font-size:22px;
    margin-top:15px;
}

.contact{
    background:
    linear-gradient(rgba(0,0,0,.75),rgba(0,0,0,.75)),
    url('https://images.unsplash.com/photo-1517048676732-d65bc937f952?q=80&w=1600&auto=format&fit=crop');
    background-size:cover;
    background-position:center;
    color:white;
    text-align:center;
}

.contact h2{
    font-size:52px;
    margin-bottom:20px;
}

.contact-phone{
    font-size:60px;
    color:#ff3b3b;
    font-weight:800;
    margin:20px 0;
}

footer{
    background:#06172d;
    color:white;
    text-align:center;
    padding:25px;
}

.float-call{
    position:fixed;
    bottom:20px;
    right:20px;
    background:#ff3b3b;
    color:white;
    width:70px;
    height:70px;
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;
    text-decoration:none;
    font-size:28px;
    box-shadow:0 10px 25px rgba(0,0,0,.3);
    z-index:999;
}

@media(max-width:768px){

.hero h1{
    font-size:42px;
}

.phone{
    font-size:36px;
}

.contact-phone{
    font-size:42px;
}

.section-title h2{
    font-size:34px;
}

}
</style>
</head>

<body>

<header>
    <div class="hero">
        <h1>รับเหมาก่อสร้างครบวงจร<br>งานคุณภาพ จบครบในที่เดียว</h1>

        <p>
            รับสร้างบ้าน • รีโนเวท • ให้เช่ารถก่อสร้าง • ถมดิน • เต็นท์เช่า
        </p>

        <div class="phone">
            📞 082-330-8900
        </div>

        <div class="open-time">
            เปิดบริการทุกวัน 08.00 - 17.00 น.
        </div>

        <div class="btn-group">
            <a href="tel:0823308900" class="btn btn-call">โทรเลย</a>
            <a href="#" class="btn btn-line">LINE ติดต่อ</a>
        </div>
    </div>
</header>

<section>
    <div class="section-title">
        <h2>บริการของเรา</h2>
        <p>บริษัท พีเอสพี พาวเวอร์63 จำกัด</p>
    </div>

    <div class="services">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=1200&auto=format&fit=crop">

            <div class="card-content">
                <h3>🏠 รับสร้างบ้าน / รีโนเวท</h3>

                <ul>
                    <li>ออกแบบฟรี</li>
                    <li>ดำเนินการขออนุญาต</li>
                    <li>ควบคุมงานโดยมืออาชีพ</li>
                    <li>ดูแลตั้งแต่เริ่มจนเข้าอยู่</li>
                </ul>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=1200&auto=format&fit=crop">

            <div class="card-content">
                <h3>🚜 เช่ารถก่อสร้าง</h3>

                <ul>
                    <li>รถแบ็คโฮ</li>
                    <li>รถหกล้อ</li>
                    <li>รถเฮี๊ยบ</li>
                    <li>รายวัน / รายเดือน</li>
                    <li>พร้อมคนขับมืออาชีพ</li>
                </ul>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?q=80&w=1200&auto=format&fit=crop">

            <div class="card-content">
                <h3>🏞️ ถมดิน / ปรับพื้นที่</h3>

                <ul>
                    <li>ถมที่</li>
                    <li>บดอัดดิน</li>
                    <li>เคลียร์ริ่งพื้นที่</li>
                    <li>รื้อถอนอาคาร</li>
                </ul>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1511578314322-379afb476865?q=80&w=1200&auto=format&fit=crop">

            <div class="card-content">
                <h3>⛺ บริการเต็นท์เช่า</h3>

                <ul>
                    <li>เต็นท์งานพิธี</li>
                    <li>เต็นท์อีเวนต์</li>
                    <li>โต๊ะ เก้าอี้</li>
                    <li>พร้อมจัดส่งและติดตั้ง</li>
                </ul>
            </div>
        </div>

    </div>
</section>

<section class="why-us">

    <div class="section-title">
        <h2 style="color:white;">ทำไมต้องเลือกเรา</h2>
        <p style="color:#ddd;">บริการครบ จบในที่เดียว</p>
    </div>

    <div class="features">

        <div class="feature">
            <h4>✔ ประเมินราคาฟรี</h4>
        </div>

        <div class="feature">
            <h4>✔ ทีมงานมืออาชีพ</h4>
        </div>

        <div class="feature">
            <h4>✔ ส่งงานตรงเวลา</h4>
        </div>

        <div class="feature">
            <h4>✔ ราคาคุ้มค่า</h4>
        </div>

        <div class="feature">
            <h4>✔ ดูแลครบทุกขั้นตอน</h4>
        </div>

        <div class="feature">
            <h4>✔ เปิดบริการทุกวัน</h4>
        </div>

    </div>

</section>

<section class="contact">

    <h2>ติดต่อสอบถาม</h2>

    <p>บริษัท พีเอสพี พาวเวอร์63 จำกัด</p>

    <div class="contact-phone">
        082-330-8900
    </div>

    <p style="font-size:22px;">
        เปิดบริการทุกวัน 08.00 - 17.00 น.
    </p>

    <div class="btn-group">
        <a href="tel:0823308900" class="btn btn-call">โทรตอนนี้</a>
        <a href="#" class="btn btn-line">แชท LINE</a>
    </div>

</section>

<footer>
    © 2026 PSP POWER63 CO., LTD. ALL RIGHTS RESERVED
</footer>

<a href="tel:0823308900" class="float-call">
☎
</a>

</body>
</html>
