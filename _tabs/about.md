---
layout: page
title: About
icon: fas fa-user
order: 1
---

<section class="about-profile-card">
  <div class="about-portrait-wrap">
    <img class="about-portrait" src="{{ '/assets/img/profile-cutout.webp' | relative_url }}" onerror="this.onerror=null;this.src='{{ '/assets/img/sohaib.jpg' | relative_url }}';" alt="Portrait of Sohaib Mehmood" width="320" height="440">
  </div>
  <div class="about-profile-copy">
    <span class="about-kicker"><i class="fas fa-user"></i> ABOUT ME</span>
    <h1>Sohaib <span>Mehmood</span></h1>
    <h2>Computer Engineering Student</h2>
    <p class="about-intro">I'm a Computer Engineering student at UET Lahore, Faisalabad Campus, interested in artificial intelligence, machine learning, software development, and problem solving.</p>
    <p class="about-detail">I enjoy building practical projects, learning how intelligent systems work, and connecting software with real engineering problems. My current focus includes Data Structures and Algorithms, machine learning, backend development, and modern computing technologies.</p>
    <section class="about-tech-strip" id="skills">
      <h3>My Tech Stack</h3>
      <div class="about-tech-icons">
        <span title="C++"><i class="devicon-cplusplus-plain"></i></span>
        <span title="C Sharp"><i class="devicon-csharp-plain"></i></span>
        <span title="Python"><i class="devicon-python-plain"></i></span>
        <span title="MySQL"><i class="devicon-mysql-plain"></i></span>
        <span title="Machine Learning"><i class="fas fa-brain"></i></span>
        <span title="Networking"><i class="fas fa-globe"></i></span>
        <span title="HTML5"><i class="devicon-html5-plain"></i></span>
        <span title="CSS3"><i class="devicon-css3-plain"></i></span>
        <span title="Git"><i class="devicon-git-plain"></i></span>
        <span title="FastAPI"><i class="fas fa-bolt"></i></span>
        <span title="REST APIs"><i class="fas fa-cloud"></i></span>
      </div>
    </section>
    <a class="about-contact-link" href="{{ '/contact/' | relative_url }}">Let's Connect <i class="fas fa-arrow-right"></i></a>
  </div>
</section>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/devicon.min.css">

<style>
.about-profile-card{--about-blue:#168cf2;--about-cyan:#22d3ee;display:grid;grid-template-columns:minmax(230px,.78fr) minmax(0,1.22fr);align-items:center;gap:clamp(22px,4vw,48px);position:relative;isolation:isolate;overflow:hidden;margin:12px 0 30px;padding:clamp(22px,4vw,42px);border:1px solid rgba(38,145,255,.55);border-radius:22px;background:radial-gradient(ellipse at 18% 50%,rgba(0,115,255,.2),transparent 48%),linear-gradient(135deg,#061326,#081a31 62%,#061326);box-shadow:0 18px 55px rgba(0,0,0,.3),inset 0 0 32px rgba(0,130,255,.06)}
.about-profile-card:before{content:"";position:absolute;z-index:-1;inset:0;background:linear-gradient(115deg,transparent 35%,rgba(0,115,255,.07),transparent 72%);pointer-events:none}
.about-portrait-wrap{display:flex;align-items:end;justify-content:center;min-height:350px;position:relative}
.about-portrait-wrap:before{content:"";position:absolute;width:85%;height:75%;bottom:2%;border-radius:50%;background:rgba(0,119,255,.23);filter:blur(42px)}
.about-portrait{position:relative;z-index:1;display:block;width:min(100%,320px);height:auto;max-height:440px;min-height:260px;object-fit:contain;object-position:center bottom;filter:drop-shadow(0 0 12px rgba(0,140,255,.32))}
.about-profile-copy{position:relative;z-index:1;color:#edf7ff}
.about-kicker{display:inline-flex;align-items:center;gap:9px;padding:8px 14px;border:1px solid rgba(0,145,255,.7);border-radius:24px;color:#66c7ff;font-size:.76rem;font-weight:750;letter-spacing:1.2px}
.about-profile-copy h1{font-size:clamp(2.2rem,4.4vw,3.55rem);font-weight:850;letter-spacing:-1.8px;line-height:1.12;margin:20px 0 8px;color:#f4f8ff}
.about-profile-copy h1 span{color:#268fff;text-shadow:0 0 20px rgba(38,143,255,.28)}
.about-profile-copy h2{font-size:1.2rem;font-weight:550;color:#c5d9ee;margin:0 0 22px}
.about-intro{font-size:1.02rem;line-height:1.75;color:#e3efff;margin-bottom:12px}
.about-detail{font-size:.92rem;line-height:1.75;color:#a9bfd6;margin-bottom:20px}
.about-tech-strip{margin:22px 0 23px;padding:14px;border:1px solid rgba(56,189,248,.3);border-radius:14px;background:rgba(3,17,34,.7)}
.about-tech-strip h3{font-size:.95rem;font-weight:700;color:#e7f3ff;margin:0 0 11px}
.about-tech-icons{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:8px}
.about-tech-icons span{height:43px;display:flex;align-items:center;justify-content:center;border:1px solid rgba(96,165,250,.16);border-radius:8px;background:linear-gradient(145deg,#0d2540,#081a30);font-size:1.55rem;color:#36aaf4;transition:transform .25s,border-color .25s,box-shadow .25s}
.about-tech-icons span:hover{transform:translateY(-4px);border-color:#22d3ee;box-shadow:0 0 14px rgba(34,211,238,.18)}
.about-tech-icons span:nth-child(2n){color:#a78bfa}.about-tech-icons span:nth-child(3n){color:#38bdf8}.about-tech-icons span:nth-child(5n){color:#22d3ee}
.about-contact-link{display:inline-flex;align-items:center;gap:10px;padding:11px 17px;border-radius:24px;background:linear-gradient(100deg,#1687f5,#06b6d4);color:white!important;text-decoration:none;font-size:.83rem;font-weight:700;box-shadow:0 5px 20px rgba(0,132,255,.2);transition:transform .2s,box-shadow .2s}
.about-contact-link:hover{transform:translateY(-3px);box-shadow:0 9px 24px rgba(0,132,255,.3)}
@media(max-width:700px){.about-tech-icons{grid-template-columns:repeat(4,minmax(0,1fr))}.about-profile-card{grid-template-columns:1fr;gap:8px;padding:20px}.about-portrait-wrap{min-height:250px;max-height:300px}.about-portrait{max-height:300px;width:min(78%,270px)}.about-profile-copy h1{margin-top:15px;font-size:2.35rem}}
@media(prefers-reduced-motion:reduce){.about-contact-link{transition:none}}
</style>
