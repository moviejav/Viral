<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Landing Page Video</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f7fa;
      color: #333;
    }

    .container {
      max-width: 900px;
      margin: auto;
      padding: 20px;
      text-align: center;
    }

    .hero {
      padding: 60px 20px;
      background: linear-gradient(135deg, #4facfe, #00f2fe);
      color: white;
    }

    .hero h1 {
      font-size: 32px;
      margin-bottom: 15px;
    }

    .hero p {
      font-size: 18px;
      margin-bottom: 30px;
    }

    .video-wrapper {
      position: relative;
      padding-bottom: 56.25%;
      height: 0;
      margin-bottom: 30px;
    }

    .video-wrapper iframe {
      position: absolute;
      width: 100%;
      height: 100%;
      left: 0;
      top: 0;
      border-radius: 10px;
    }

    .benefits {
      margin: 40px 0;
      text-align: left;
    }

    .benefits li {
      margin-bottom: 10px;
    }

    .cta-button {
      display: inline-block;
      padding: 15px 30px;
      background: #ff6b6b;
      color: white;
      text-decoration: none;
      border-radius: 8px;
      font-size: 18px;
      transition: 0.3s;
    }

    .cta-button:hover {
      background: #ff4b4b;
    }

    .footer {
      margin-top: 50px;
      font-size: 14px;
      color: #777;
    }
  </style>
</head>
<body>

  <section class="hero">
    <div class="container">
      <h1>Ubah Pengunjung Jadi Pembeli dengan Video yang Tepat</h1>
      <p>Sudah banyak yang lihat, tapi belum banyak yang beli? Saatnya ubah strategi kamu.</p>
    </div>
  </section>

  <div class="container">

    <!-- VIDEO -->
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/VIDEO_ID" 
              frameborder="0" 
              allowfullscreen>
      </iframe>
    </div>

    <!-- BENEFIT -->
    <ul class="benefits">
      <li>✔ Menarik perhatian dalam 3 detik pertama</li>
      <li>✔ Menjelaskan produk dengan jelas</li>
      <li>✔ Meningkatkan kepercayaan</li>
      <li>✔ Mendorong pembelian lebih cepat</li>
    </ul>

    <!-- CTA -->
    <a href="#" class="cta-button">Ambil Sekarang</a>

    <div class="footer">
      © 2026 Landing Page Kamu
    </div>

  </div>

</body>
</html>