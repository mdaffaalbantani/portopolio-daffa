YPE html>
<html lang="id" data-bs-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Muhamad Daffa Albantani | Personal Portfolio</title>
<meta name="description" content="Portofolio Muhamad Daffa Albantani, mahasiswa Sistem Informasi Universitas Pamulang Serang: pengembangan website, digitalisasi bisnis, dan sistem informasi.">
<meta name="theme-color" content="#064E3B">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%2310B981'/%3E%3Ctext x='32' y='44' font-family='Arial' font-size='34' font-weight='700' text-anchor='middle' fill='%23fff'%3ED%3C/text%3E%3C/svg%3E">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,600;12..96,800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">

<script>
const SITE = {

  semester: "5",
  cv: "assets/project-cv.pdf",

  contact: {
    email:    "mdaffaalbantani234@gmail.com",          
    whatsapp: "085885604449",         
    github:   "https://github.com/mdaffaalbantani",         
    linkedin: "www.linkedin.com/in/muhamad-daffa-albantani-664261454",         
    location: "Indonesia",
    formEndpoint: ""   
  },

  typing: ["Web Developer", "Information Systems Student", "Business Administration", "Digital Business Enthusiast"],

  education: {
    school: "Universitas Pamulang Serang",
    major: "Sistem Informasi",
    yearStart: "2022",        
    yearEnd: "-",           
    notes: []              
  },

  skills: [
    { title: "Technical Skills", icon: "bi-code-slash", items: [
      ["HTML", 85], ["CSS", 80], ["JavaScript", 70], ["Bootstrap 5", 80], ["Responsive Web Design", 80],
      ["Supabase", 65], ["Database Management", 70], ["Microsoft Excel", 85], ["Data Analysis", 70]
    ]},
    { title: "Business Skills", icon: "bi-briefcase", items: [
      ["Business Administration", 85], ["Financial Administration", 80], ["Human Resources", 75],
      ["Payroll Management", 80], ["Standard Operating Procedure (SOP)", 80],
      ["Retail Operations", 90], ["Sales Reporting", 85]
    ]},
    { title: "Soft Skills", icon: "bi-people", items: [
      ["Communication", 85], ["Problem Solving", 80], ["Teamwork", 90], ["Leadership", 75], ["Time Management", 80]
    ]}
  ],

  projects: [
    {
      name: "PanenKita Website",
      image: "assets/project-pkm1.png",
      category: "Informasi & Penjualan", group: "Website", status: "PKM Project",
      description: "Website informasi dan penjualan hasil panen untuk SMKN 2 Pandeglang, Jurusan Agribisnis Tanaman Pangan dan Hortikultura.",
      details: [
        "Menyajikan informasi hasil panen",
        "Mendukung penjualan hasil panen",
        "Dikembangkan dalam kegiatan PKM Universitas Pamulang Serang pada 22 September 2026"
      ],
      tech: ["Website"],
      demo: "", github: ""
    },
    {
      name: "Website Point of sale restoran nasi kulit mbok gimah.",
      image: "assets/project-pointofsale.png",
      category: "customer serrvice", group: "Business System", status: "Concept Project",
      description: "Konsep website poin of sale untuk restoran nasi kulit mnok gimah mengolah data penjualan dan sales harian, bulanan sampai tahunan.",
      details: ["Pengelolaan data penualan", "pengolahan data sales", "membuat tampilan kasir dan dasboard penjualan"],
      tech: ["website"],
      demo: "", github: ""
       },
    {
      name: "Daboard Customer Relationship Management (CRM)",
      image: "assets/project-crm1.png",
      category: "CRM Pelanggan", group: "Business System", status: "Concept Project",
      description: "Konsep sistem CRM pelanggan untuk restoran Nasi Kulit Mbok Gimah, untuk membantu mengelola data pelanggan dan loyalitas.",
      details: ["Pengelolaan data pelanggan", "Program loyalitas", "Pemberian reward kepada pelanggan setia"],
      tech: ["Excel"],
      demo: "", github: ""
    },
    {
     name: "GO.TO MBOK GIMAH Website",
      image: "assets/project-mbok gimah.png",
      category: "Informasi & Penjualan", group: "Website", status: "Work project",
      description: "Website Pemesanan Restoran Nasi Kulit Mbok Gimah, untuk mempermudah pelanggan dalam melakukan pemesanan dan pembayaran secara onine.",
      details: [
        "Menyajikan menu dan restoran terdekat",
        "Pemesanan Qris yang otomatis dan colaboration dengan perushaan DOKU",
        "Evisiensi proses pesanan oline dan pembayaran"
      ],
      tech: ["Website"],
      demo: "", github: "" 
    },
    {

      name: "Sales Dashboard",
      image: "assets/project-salesdarboard.png",
      category: "Laporan Penjualan", group: "Dashboard", status: "In Development",
      description: "Dashboard laporan penjualan minuman dan jus untuk cabang Serang dan Cilegon menggunakan Microsoft Excel.",
      details: ["Rumus otomatis", "Rekap omzet", "Visualisasi data", "Mencakup cabang Serang dan Cilegon"],
      tech: ["Microsoft Excel", "Rumus Otomatis", "Visualisasi Data"],
      demo: "", github: ""
    }
  ],

  experience: [
    { company: "Matahari Department Store", role: "Sales Associate", duration: "5 Bulan", period: "", tasks: [] },
    { company: "Sixtyone", role: "Sales Associate", duration: "2 Tahun", period: "", tasks: [] },
    { company: "Eiger", role: "Retail Assistant (RA)", duration: "8 Bulan", period: "", tasks: [] },
    { company: "Mbok Gimah", role: "Management & Administration Project", duration: "6 Bulan", period: "", tasks: [
      "Administrasi keuangan",
      "Pengelolaan Human Resources",
      "Pembuatan payroll dan slip gaji",
      "Penyusunan Standard Operating Procedure (SOP)",
      "Mendukung pengelolaan operasional bisnis"
    ]}
  ]
};
</script>

