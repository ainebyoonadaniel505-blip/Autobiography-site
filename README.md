<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ainebyoona Daniel | Web Designer & Data Analyst</title>
<style>
:root{
  --bg:#0b1220;
  --card:#131b2e;
  --text:#e6eefc;
  --muted:#9fb0d3;
  --accent:#4f8cff;
  --accent-2:#22d3ee;
  --ring:rgba(79,140,255,0.35);
  --radius:16px;
}
[data-theme="light"]{
  --bg:#f7f9fc;
  --card:#ffffff;
  --text:#0f172a;
  --muted:#475569;
  --accent:#2563eb;
  --accent-2:#06b6d4;
  --ring:rgba(37,99,235,0.25);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;
  background:radial-gradient(1200px 800px at 60% -10%,rgba(79,140,255,0.15),transparent),
             radial-gradient(800px 600px at -10% 20%,rgba(34,211,238,0.12),transparent),
             var(--bg);
  color:var(--text);
  line-height:1.6;
  transition:background 0.1s,color 0.1s;
  
}
a{color:var(--accent);text-decoration:none}
a:hover{text-decoration:underline}
.container{max-width:1100px;margin:0 auto;padding:24px}
nav{
  position:sticky;top:0;z-index:50;
  backdrop-filter:saturate(180%) blur(10px);
  background:color-mix(in srgb,var(--bg) 70%,transparent);
  border-bottom:1px solid color-mix(in srgb,var(--text) 10%,transparent);
}
.nav-wrap{display:flex;align-items:center;justify-content:space-between;gap:16px;padding:14px 24px}
.logo{font-weight:700;letter-spacing:0.5px
}


