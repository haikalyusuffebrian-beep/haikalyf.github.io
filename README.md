<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Biodataku</title>

  <!-- FONT AWESOME untuk ikon -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      padding: 20px;
      background: linear-gradient(135deg, #000000 0%, #670cc8 100%);
      color: #fff;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .container {
      max-width: 900px;
      width: 100%;
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(10px);
      border-radius: 20px;
      padding: 30px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
      display: grid;
      grid-template-columns: 1fr 2fr;
      gap: 30px;
      transition: transform 0.3s ease;
    }

    .container:hover {
      transform: translateY(-5px);
    }

    .sidebar {
      text-align: center;
    }

    .photo {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      object-fit: cover;
      border: 5px solid #fff;
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
      margin-bottom: 20px;
    }

    .sidebar h1 {
      font-size: 2em;
      margin: 10px 0;
      color: #fff;
    }

    .sidebar p {
      font-weight: 300;
      opacity: 0.9;
    }

    .main-content {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    section {
      background: rgba(255, 255, 255, 0.1);
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
      overflow: hidden;
    }

    h2 {
      margin: 0;
      font-size: 1.5em;
      color: #fff;
      border-bottom: 2px solid rgba(255, 255, 255, 0.5);
      padding: 15px 20px;
      cursor: pointer;
      user-select: none;
      background: rgba(255,255,255,0.1);
      transition: background 0.3s;
    }

    h2:hover {
      background: rgba(255,255,255,0.2);
    }

    .content {
      max-height: 0;
      overflow: hidden;
      opacity: 0;
      transition: all 0.5s ease;
      padding: 0 20px;
    }

    .content.show {
      max-height: 400px;
      opacity: 1;
      padding: 15px 20px;
    }

    ul {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    li {
      margin-bottom: 10px;
      padding: 5px 0;
      border-left: 3px solid #667eea;
      padding-left: 10px;
    }

    strong {
      color: #ffd86a;
    }

    a.link {
      color: #ffd86a;
      text-decoration: none;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: transform 0.2s;
    }

    a.link:hover {
      text-decoration: underline;
      transform: translateX(3px);
    }

    a.link i {
      font-size: 18px;
    }

    /* Warna logo */
    .fa-instagram {
      color: #000000;
    }

    .fa-tiktok {
      color: #000000;
    }

    @media (max-width: 768px) {
      .container {
        grid-template-columns: 1fr;
        gap: 20px;
      }
      .sidebar {
        order: -1;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="sidebar">
      <img src="WhatsApp Image 2025-10-28 at 16.13.06_5944ae15.jpg" alt="Foto Profil" class="photo">
      <h1>BiodataKuu</h1>
      <p>Biodata Singkat</p>
    </div>

    <div class="main-content">

      <!-- Informasi Pribadi -->
      <section>
        <h2>Informasi Pribadi</h2>
        <div class="content">
          <ul>
            <li><strong>Nama:</strong> Nur Haikal Yusuf Febrianto</li>
            <li><strong>TTL:</strong> Tangerang | Februari-26-2009</li>
            <li><strong>Email:</strong> haikalyusuffberian@gmail.com</li>
            <li><strong>Agama:</strong> Islam</li>
            <li><strong>Jenis kelamin:</strong> Laki-laki</li>
          </ul>
        </div>
      </section>

      <!-- Pendidikan -->
      <section>
        <h2>Pendidikan</h2>
        <div class="content">
          <ul>
            <li><strong>TK:</strong> TK Khoirunnisa Griya Asri (2014-2015)</li>
            <li><strong>SD:</strong> SDIT ATTAQWA 02 (2015-2021)</li>
            <li><strong>SMP:</strong> MTs ATTAQWA PUSAT PUTRA (2021-2024)</li>
            <li><strong>SMK:</strong> SMK TARUNA BANGSA (2024-Saat ini)</li>
          </ul>
        </div>
      </section>

      <!-- Media Sosial -->
      <section>
        <h2>Media Sosial</h2>
        <div class="content">
          <ul>
            <li>
              <a href="https://www.instagram.com/haikaaalyf?igsh=czA0dTJ1emw1Mjcz" class="link" target="_blank">
                <i class="fab fa-instagram"></i> Instagram
              </a>
            </li>
            <li>
              <a href="https://www.tiktok.com/@haikaalyf?_t=ZS-90vHf6PB7Rf&_r=1" class="link" target="_blank">
                <i class="fab fa-tiktok"></i> TikTok
              </a>
            </li>
          </ul>
        </div>
      </section>
       <!-- Informasi Pribadi -->
      <section>
        <h2>Hobby</h2>
        <div class="content">
          <ul>
       <li>
              <a href="https://www.tiktok.com/@haikaalyf?_t=ZS-90vHf6PB7Rf&_r=1" class="link" target="_blank">
              Bersepeda</a>
          </ul>
        </div>
      </section>

    </div>
  </div>

  <script>
    // Efek klik untuk buka/tutup
    const sections = document.querySelectorAll("section");
    sections.forEach(sec => {
      const title = sec.querySelector("h2");
      const content = sec.querySelector(".content");
      title.addEventListener("click", () => {
        content.classList.toggle("show");
      });
    });
  </script>
</body>
</html>