<style>
:root{
  --bg:#04251d; --section:#093327; --card:#17926d; --accent:#2da27b;
  --text:#FFFFFF; --text-2:rgba(255,255,255,.9); --line:rgba(255,255,255,.18);
  --font-head:'Bricolage Grotesque', system-ui, sans-serif;
  --nav-h:72px;
}
[data-bs-theme="dark"]{
  --bs-body-bg:var(--bg); --bs-body-color:var(--text); --bs-emphasis-color:#fff;
  --bs-secondary-color:var(--text-2); --bs-heading-color:#fff;
  --bs-link-color:#fff; --bs-link-color-rgb:255,255,255;
  --bs-link-hover-color:#fff; --bs-link-hover-color-rgb:255,255,255;
  --bs-border-color:var(--line);
  --bs-body-font-family:'Plus Jakarta Sans', system-ui, sans-serif;
}
html{scroll-padding-top:var(--nav-h)}
body{line-height:1.7; overflow-x:hidden}
h1,h2,h3,h4,.brand{font-family:var(--font-head); letter-spacing:-.015em}
a{text-decoration:none}
::selection{background:var(--accent); color:#fff}
:focus-visible{outline:3px solid #fff; outline-offset:3px}
section{padding:96px 0}
.alt{background:var(--section)}
.section-title{font-size:clamp(2rem,4.5vw,3rem); font-weight:800; margin-bottom:.5rem}
.section-sub{color:var(--text-2); max-width:60ch; margin-bottom:2.75rem}

.navbar{background:rgba(4,63,48,.78); backdrop-filter:blur(12px); -webkit-backdrop-filter:blur(12px); border-bottom:1px solid transparent; min-height:var(--nav-h); transition:background .3s,border-color .3s}
.navbar.scrolled{background:rgba(4,63,48,.97); border-color:var(--line)}
.brand{font-size:1.6rem; font-weight:800; color:#fff; letter-spacing:.04em}
.brand:hover{color:#fff}
.brand span{display:inline-block; width:10px; height:10px; border-radius:50%; background:var(--accent); margin-left:5px}
.navbar .nav-link{color:#fff; font-weight:500; font-size:.95rem; padding:.45rem .75rem!important; border-radius:50px; transition:background .25s}
.navbar .nav-link:hover{background:rgba(16,185,129,.4); color:#fff}
.navbar .nav-link.active{background:var(--accent); color:#fff; font-weight:700}
.navbar-toggler{border:1px solid var(--line); color:#fff; font-size:1.6rem; line-height:1; padding:.35rem .6rem}
@media (max-width:991.98px){
  .navbar-collapse{max-height:calc(100vh - var(--nav-h)); overflow-y:auto}
  .navbar .nav-link{padding:.7rem 1rem!important; margin-top:.25rem}
}

.btn{border-radius:50px; font-weight:700; padding:.75rem 1.5rem; transition:transform .25s,background-color .25s,box-shadow .25s}
.btn-emerald,.btn-ghost{color:#fff}
.btn-emerald{background:var(--accent); border:1px solid var(--accent); text-shadow:0 1px 2px rgba(0,0,0,.25)}
.btn-ghost{background:transparent; border:1px solid rgba(255,255,255,.55)}
.btn-emerald:hover,.btn-emerald:active,.btn-emerald:focus-visible{background:#0b412f!important; border-color:#fff!important; color:#fff!important; transform:translateY(-3px); box-shadow:0 10px 24px rgba(0,0,0,.25)}
.btn-ghost:hover,.btn-ghost:active,.btn-ghost:focus-visible{background:rgba(16,185,129,.35)!important; border-color:#fff!important; color:#fff!important; transform:translateY(-3px)}
.btn-sm{padding:.45rem 1rem}
.btn:disabled{color:#fff}
.social{display:flex; gap:.75rem; flex-wrap:wrap}
.social a{width:46px; height:46px; border-radius:50%; display:grid; place-items:center; border:1px solid var(--line); background:rgba(255,255,255,.07); color:#fff; font-size:1.2rem; transition:.25s}
.social a:hover{background:var(--accent); transform:translateY(-4px); color:#fff}

.hero{min-height:100vh; display:flex; align-items:center; padding:calc(var(--nav-h) + 48px) 0 72px; background:radial-gradient(ellipse 60% 65% at 82% 45%, rgba(16,185,129,.28), transparent 70%), var(--bg)}
.hello{font-size:1.35rem; margin-bottom:.5rem; font-weight:500}
.hero h1{font-size:clamp(2.5rem,6.2vw,4.9rem); font-weight:800; line-height:1.02; text-transform:uppercase; margin-bottom:1.25rem}
.typing-line{font-family:var(--font-head); font-size:clamp(1.25rem,3vw,1.9rem); font-weight:600; min-height:1.7em; display:flex; align-items:center}
.cursor{display:inline-block; width:3px; height:1.15em; background:var(--accent); margin-left:5px; animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.roles{font-weight:600; border-left:4px solid var(--accent); padding-left:14px; margin:.75rem 0 1.25rem}
.hero-desc{color:var(--text-2); max-width:58ch}
.photo-wrap{position:relative; width:min(100%,390px); margin-inline:auto}
.photo-wrap::before{content:""; position:absolute; inset:0; border:2px solid var(--accent); border-radius:195px 195px 28px 28px; transform:translate(18px,18px)}
.photo-wrap img{position:relative; display:block; width:100%; height:auto; aspect-ratio:4/5; object-fit:cover; object-position:center top; border-radius:195px 195px 28px 28px; background:var(--card); border:1px solid var(--line)}
.intro{animation:rise .8s cubic-bezier(.2,.7,.2,1) both}
.d1{animation-delay:.1s}.d2{animation-delay:.2s}.d3{animation-delay:.3s}.d4{animation-delay:.4s}
@keyframes rise{from{opacity:0; transform:translateY(24px)}to{opacity:1; transform:none}}

.box{background:var(--card); border:1px solid var(--line); border-radius:20px; padding:1.75rem; height:100%; transition:transform .3s,border-color .3s,box-shadow .3s}
.box:hover{transform:translateY(-6px); border-color:var(--accent); box-shadow:0 18px 38px rgba(0,0,0,.25)}
.icon{flex:0 0 48px; width:48px; height:48px; border-radius:14px; background:var(--accent); display:grid; place-items:center; font-size:1.35rem}
.info{display:flex; gap:1rem; align-items:flex-start; padding:1.25rem}
.info small{display:block; color:var(--text-2)}
.info strong{font-weight:700; line-height:1.45; display:block; overflow-wrap:anywhere}
.about-text{font-size:1.15rem; line-height:1.85}


.skill{margin-top:1.15rem}
.skill-head{display:flex; justify-content:space-between; gap:1rem; font-weight:600; font-size:.93rem; margin-bottom:.4rem; line-height:1.4}
.track{height:9px; border-radius:20px; background:rgba(0,0,0,.28); overflow:hidden}
.fill{height:100%; width:0; border-radius:20px; background:linear-gradient(90deg,var(--accent),#0c3122); transition:width 1.2s cubic-bezier(.2,.7,.2,1)}

.filters{display:flex; flex-wrap:wrap; gap:.5rem; margin-bottom:2rem}
.filters .btn.active{background:var(--accent); border-color:var(--accent); color:#fff}
.project{padding:0; overflow:hidden; display:flex; flex-direction:column}
.thumb{aspect-ratio:16/10; overflow:hidden; background:#043F30}
.thumb img{width:100%; height:100%; object-fit:cover; transition:transform .5s}
.project:hover .thumb img{transform:scale(1.05)}
.project-body{padding:1.4rem; display:flex; flex-direction:column; flex:1; gap:.75rem}
.project h3{font-size:1.35rem; font-weight:800; margin:0}
.project p{color:var(--text-2); margin:0; font-size:.95rem}
.meta{display:flex; flex-wrap:wrap; gap:.4rem; align-items:center}
.tag{font-size:.76rem; font-weight:600; padding:.2rem .7rem; border-radius:50px; border:1px solid var(--line); background:rgba(0,0,0,.18)}
.status{background:var(--accent); border-color:var(--accent); text-shadow:0 1px 2px rgba(0,0,0,.3)}
.status.concept{background:transparent; border:1px dashed #fff}
.actions{display:flex; flex-wrap:wrap; gap:.5rem; margin-top:auto; padding-top:.5rem}

.timeline{list-style:none; padding:0; margin:0; position:relative; max-width:860px}
.timeline::before{content:""; position:absolute; left:11px; top:8px; bottom:8px; width:2px; background:rgba(255,255,255,.28)}
.timeline > li{position:relative; padding:0 0 1.5rem 48px}
.timeline > li::before{content:""; position:absolute; left:3px; top:30px; width:18px; height:18px; border-radius:50%; background:var(--accent); border:3px solid #fff}
.timeline h3{font-size:1.35rem; font-weight:800; margin-bottom:.15rem}
.timeline ul{margin:1rem 0 0; padding-left:1.15rem}
.timeline ul li::marker{color:var(--accent)}

.edu-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(150px,1fr)); gap:1rem; margin-top:1.5rem}
.edu-grid div{border-top:2px solid var(--accent); padding-top:.65rem}
.edu-grid small{display:block; color:var(--text-2)}

.contact-item{display:flex; gap:1rem; align-items:center; padding:1rem; border:1px solid var(--line); border-radius:16px; margin-bottom:.8rem; color:#fff; background:rgba(255,255,255,.04); transition:.25s}
a.contact-item:hover{background:var(--card); border-color:var(--accent); transform:translateX(6px); color:#fff}
.contact-item small{display:block; color:var(--text-2)}
.contact-item span:last-child{min-width:0; overflow-wrap:anywhere}
.form-label{font-weight:600}
.form-control{background:rgba(0,0,0,.2); border:1px solid rgba(255,255,255,.35); color:#fff; border-radius:12px; padding:.75rem 1rem}
.form-control:focus{background:rgba(0,0,0,.28); color:#fff; border-color:#fff; box-shadow:0 0 0 .22rem rgba(16,185,129,.55)}
.form-control::placeholder{color:rgba(255,255,255,.65)}
.form-control:-webkit-autofill{-webkit-text-fill-color:#fff; transition:background-color 9999s}
.was-validated .form-control:invalid,.form-control.is-invalid{border-color:#FCA5A5; border-width:2px}
.invalid-feedback{color:#fff; font-weight:600}
#formStatus{border:1px solid #fff; border-radius:14px; background:rgba(0,0,0,.22); padding:1rem; margin-top:1rem}

footer{background:#043F30; border-top:1px solid var(--line); padding:64px 0 28px}
.footer-nav{display:flex; flex-wrap:wrap; gap:.5rem 1.4rem}
.footer-nav a:hover{text-decoration:underline; text-decoration-color:var(--accent); text-underline-offset:6px; text-decoration-thickness:2px}
.modal-content{background:var(--section); border:1px solid var(--line); border-radius:20px; overflow:hidden}
.modal-header,.modal-footer{border-color:var(--line)}
.modal-body img{width:100%; border-radius:14px; aspect-ratio:16/10; object-fit:cover}
.toast{--bs-toast-bg:var(--card); --bs-toast-color:#fff; border:1px solid #fff}
#toTop{position:fixed; right:20px; bottom:20px; width:50px; height:50px; border-radius:50%; padding:0; z-index:1020; opacity:0; visibility:hidden}
#toTop.on{opacity:1; visibility:visible}

.js .reveal{opacity:0; transform:translateY(26px); transition:opacity .7s,transform .7s}
.js .reveal.visible{opacity:1; transform:none}

@media (max-width:767.98px){
  section{padding:68px 0}
  .box{padding:1.35rem}
  .project{padding:0}
  .hero-actions .btn{flex:1 1 100%}
  .photo-wrap{width:min(78%,320px)}
  footer{padding-bottom:90px}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important; transition:none!important; scroll-behavior:auto!important}
  .js .reveal{opacity:1; transform:none}
}
</style>
</head>
<body>

<nav class="navbar navbar-expand-lg fixed-top" id="navbar" aria-label="Navigasi utama">
  <div class="container">
    <a class="brand" href="#home">DAFFA<span aria-hidden="true"></span></a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu" aria-controls="menu" aria-expanded="false" aria-label="Buka menu">
      <i class="bi bi-list" aria-hidden="true"></i>
    </button>
    <div class="collapse navbar-collapse" id="menu">
      <ul class="navbar-nav ms-auto gap-lg-1 py-2 py-lg-0">
        <li class="nav-item"><a class="nav-link active" href="#home">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#about">About Me</a></li>
        <li class="nav-item"><a class="nav-link" href="#skills">Skills</a></li>
        <li class="nav-item"><a class="nav-link" href="#portfolio">Portfolio</a></li>
        <li class="nav-item"><a class="nav-link" href="#experience">Experience</a></li>
        <li class="nav-item"><a class="nav-link" href="#education">Education</a></li>
        <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
      </ul>
    </div>
  </div>
</nav>

<main>
<noscript><p style="padding:100px 20px 0">Aktifkan JavaScript untuk melihat seluruh isi portofolio ini.</p></noscript>

<section class="hero" id="home">
  <div class="container">
    <div class="row align-items-center gy-5 gx-lg-5">
      <div class="col-lg-7">
        <p class="hello intro">Hello, I'm</p>
        <h1 class="intro d1">Muhamad Daffa Albantani</h1>
        <div class="typing-line intro d2" aria-hidden="true"><span id="typed">Web Developer</span><span class="cursor"></span></div>
        <p class="roles intro d2">Information Systems Student | Web Developer | Business Administration</p>
        <p class="hero-desc intro d3">Saya adalah mahasiswa Sistem Informasi yang memiliki ketertarikan pada pengembangan website, digitalisasi bisnis, pengolahan data, serta pengembangan sistem informasi untuk membantu meningkatkan efisiensi operasional dan pengelolaan bisnis.</p>
        <div class="hero-actions d-flex flex-wrap gap-3 my-4 intro d4">
          <a class="btn btn-emerald" id="cvButton" href="assets/cv.pdf" download="CV-Muhamad-Daffa-Albantani.pdf"><i class="bi bi-download me-2" aria-hidden="true"></i>Download CV</a>
          <a class="btn btn-ghost" href="#portfolio"><i class="bi bi-grid me-2" aria-hidden="true"></i>View My Projects</a>
        </div>
        <div class="social intro d4" data-social></div>
      </div>
      <div class="col-lg-5 intro d2">
        <div class="photo-wrap">
          <!-- GANTI FOTO: timpa file foto-profil.jpg dengan foto Anda (rasio ideal 4:5) -->
          <img src="foto-profil.jpg" alt="Foto profil Muhamad Daffa Albantani" width="800" height="1000">
        </div>
      </div>
    </div>
  </div>
</section>

<section class="alt" id="about">
  <div class="container">
    <div class="row g-4 g-lg-5">
      <div class="col-lg-5 reveal">
        <h2 class="section-title">About Me</h2>
        <p class="about-text mt-3">Saya merupakan mahasiswa semester <span data-semester>5</span> Program Studi Sistem Informasi Universitas Pamulang Serang. Saya memiliki pengalaman dalam bidang retail, administrasi, pengelolaan operasional bisnis, serta pengembangan sistem digital. Saya tertarik menggabungkan kemampuan teknologi informasi dan pemahaman bisnis untuk menciptakan solusi yang efektif, sederhana, dan bermanfaat.</p>
        <p class="meta mt-4"><span class="tag">Web Developer</span><span class="tag">Information Systems Student</span><span class="tag">Business Administration</span><span class="tag">Digital Business Enthusiast</span></p>
      </div>
      <div class="col-lg-7">
        <div class="row g-3">
          <div class="col-sm-6 reveal"><div class="box info"><span class="icon"><i class="bi bi-person" aria-hidden="true"></i></span><div><small>Nama lengkap</small><strong>Muhamad Daffa Albantani</strong></div></div></div>
          <div class="col-sm-6 reveal"><div class="box info"><span class="icon"><i class="bi bi-bank" aria-hidden="true"></i></span><div><small>Institusi</small><strong>Universitas Pamulang Serang</strong></div></div></div>
          <div class="col-sm-6 reveal"><div class="box info"><span class="icon"><i class="bi bi-pc-display" aria-hidden="true"></i></span><div><small>Program studi</small><strong>Sistem Informasi</strong></div></div></div>
          <div class="col-sm-6 reveal"><div class="box info"><span class="icon"><i class="bi bi-calendar3" aria-hidden="true"></i></span><div><small>Semester</small><strong>Semester <span data-semester>5</span></strong></div></div></div>
          <div class="col-sm-6 reveal"><div class="box info"><span class="icon"><i class="bi bi-lightbulb" aria-hidden="true"></i></span><div><small>Bidang ketertarikan</small><strong>Pengembangan website, digitalisasi bisnis, pengolahan data, sistem informasi</strong></div></div></div>
          <div class="col-sm-6 reveal"><div class="box info"><span class="icon"><i class="bi bi-briefcase" aria-hidden="true"></i></span><div><small>Pengalaman kerja</small><strong>Retail dan administrasi di Matahari, Sixtyone, Eiger, dan Mbok Gimah</strong></div></div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="container">
    <h2 class="section-title reveal">Skills</h2>
    <p class="section-sub reveal">Persentase merupakan penilaian pribadi atas tingkat kemampuan, bukan sertifikasi resmi.</p>
    <div class="row g-4" id="skillList"></div>
  </div>
</section>

<section class="alt" id="portfolio">
  <div class="container">
    <h2 class="section-title reveal">My Projects</h2>
    <p class="section-sub reveal">Proyek website, sistem bisnis, dan dashboard. Label pada tiap kartu menunjukkan statusnya.</p>
    <div class="filters reveal" id="filters" role="group" aria-label="Filter kategori project"></div>
    <div class="row g-4" id="projectList"></div>
  </div>
</section>

<section id="experience">
  <div class="container">
    <h2 class="section-title reveal">Work Experience</h2>
    <p class="section-sub reveal">Perjalanan kerja di bidang retail, administrasi, dan pengelolaan bisnis.</p>
    <ol class="timeline" id="experienceList"></ol>
  </div>
</section>

<section class="alt" id="education">
  <div class="container">
    <h2 class="section-title reveal">Education</h2>
    <p class="section-sub reveal">Pendidikan yang sedang saya tempuh.</p>
    <div id="educationCard" class="reveal"></div>
  </div>
</section>

<section id="contact">
  <div class="container">
    <h2 class="section-title reveal">Let's Work Together</h2>
    <p class="section-sub reveal">Terbuka untuk kolaborasi, peluang kerja, pengembangan website, digitalisasi bisnis, dan proyek sistem informasi.</p>
    <div class="row g-4">
      <div class="col-lg-5 reveal" id="contactList"></div>
      <div class="col-lg-7 reveal">
        <div class="box">
          <form id="contactForm" novalidate>
            <div class="row g-3">
              <div class="col-md-6">
                <label class="form-label" for="name">Nama</label>
                <input class="form-control" id="name" name="name" autocomplete="name" placeholder="Nama Anda" required>
                <div class="invalid-feedback">Isi nama Anda.</div>
              </div>
              <div class="col-md-6">
                <label class="form-label" for="email">Email</label>
                <input class="form-control" id="email" name="email" type="email" autocomplete="email" placeholder="Email Anda" required pattern="[^@\s]+@[^@\s]+\.[^@\s]{2,}">
                <div class="invalid-feedback">Isi alamat email yang valid.</div>
              </div>
              <div class="col-12">
                <label class="form-label" for="subject">Subject</label>
                <input class="form-control" id="subject" name="subject" placeholder="Topik pesan" required>
                <div class="invalid-feedback">Isi subject pesan.</div>
              </div>
              <div class="col-12">
                <label class="form-label" for="message">Pesan</label>
                <textarea class="form-control" id="message" name="message" rows="5" placeholder="Tulis pesan Anda (minimal 10 karakter)" required minlength="10"></textarea>
                <div class="invalid-feedback">Pesan minimal 10 karakter.</div>
              </div>
              <div class="col-12">
                <button class="btn btn-emerald" type="submit" id="sendButton"><i class="bi bi-send me-2" aria-hidden="true"></i>Send Message</button>
              </div>
            </div>
          </form>
          <div id="formStatus" role="status" aria-live="polite" hidden></div>
        </div>
      </div>
    </div>
  </div>
</section>
</main>

<footer>
  <div class="container">
    <div class="row g-4">
      <div class="col-lg-5">
        <h2 class="h3 fw-bold">Muhamad Daffa Albantani</h2>
        <p class="mb-2">Personal Portfolio Website</p>
        <p class="mb-0" style="color:var(--text-2)">"Building Digital Solutions Through Technology and Creativity."</p>
      </div>
      <nav class="col-lg-4" aria-label="Navigasi cepat">
        <h3 class="h5 fw-bold mb-3">Navigasi cepat</h3>
        <div class="footer-nav">
          <a href="#home">Home</a><a href="#about">About Me</a><a href="#skills">Skills</a><a href="#portfolio">Portfolio</a><a href="#experience">Experience</a><a href="#education">Education</a><a href="#contact">Contact</a>
        </div>
      </nav>
      <div class="col-lg-3">
        <h3 class="h5 fw-bold mb-3">Media sosial</h3>
        <div class="social" data-social></div>
      </div>
    </div>
    <hr class="my-4">
    <p class="text-center mb-0">&copy; <span id="year"></span> Muhamad Daffa Albantani. All rights reserved.</p>
  </div>
</footer>

<button class="btn btn-emerald" id="toTop" type="button" aria-label="Kembali ke atas"><i class="bi bi-arrow-up fs-5" aria-hidden="true"></i></button>

<div class="modal fade" id="projectModal" tabindex="-1" aria-labelledby="modalTitle" aria-hidden="true">
  <div class="modal-dialog modal-lg modal-dialog-centered modal-dialog-scrollable">
    <div class="modal-content">
      <div class="modal-header">
        <h2 class="modal-title h4 fw-bold" id="modalTitle"></h2>
        <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal" aria-label="Tutup"></button>
      </div>
      <div class="modal-body" id="modalBody"></div>
      <div class="modal-footer" id="modalFooter"></div>
    </div>
  </div>
</div>

<div class="toast-container position-fixed bottom-0 start-50 translate-middle-x p-3">
  <div class="toast" id="toast" role="status" aria-live="polite"><div class="d-flex"><div class="toast-body" id="toastText"></div><button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Tutup"></button></div></div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script>
(() => {
  const $  = (s, el = document) => el.querySelector(s);
  const $$ = (s, el = document) => [...el.querySelectorAll(s)];
  const esc = v => String(v).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
  const reduceMotion = matchMedia('(prefers-reduced-motion: reduce)').matches;
  const C = SITE.contact;

  const toast = text => {
    $('#toastText').textContent = text;
    bootstrap.Toast.getOrCreateInstance($('#toast'), { delay: 4000 }).show();
  };
  let wa = C.whatsapp.replace(/\D/g, '');
  if (wa.startsWith('0')) wa = '62' + wa.slice(1);
  const web = u => !u ? '' : /^https?:\/\//i.test(u) ? u : 'https://' + u;
  const channels = [
    { name: 'Email',    icon: 'bi-envelope', url: C.email ? 'mailto:' + C.email : '', text: C.email },
    { name: 'WhatsApp', icon: 'bi-whatsapp', url: wa ? 'https://wa.me/' + wa : '',    text: C.whatsapp },
    { name: 'GitHub',   icon: 'bi-github',   url: web(C.github),   text: C.github.replace(/^https?:\/\//, '') },
    { name: 'LinkedIn', icon: 'bi-linkedin', url: web(C.linkedin), text: C.linkedin.replace(/^https?:\/\/(www\.)?/, '') }
  ];
  const linkAttr = c => !c.url ? `href="#" data-empty="${c.name}"`
    : `href="${esc(c.url)}"${c.url.startsWith('http') ? ' target="_blank" rel="noopener noreferrer"' : ''}`;

  $$('[data-social]').forEach(el => el.innerHTML = channels.map(c =>
    `<a ${linkAttr(c)} aria-label="${c.name}" title="${c.name}"><i class="bi ${c.icon}" aria-hidden="true"></i></a>`).join(''));

  $('#contactList').innerHTML = channels.map(c =>
    `<a class="contact-item" ${linkAttr(c)}><span class="icon"><i class="bi ${c.icon}" aria-hidden="true"></i></span><span><small>${c.name}</small>${esc(c.text || 'Belum diisi')}</span></a>`).join('')
    + `<div class="contact-item"><span class="icon"><i class="bi bi-geo-alt" aria-hidden="true"></i></span><span><small>Lokasi</small>${esc(C.location)}</span></div>`;

  document.addEventListener('click', e => {
    const empty = e.target.closest('[data-empty]');
    if (empty) { e.preventDefault(); toast(`Link ${empty.dataset.empty} belum diisi.`); }
  });

  /* ---------- CV ---------- */
  const cv = $('#cvButton');
  if (SITE.cv) cv.href = SITE.cv;
  else cv.addEventListener('click', e => { e.preventDefault(); toast('File CV belum tersedia.'); });

  $$('[data-semester]').forEach(el => el.textContent = SITE.semester);
  $('#year').textContent = new Date().getFullYear();

  /* ---------- Skills ---------- */
  $('#skillList').innerHTML = SITE.skills.map(group => `
    <div class="col-lg-4 reveal"><div class="box">
      <div class="d-flex align-items-center gap-3 mb-4"><span class="icon"><i class="bi ${esc(group.icon)}" aria-hidden="true"></i></span><h3 class="h4 fw-bold mb-0">${esc(group.title)}</h3></div>
      ${group.items.map(([name, value]) => {
        const v = Math.max(0, Math.min(100, Number(value) || 0));
        return `<div class="skill"><div class="skill-head"><span>${esc(name)}</span><span>${v}%</span></div>
          <div class="track" role="progressbar" aria-label="${esc(name)}" aria-valuenow="${v}" aria-valuemin="0" aria-valuemax="100"><div class="fill" data-value="${v}"></div></div></div>`;
      }).join('')}
    </div></div>`).join('');

  /* ---------- Projects ---------- */
  const statusTag = s => `<span class="tag status${/concept/i.test(s) ? ' concept' : ''}">${esc(s)}</span>`;
  const techTags = list => list.map(t => `<span class="tag">${esc(t)}</span>`).join('');
  const external = (url, label, icon) => url
    ? `<a class="btn btn-ghost btn-sm" href="${esc(web(url))}" target="_blank" rel="noopener noreferrer"><i class="bi ${icon} me-1" aria-hidden="true"></i>${label}</a>` : '';
  const links = p => external(p.demo, 'Live Demo', 'bi-box-arrow-up-right') + external(p.github, 'GitHub', 'bi-github');

  $('#projectList').innerHTML = SITE.projects.map((p, i) => `
    <div class="col-md-6 col-xl-4 project-col reveal" data-group="${esc(p.group)}">
      <article class="box project">
        <div class="thumb"><img src="${esc(p.image)}" alt="Thumbnail ${esc(p.name)}" width="800" height="500" loading="lazy"></div>
        <div class="project-body">
          <div class="meta">${statusTag(p.status)}<span class="tag">${esc(p.category)}</span></div>
          <h3>${esc(p.name)}</h3>
          <p>${esc(p.description)}</p>
          <div class="meta" aria-label="Teknologi dan fitur utama">${techTags(p.tech)}</div>
          <div class="actions"><button type="button" class="btn btn-emerald btn-sm" data-project="${i}">View Details</button>${links(p)}</div>
        </div>
      </article>
    </div>`).join('');

  const groups = ['All', ...new Set(SITE.projects.map(p => p.group))];
  $('#filters').innerHTML = groups.map((g, i) =>
    `<button type="button" class="btn btn-ghost btn-sm${i ? '' : ' active'}" aria-pressed="${!i}" data-filter="${esc(g)}">${esc(g)}</button>`).join('');
  $('#filters').addEventListener('click', e => {
    const btn = e.target.closest('[data-filter]');
    if (!btn) return;
    $$('#filters .btn').forEach(b => { b.classList.toggle('active', b === btn); b.setAttribute('aria-pressed', b === btn); });
    $$('.project-col').forEach(col => {
      const show = btn.dataset.filter === 'All' || col.dataset.group === btn.dataset.filter;
      col.classList.toggle('d-none', !show);
      if (show) col.classList.add('visible');
    });
    updateScroll();
  });

  $('#projectList').addEventListener('click', e => {
    const btn = e.target.closest('[data-project]');
    if (!btn) return;
    const p = SITE.projects[btn.dataset.project];
    $('#modalTitle').textContent = p.name;
    $('#modalBody').innerHTML = `
      <img src="${esc(p.image)}" alt="Thumbnail ${esc(p.name)}">
      <div class="meta my-3">${statusTag(p.status)}<span class="tag">${esc(p.category)}</span></div>
      <p>${esc(p.description)}</p>
      <h3 class="h5 fw-bold">Fitur dan rincian</h3>
      <ul>${p.details.map(d => `<li>${esc(d)}</li>`).join('')}</ul>
      <h3 class="h5 fw-bold">Teknologi</h3>
      <div class="meta">${techTags(p.tech)}</div>`;
    $('#modalFooter').innerHTML = links(p) + '<button type="button" class="btn btn-emerald btn-sm" data-bs-dismiss="modal">Tutup</button>';
    bootstrap.Modal.getOrCreateInstance($('#projectModal')).show();
  });
  $('#experienceList').innerHTML = SITE.experience.map(x => `
    <li class="reveal"><div class="box">
      <div class="d-flex flex-wrap justify-content-between align-items-start gap-2">
        <div><h3>${esc(x.company)}</h3><p class="mb-0">${esc(x.role)}</p></div>
        <div class="meta"><span class="tag status">${esc(x.duration)}</span>${x.period ? `<span class="tag">${esc(x.period)}</span>` : ''}</div>
      </div>
      ${x.tasks.length ? `<ul>${x.tasks.map(t => `<li>${esc(t)}</li>`).join('')}</ul>` : ''}
    </div></li>`).join('');
  const E = SITE.education;
  $('#educationCard').innerHTML = `
    <div class="box">
      <div class="d-flex gap-3 align-items-center"><span class="icon"><i class="bi bi-mortarboard" aria-hidden="true"></i></span>
        <div><h3 class="h4 fw-bold mb-0">${esc(E.school)}</h3><p class="mb-0">Program Studi: ${esc(E.major)}</p></div></div>
      <div class="edu-grid">
        <div><small>Semester</small><strong>${esc(SITE.semester)}</strong></div>
        <div><small>Tahun masuk</small><strong>${esc(E.yearStart || 'Belum diisi')}</strong></div>
        <div><small>Tahun kelulusan</small><strong>${esc(E.yearEnd || 'Belum diisi')}</strong></div>
      </div>
      ${E.notes.length ? `<ul class="mt-3 mb-0">${E.notes.map(n => `<li>${esc(n)}</li>`).join('')}</ul>` : ''}
    </div>`;
  const typed = $('#typed');
  if (!reduceMotion && SITE.typing.length) {
    let word = 0, len = 0, deleting = false;
    typed.textContent = '';
    (function tick() {
      const text = SITE.typing[word];
      len += deleting ? -1 : 1;
      typed.textContent = text.slice(0, len);
      let wait = deleting ? 35 : 75;
      if (!deleting && len === text.length) { deleting = true; wait = 1600; }
      else if (deleting && len === 0) { deleting = false; word = (word + 1) % SITE.typing.length; wait = 350; }
      setTimeout(tick, wait);
    })();
  }
  const show = el => { el.classList.add('visible'); $$('.fill', el).forEach(f => f.style.width = f.dataset.value + '%'); };
  if ('IntersectionObserver' in window) {
    document.documentElement.classList.add('js');
    const observer = new IntersectionObserver(entries => entries.forEach(en => {
      if (en.isIntersecting) { show(en.target); observer.unobserve(en.target); }
    }), { threshold: 0.08 });
    $$('.reveal').forEach(el => observer.observe(el));
  } else $$('.reveal').forEach(show);

  const navLinks = $$('#menu .nav-link');
  const sections = navLinks.map(a => $(a.getAttribute('href')));
  function updateScroll() {
    const y = window.scrollY;
    $('#navbar').classList.toggle('scrolled', y > 20);
    $('#toTop').classList.toggle('on', y > 500);
    let current = 0;
    sections.forEach((s, i) => { if (s.getBoundingClientRect().top <= window.innerHeight * 0.35) current = i; });
    if (window.innerHeight + y >= document.documentElement.scrollHeight - 4) current = sections.length - 1;
    navLinks.forEach((a, i) => {
      a.classList.toggle('active', i === current);
      i === current ? a.setAttribute('aria-current', 'page') : a.removeAttribute('aria-current');
    });
  }
  addEventListener('scroll', updateScroll, { passive: true });
  addEventListener('resize', updateScroll);
  updateScroll();
  $('#toTop').addEventListener('click', () => window.scrollTo({ top: 0, behavior: reduceMotion ? 'auto' : 'smooth' }));

  navLinks.concat($('.brand')).forEach(a => a.addEventListener('click', () => {
    const menu = $('#menu');
    if (menu.classList.contains('show')) bootstrap.Collapse.getOrCreateInstance(menu).hide();
  }));
  const form = $('#contactForm'), status = $('#formStatus'), send = $('#sendButton');
  const report = text => { status.textContent = text; status.hidden = false; };
  form.addEventListener('input', () => status.hidden = true);
  form.addEventListener('submit', async e => {
    e.preventDefault();
    status.hidden = true;
    $$('.form-control', form).forEach(f => f.value = f.value.trim());
    form.classList.add('was-validated');
    if (!form.checkValidity()) { $('.form-control:invalid', form).focus(); return; }
    const data = Object.fromEntries(new FormData(form));

    if (C.formEndpoint) {
      send.disabled = true;
      report('Mengirim pesan...');
      try {
        const res = await fetch(C.formEndpoint, { method: 'POST', headers: { 'Content-Type': 'application/json', Accept: 'application/json' }, body: JSON.stringify(data) });
        if (!res.ok) throw new Error(res.status);
        form.reset(); form.classList.remove('was-validated');
        report('Pesan berhasil terkirim. Terima kasih.');
      } catch {
        report('Pesan gagal terkirim. Periksa koneksi lalu coba lagi, atau hubungi melalui email atau WhatsApp.');
      } finally { send.disabled = false; }
      return;
    }

    if (!C.email) { report('Pesan belum terkirim karena alamat email tujuan belum diatur oleh pemilik website.'); return; }

    const body = `Nama: ${data.name}\nEmail: ${data.email}\n\n${data.message}`;
    location.href = `mailto:${C.email}?subject=${encodeURIComponent(data.subject)}&body=${encodeURIComponent(body)}`;
    report(`Pesan belum terkirim. Selesaikan dengan menekan Kirim di aplikasi email Anda. Jika aplikasi email tidak terbuka, kirim manual ke ${C.email}.`);
  });
})();
</script>
</body>
</html>
