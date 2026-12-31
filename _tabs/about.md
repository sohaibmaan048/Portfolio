---
layout: page
title: ""
icon: fas fa-info-circle
order: 1
---

<main class="portfolio-dashboard">
  <header class="dashboard-nav">
    <a class="brand-mark" href="/" aria-label="Home">&lt;/&gt;</a>
    <nav aria-label="Portfolio navigation">
      <a href="/">Home</a>
      <a href="/_tabs/about">About</a>
      <a href="#skills">Skills</a>
      <a href="#journey">Journey</a>
      <a href="/#projects">Projects</a>
      <a href="/_tabs/contact">Contact</a>
    </nav>
    <a class="theme-mark" href="#" aria-label="Theme">☾</a>
  </header>

  <section class="dashboard-hero">
    <div class="hero-copy">
      <p class="hero-greeting">Hi, I'm</p>
      <h1 class="display-title">Sohaib <span>Mehmood</span></h1>
      <p class="hero-subtitle">Exploring the Intersection of AI and Engineering</p>
      <p class="hero-role">Computer Engineering Student • Developer • Innovator</p>
      <div class="hero-actions">
        <a class="action-primary" href="/#projects">View My Work <span>→</span></a>
        <a class="action-secondary" href="/_tabs/contact">Contact Me <span>✉</span></a>
      </div>
    </div>
    <div class="hero-art" aria-hidden="true">
      <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
      <div class="laptop">
        <div class="laptop-screen"><span>&lt;/&gt;</span></div>
        <div class="laptop-base"></div>
      </div>
      <div class="circuit circuit-one"></div><div class="circuit circuit-two"></div>
    </div>
  </section>

  <section class="tech-strip" id="skills">
    <h2>My Tech Stack</h2>
    <div class="tech-icons">
      <span title="C++"><i class="devicon-cplusplus-plain"></i></span>
      <span title="C Sharp"><i class="devicon-csharp-plain"></i></span>
      <span title="Python"><i class="devicon-python-plain"></i></span>
      <span title="MySQL"><i class="devicon-mysql-plain"></i></span>
      <span title="Machine Learning"><i class="fas fa-brain"></i></span>
      <span title="Networking"><i class="fas fa-globe"></i></span>
      <span title="HTML5"><i class="devicon-html5-plain"></i></span>
      <span title="CSS3"><i class="devicon-css3-plain"></i></span>
      <span title="Git"><i class="devicon-git-plain"></i></span>
      <span title="Linux"><i class="devicon-linux-plain"></i></span>
      <span title="FastAPI"><i class="fas fa-bolt"></i></span>
      <span title="REST APIs"><i class="fas fa-cloud"></i></span>
    </div>
  </section>

  <section class="dashboard-section journey-section" id="journey">
    <div class="section-heading">
      <div><span class="section-kicker">MY DEVELOPMENT</span><h2>🚀 The Journey So Far</h2></div>
      <span class="section-caption">A record of what I have been learning</span>
    </div>
    <div class="timeline">
      <div class="timeline-item"><div class="timeline-dot"></div><article class="timeline-content">
        <h3 class="milestone-title">C++ 💻</h3><p class="milestone-date">SEP 2026 TO JAN 2027</p>
        <p>Completed a structured <strong>C++</strong> course covering fundamental to intermediate concepts. Applying C++ programming to Data Structures and Algorithms, including sorting, searching, trees, hashing, and graphs, while developing problem-solving and algorithm analysis skills.</p>
      </article></div>
      <div class="timeline-item"><div class="timeline-dot"></div><article class="timeline-content">
        <h3 class="milestone-title">Networking 🌐</h3><p class="milestone-date">SEP 2026 TO JAN 2027</p>
        <p>Exploring networking concepts and communication systems through Cisco technologies and practical lab work. Developing an understanding of network architecture and data communication.</p>
      </article></div>
      <div class="timeline-item"><div class="timeline-dot"></div><article class="timeline-content">
        <h3 class="milestone-title">C# (.NET Framework) 🌐</h3><p class="milestone-date">FEB 2026 TO JUNE 2026</p>
        <p>Integrating ML models into functional web and desktop environments using <strong>.NET and C#</strong>.</p>
      </article></div>
      <div class="timeline-item"><div class="timeline-dot"></div><article class="timeline-content">
        <h3 class="milestone-title">MySQL &amp; Data Engineering 🗄️</h3><p class="milestone-date">FEB 2026 TO JUNE 2026</p>
        <p>Managing relational data structures to ensure seamless data flow for production-grade <strong>ML pipelines</strong>.</p>
      </article></div>
      <div class="timeline-item"><div class="timeline-dot"></div><article class="timeline-content">
        <h3 class="milestone-title">Machine Learning Deep Dive 🤖</h3><p class="milestone-date">SEP 2025 TO FEB 2026</p>
        <p>Specializing in <strong>Predictive Modeling</strong>, using Scikit-Learn and Pandas to engineer features for intelligent insights.</p>
      </article></div>
      <div class="timeline-item"><div class="timeline-dot"></div><article class="timeline-content">
        <h3 class="milestone-title">UET Faisalabad 🎓</h3><p class="milestone-date">2025 TO PRESENT</p>
        <p>Advancing my engineering degree with a focus on high-performance computing and algorithmic efficiency at <strong>UET</strong>.</p>
      </article></div>
    </div>
  </section>