.logo span{background:linear-gradient(90deg,var(--accent),var(--accent-2));-webkit-background-clip:text;background-clip:text;color:transparent}
.nav-links{display:flex;gap:18px;list-style:none}
.nav-links a{color:var(--muted);font-weight:500}
.nav-links a:hover{color:var(--text)}
.btn{
  padding:10px 16px;border-radius:12px;border:1px solid color-mix(in srgb,var(--text) 15%,transparent);
  background:var(--card);color:var(--text);cursor:pointer;font-weight:600;transition:all 0.2s;
}
.btn:hover{box-shadow:0 0 0 4px var(--ring);transform:translateY(-1px)}
.btn-primary{
  background:linear-gradient(90deg,var(--accent),var(--accent-2));
  color:white;border:none
}
.hero{
  display:grid;grid-template-columns:1.2fr 0.8fr;gap:32px;align-items:center;
  padding:64px 24px
}
.hero h1{font-size:clamp(32px,5vw,52px);line-height:1.1;margin-bottom:12px}
.hero p{color:var(--muted);font-size:18px;margin-bottom:24px}
.hero-card{
  background:var(--card);border-radius:var(--radius);padding:24px;
  border:1px solid color-mix(in srgb,var(--text) 10%,transparent);
  box-shadow:0 10px 30px rgba(0,0,0,0.2)
}
.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.card{
  background:var(--card);border-radius:var(--radius);padding:20px;
  border:1px solid color-mix(in srgb,var(--text) 10%,transparent);
  transition:transform 0.2s,box-shadow 0.2s
}
.card:hover{transform:translateY(-4px);box-shadow:0 12px 24px rgba(0,0,0,0.25)}
.section{padding:56px 24px}
.section h2{font-size:32px;margin-bottom:16px}
.section p.lead{color:var(--muted);margin-bottom:28px}
.skills{display:flex;flex-wrap:wrap;gap:10px}
.tag{
  padding:8px 12px;border-radius:999px;background:color-mix(in srgb,var(--accent) 15%,transparent);
  color:var(--text);font-size:14px;font-weight:600;border:1px solid color-mix(in srgb,var(--accent) 30%,transparent)
}
.timeline{border-left:2px solid color-mix(in srgb,var(--text) 15%,transparent);padding-left:20px}
.timeline-item{margin-bottom:24px;position:relative}
.timeline-item::before{
  content:"";position:absolute;left:-11px;top:6px;width:18px;height:18px;border-radius:50%;
  background:linear-gradient(90deg,var(--accent),var(--accent-2))
}
.contact-wrap{display:grid;grid-template-columns:1fr 1fr;gap:24px}
input,textarea{
  width:100%;padding:12px 14px;border-radius:12px;border:1px solid color-mix(in srgb,var(--text) 20%,transparent);
  background:var(--bg);color:var(--text);font-family:inherit;font-size:15px
}
input:focus,textarea:focus{outline:none;box-shadow:0 0 0 4px var(--ring);border-color:var(--accent)}
footer{
  text-align:center;color:var(--muted);padding:32px 24px;
  border-top:1px solid color-mix(in srgb,var(--text) 10%,transparent)
}
.fade-up{opacity:0;transform:translateY(20px);transition:opacity 0.6s ease,transform 0.6s ease}
.fade-up.show{opacity:1;transform:translateY(0)}
@media(max-width:900px){
  .hero,.contact-wrap{grid-template-columns:1fr}
  .grid-3{grid-template-columns:1fr}
  .nav-links{display:none}
</style>
</head>
<body>

<nav>
  <div class="nav-wrap container">
    <div class="logo">AD<span> Transform Businesses by Websites 📶</span></div>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <button class="btn" id="themeToggle">Toggle Theme</button>
  </div>
</nav>
<section class="hero container">
  <div class="fade-up">
    <h1>Hi, I’m <span style="background:linear-gradient(90deg,var(--accent),var(--accent-2));-webkit-background-clip:text;background-clip:text;color:transparent">Ainebyoona Daniel</span></h1>
    <p>Web Designer for Businesses • Data Analyst • Programming Tutor • Digital Marketing through Websites</p>
    <p>Based in Kampala, Uganda. I build websites that turn your business into a digital client magnet—making money and gaining influence online.</p>
    <div style="display:flex;gap:12px;flex-wrap:wrap">
      <a href="#contact" class="btn btn-primary">Hire Me</a>
      <a href="#experience" class="btn">View Work</a>
    </div>
  </div>
  <div class="hero-card fade-up">

    <p><strong>Location:</strong> work done online 🟢, Uganda</p>
    <p style="margin-top:12px;color:var(--muted)">Available for freelance, contracts, and tutoring.</p>
  </div>
</section>

<section id="about" class="section container">
  <h2 class="fade-up">About Me</h2>
  <p class="lead fade-up">I’m a multidisciplinary tech professional helping Ugandan businesses grow online. From designing fast, SEO-ready websites to analyzing data for smarter decisions, I focus on results you can measure in revenue and influence.</p>
  <div class="grid-3">
    <div class="card fade-up">
      <h3>Web Design</h3>
      <p>Responsive, modern websites for SMEs, startups, and personal brands. Built for speed, mobile-first, and conversions.</p>
    </div>
    <div class="card fade-up">
      <h3>Data Analysis</h3>
      <p>Turn raw data into insights using Python, Excel, and visualization tools. Make decisions backed by evidence.</p>
    </div>
    <div class="card fade-up">
      <h3>Tutoring & Marketing</h3>
      <p>Programming tutoring for beginners and digital marketing strategies that use your website as the central growth engine.</p>
    </div>
  </div>
</section>


<section id="skills" class="section container">
  <h2 class="fade-up">Skills & Tools</h2>
  <div class="skills fade-up">
    <span class="tag">HTML5</span><span class="tag">CSS3</span><span class="tag">JavaScript</span>
    <span class="tag">React</span><span class="tag">Python</span><span class="tag">Pandas</span>
    <span class="tag">SQL</span><span class="tag">Excel</span><span class="tag">SEO</span>
    <span class="tag">Google Analytics</span><span class="tag">Git</span><span class="tag">Figma</span>
  </div>
</section>

<section id="experience" class="section container">
  <h2 class="fade-up">Experience</h2>
  <div class="timeline fade-up">
    <div class="timeline-item">
      <h3>Freelance Web Designer & Digital Marketer</h3>
      <p class="muted">2022 – Present | Kampala</p>
      <p>Designed and launched 20+ business websites focused on lead generation. Integrated SEO and analytics to track ROI. Helped clients increase online inquiries by 40-200%.</p>
    </div>
    <div class="timeline-item">
      <h3>Programming Tutor</h3>
      <p class="muted">2023 – Present</p>
      <p>Tutoring students in HTML, CSS, JavaScript, and Python. Focus on project-based learning to build job-ready skills.</p>
    </div>
    <div class="timeline-item">
      <h3>Data Analyst</h3>
      <p class="muted">2024 – Present</p>
      <p>Analyzed sales and marketing data for small businesses to identify growth opportunities and optimize ad spend.</p>
    </div>
  </div>
</section>

<section id="contact" class="section container">
  <h2 class="fade-up">Let’s Work Together</h2>
  <p class="lead fade-up">Ready to transform your business online? Send me a message and I’ll reply within 24 hours.</p>
  <div class="contact-wrap">
    <form class="card fade-up" id="contactForm">
      <label>Name</label>
      <input type="text" id="name" required>
      <label style="margin-top:12px;display:block">Email</label>
      <input type="email" id="email" required>
      <label style="margin-top:12px;display:block">Message</label>
      <textarea id="message" rows="5" required></textarea>
      <button type="submit" class="btn btn-primary" style="margin-top:16px;width:100%">Send Message</button>
    </form>
    <div class="card fade-up">
      <h3>Contact Details</h3>
      <p><strong>Email:</strong> ainebyoonadaniel505@gmail.com</p>
      <p><strong>Phone:</strong> +256 789 013 452</p>
      <p><strong>Location:</strong> Kampala, Uganda</p>
      <p style="margin-top:16px;color:var(--muted)">Prefer WhatsApp? Click below to chat directly.</p>
      <a href="https://wa.me/256789013452" class="btn" style="margin-top:12px;display:inline-block">Chat on WhatsApp</a>
    </div>
  </div>
</section>
<footer>
  <p>© 2026 Ainebyoona Daniel. Built with HTML, CSS, and JavaScript.</p>
</footer>

<script>
const toggle = document.getElementById('themeToggle');
const root = document.documentElement;
toggle.addEventListener('click',()=>{
  const current = root.getAttribute('data-theme');
  root.setAttribute('data-theme',current==='light'?'':'light');
});

const observer = new IntersectionObserver(entries=>{
  entries.forEach(entry=>{
    if(entry.isIntersecting) entry.target.classList.add('show');
  })
},{threshold:0.15});
document.querySelectorAll('.fade-up').forEach(el=>observer.observe(el));

document.getElementById('contactForm').addEventListener('submit',e=>{
  e.preventDefault();
  const name = document.getElementById('name').value;
  const email = document.getElementById('email').value;
  const message = document.getElementById('message').value;
  const subject = encodeURIComponent('New Client Inquiry from ' + name);
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\n\nMessage:\n${message}`);
  window.location.href = `mailto:ainebyoonadaniel505@gmail.com?subject=${subject}&body=${body}`;
});
</script>
</body>
</html>