</main>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/devicon.min.css">

<style>
.portfolio-dashboard{--bg:#061326;--panel:#071a2f;--line:rgba(56,189,248,.38);--blue:#3b82f6;--cyan:#06b6d4;--text:#edf7ff;--muted:#a9bdd3;color:var(--text);background:radial-gradient(ellipse at 83% 20%,rgba(0,112,255,.16),transparent 34%),linear-gradient(135deg,#061326,#071a2f 62%,#061326);border:1px solid rgba(59,130,246,.35);border-radius:23px;padding:clamp(16px,2.5vw,30px);margin:0 -12px 30px;box-shadow:0 20px 60px rgba(0,0,0,.28);overflow:hidden}
.dashboard-nav{display:flex;align-items:center;justify-content:space-between;gap:20px;padding:0 4px 20px;border-bottom:1px solid rgba(56,189,248,.12)}
.brand-mark{font-size:1.8rem;font-weight:800;color:#eaf7ff;text-decoration:none;letter-spacing:-2px}
.dashboard-nav nav{display:flex;align-items:center;justify-content:center;gap:clamp(12px,2vw,27px);flex-wrap:wrap}
.dashboard-nav nav a{font-size:.78rem;color:#d4e5f8;text-decoration:none;transition:color .2s}
.dashboard-nav nav a:hover{color:#38bdf8}
.theme-mark{border:1px solid var(--line);border-radius:9px;padding:7px 11px;color:#b9eaff;text-decoration:none}
.dashboard-hero{display:grid;grid-template-columns:1.1fr .9fr;align-items:center;min-height:270px;padding:35px 12px 28px;position:relative}
.hero-copy{position:relative;z-index:2}
.hero-greeting{font-size:1.15rem;color:#e8f4ff;margin:0 0 2px}
.display-title{font-size:clamp(2.1rem,4vw,3.15rem);font-weight:850;letter-spacing:-1.6px;line-height:1.12;margin:0 0 8px;color:#f2f8ff}
.display-title span{color:#219cf4;text-shadow:0 0 22px rgba(33,156,244,.3)}
.hero-subtitle{font-size:1rem;color:#e1efff;margin:0 0 8px}
.hero-role{font-size:.83rem;color:#b4c9df;margin:0 0 22px}
.hero-actions{display:flex;gap:12px;flex-wrap:wrap}
.action-primary,.action-secondary{display:inline-flex;align-items:center;gap:10px;padding:9px 16px;border-radius:22px;font-size:.78rem;text-decoration:none;transition:transform .25s,box-shadow .25s}
.action-primary{background:linear-gradient(100deg,#1687f5,#06b6d4);color:white!important;box-shadow:0 5px 20px rgba(0,132,255,.25)}
.action-secondary{border:1px solid rgba(56,189,248,.55);color:#e3f5ff!important}
.action-primary:hover,.action-secondary:hover{transform:translateY(-3px);box-shadow:0 8px 22px rgba(0,160,255,.22)}
.hero-art{height:230px;position:relative;display:flex;align-items:center;justify-content:center;perspective:700px}
.orbit{position:absolute;width:85%;height:105px;border:2px solid rgba(0,153,255,.65);border-radius:50%;transform:rotate(-17deg);filter:drop-shadow(0 0 8px #078bff)}
.orbit-two{width:75%;height:75px;transform:rotate(18deg);border-color:rgba(34,211,238,.32)}
.laptop{position:relative;width:210px;height:145px;transform:rotate(-8deg);z-index:1;filter:drop-shadow(0 0 15px rgba(0,140,255,.45))}
.laptop-screen{position:absolute;left:24px;top:0;width:162px;height:112px;background:linear-gradient(145deg,#07182d,#0a2440);border:3px solid #168cf2;border-radius:9px 9px 4px 4px;transform:skewY(-7deg);display:flex;align-items:center;justify-content:center;box-shadow:inset 0 0 25px rgba(0,132,255,.13)}
.laptop-screen span{font-size:2.5rem;font-weight:700;color:#42baff;text-shadow:0 0 15px #168cf2}
.laptop-base{position:absolute;bottom:8px;left:0;width:210px;height:25px;background:linear-gradient(180deg,#183b5d,#07172a);border:2px solid #168cf2;transform:skewX(-35deg);border-radius:2px 2px 12px 7px}
.circuit{position:absolute;width:90px;height:50px;border-top:1px solid rgba(0,153,255,.4);border-right:1px solid rgba(0,153,255,.4);right:0;top:28px;transform:skewY(-28deg)}
.circuit-two{left:0;right:auto;top:auto;bottom:28px;transform:rotate(180deg) skewY(-28deg)}
.tech-strip{border:1px solid rgba(56,189,248,.3);border-radius:15px;background:rgba(3,17,34,.7);padding:12px 14px 14px;margin:0 0 26px;box-shadow:inset 0 0 25px rgba(0,120,255,.04)}
.tech-strip h2{font-size:.95rem;font-weight:700;color:#e7f3ff;margin:0 0 10px;border:0}
.tech-icons{display:grid;grid-template-columns:repeat(12,minmax(0,1fr));gap:8px}
.tech-icons span{height:46px;display:flex;align-items:center;justify-content:center;border:1px solid rgba(96,165,250,.16);border-radius:8px;background:linear-gradient(145deg,#0d2540,#081a30);font-size:1.65rem;color:#36aaf4;transition:transform .25s,border-color .25s,box-shadow .25s}
.tech-icons span:hover{transform:translateY(-4px);border-color:#22d3ee;box-shadow:0 0 14px rgba(34,211,238,.18)}
.tech-icons span:nth-child(2n){color:#a78bfa}.tech-icons span:nth-child(3n){color:#38bdf8}.tech-icons span:nth-child(5n){color:#22d3ee}
.dashboard-section{background:rgba(5,21,39,.62);border:1px solid rgba(56,189,248,.23);border-radius:17px;padding:clamp(18px,2.5vw,28px);margin:22px 0}
.section-heading{display:flex;justify-content:space-between;align-items:end;gap:14px;flex-wrap:wrap;margin-bottom:20px}
.section-kicker{font:700 .68rem 'JetBrains Mono',monospace;letter-spacing:1.3px;color:#38bdf8}
.section-heading h2{font-size:1.45rem;font-weight:800;color:#eaf5ff;margin:5px 0 0;border:0}
.section-caption{font-size:.78rem;color:#91aac5}
.timeline{position:relative;padding-left:27px;margin:8px 0 0 8px;border-left:2px solid rgba(59,130,246,.36)}
.timeline-item{position:relative;margin:0 0 15px}
.timeline-dot{position:absolute;left:-34px;top:22px;width:12px;height:12px;background:#38bdf8;border:2px solid #07182b;border-radius:50%;box-shadow:0 0 12px rgba(56,189,248,.65);transition:transform .3s}
.timeline-content{background:linear-gradient(120deg,rgba(13,39,66,.95),rgba(8,27,48,.95));border:1px solid rgba(56,189,248,.2);border-radius:12px;padding:17px 19px;transition:transform .3s,border-color .3s,box-shadow .3s}
.timeline-item:hover .timeline-content{transform:translateX(8px);border-color:#22b8ed;box-shadow:0 8px 24px rgba(0,120,200,.12)}
.timeline-item:hover .timeline-dot{transform:scale(1.4)}
.milestone-title{font-size:1.05rem;font-weight:750;color:#e5f3ff;margin:0 0 5px}
.milestone-date{font:700 .68rem 'JetBrains Mono',monospace;letter-spacing:.8px;color:#38bdf8;margin:0 0 9px}
.timeline-content p:last-child{font-size:.88rem;line-height:1.65;color:#a9bfd6;margin:0}
.timeline-content strong{color:#e1f2ff}
.timeline-item.reveal-on-scroll{opacity:0;transform:translateY(20px);transition:opacity .6s ease,transform .6s ease}
.timeline-item.reveal-on-scroll.is-visible{opacity:1;transform:translateY(0)}
@media(max-width:760px){.dashboard-nav{flex-wrap:wrap}.dashboard-nav nav{order:3;width:100%;justify-content:flex-start;gap:15px}.dashboard-hero{grid-template-columns:1fr;padding:25px 5px 15px}.hero-art{height:175px;grid-row:1}.tech-icons{grid-template-columns:repeat(6,minmax(0,1fr))}.section-heading{align-items:flex-start}}
@media(max-width:480px){.portfolio-dashboard{padding:13px;margin:0 -9px 22px;border-radius:15px}.display-title{font-size:2.15rem}.hero-art{height:150px}.laptop{transform:scale(.8) rotate(-8deg)}.dashboard-nav nav a{font-size:.72rem}.tech-icons{gap:6px}.tech-icons span{height:42px;font-size:1.4rem}.timeline{padding-left:22px}.timeline-dot{left:-29px}.timeline-content{padding:14px}}
@media(prefers-reduced-motion:reduce){.timeline-item.reveal-on-scroll{opacity:1;transform:none;transition:none}.action-primary,.action-secondary,.tech-icons span,.timeline-content{transition:none}}
</style>

<script>
(function(){
 const items=[...document.querySelectorAll(".timeline-item")];
 items.forEach((item,index)=>{item.classList.add("reveal-on-scroll");item.style.transitionDelay=(index%3)*90+"ms";});
 if(!("IntersectionObserver" in window)){items.forEach(item=>item.classList.add("is-visible"));return;}
 const observer=new IntersectionObserver((entries,obs)=>entries.forEach(entry=>{if(entry.isIntersecting){entry.target.classList.add("is-visible");obs.unobserve(entry.target);}}),{threshold:.12});
 items.forEach(item=>observer.observe(item));
})();
</script>
