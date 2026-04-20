<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VS360 — Visual Spiral 360</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400;1,700&family=Syne:wght@400;500;700;800&family=JetBrains+Mono:wght@300;400&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --void:#04020a;
  --deep:#0a0614;
  --dark:#0f0820;
  --mid:#1a0f35;
  --card:#130b28;
  --violet:#7c3aed;
  --purple:#9d4edd;
  --lilac:#c77dff;
  --pale:#e0aaff;
  --white:#f8f4ff;
  --muted:rgba(224,170,255,0.45);
  --border:rgba(124,58,237,0.25);
  --border-hi:rgba(157,78,221,0.6);
  --display:'Playfair Display',Georgia,serif;
  --sans:'Syne',system-ui,sans-serif;
  --mono:'JetBrains Mono',monospace;
  --glow:0 0 60px rgba(124,58,237,0.35);
}
html{scroll-behavior:smooth}
body{background:var(--void);color:var(--white);font-family:var(--sans);font-size:17px;line-height:1.7;overflow-x:hidden;cursor:none}

/* CURSOR */
#cur{position:fixed;width:10px;height:10px;background:var(--lilac);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);mix-blend-mode:screen;transition:width 0.2s,height 0.2s}
#cur-ring{position:fixed;width:40px;height:40px;border:1px solid rgba(157,78,221,0.6);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);transition:all 0.15s ease}
body.link-hover #cur{width:18px;height:18px}
body.link-hover #cur-ring{width:60px;height:60px;border-color:var(--purple)}

/* GRAIN */
body::after{content:'';position:fixed;inset:0;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='g'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23g)' opacity='0.04'/%3E%3C/svg%3E");pointer-events:none;z-index:998;opacity:0.65}

/* AMBIENT BLOBS */
.blob{position:fixed;border-radius:50%;filter:blur(90px);pointer-events:none;z-index:0;opacity:0.18}
#b1{width:700px;height:700px;background:var(--violet);top:-200px;right:-200px;animation:drift1 18s ease-in-out infinite}
#b2{width:500px;height:500px;background:#2d1b69;bottom:-100px;left:-150px;animation:drift2 22s ease-in-out infinite}
#b3{width:300px;height:300px;background:var(--purple);top:50%;left:50%;animation:drift3 14s ease-in-out infinite;opacity:0.1}
@keyframes drift1{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(-60px,80px) scale(1.1)}}
@keyframes drift2{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(80px,-60px) scale(1.08)}}
@keyframes drift3{0%,100%{transform:translate(-50%,-50%) scale(1)}50%{transform:translate(-48%,-52%) scale(1.15)}}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:500;display:flex;justify-content:space-between;align-items:center;padding:1.4rem 3.5rem;border-bottom:1px solid rgba(124,58,237,0.15);background:rgba(4,2,10,0.8);backdrop-filter:blur(24px)}
.nav-logo{font-family:var(--display);font-size:1.15rem;font-weight:900;letter-spacing:0.08em;color:var(--white)}
.nav-logo em{font-style:italic;color:var(--lilac)}
.nav-links{display:flex;gap:2.5rem;list-style:none}
.nav-links a{color:rgba(224,170,255,0.5);text-decoration:none;font-family:var(--mono);font-size:0.68rem;letter-spacing:0.12em;text-transform:uppercase;transition:color 0.3s}
.nav-links a:hover{color:var(--lilac)}
.nav-cta{background:transparent;border:1px solid var(--border-hi);color:var(--lilac);padding:0.55rem 1.6rem;font-family:var(--mono);font-size:0.68rem;letter-spacing:0.12em;text-transform:uppercase;cursor:none;text-decoration:none;transition:all 0.3s;position:relative;overflow:hidden}
.nav-cta::before{content:'';position:absolute;inset:0;background:var(--violet);transform:translateX(-101%);transition:transform 0.35s ease}
.nav-cta:hover::before{transform:translateX(0)}
.nav-cta span{position:relative;z-index:1}

/* HERO */
.hero{position:relative;min-height:100vh;display:flex;flex-direction:column;justify-content:center;padding:0 3.5rem;overflow:hidden;z-index:1}
#hero-canvas{position:absolute;inset:0;z-index:0}
.hero-inner{position:relative;z-index:2;max-width:900px}
.hero-eyebrow{font-family:var(--mono);font-size:0.65rem;letter-spacing:0.28em;color:var(--lilac);text-transform:uppercase;margin-bottom:2.2rem;display:flex;align-items:center;gap:1rem;opacity:0;animation:slideIn 1s 0.3s forwards}
.hero-eyebrow::before{content:'';display:block;width:48px;height:1px;background:var(--lilac)}
.hero h1{font-family:var(--display);font-size:clamp(4rem,9vw,8.5rem);font-weight:900;line-height:0.95;letter-spacing:-0.02em;opacity:0;animation:slideIn 1s 0.5s forwards}
.hero h1 .line{display:block;overflow:hidden}
.hero h1 .line em{font-style:italic;font-weight:400;color:var(--lilac)}
.hero h1 .line .outline{-webkit-text-stroke:1px var(--purple);color:transparent}
.hero-sub{font-family:var(--sans);font-size:1rem;font-weight:400;color:var(--muted);max-width:440px;margin-top:2.2rem;line-height:1.9;opacity:0;animation:slideIn 1s 0.7s forwards}
.hero-actions{display:flex;gap:1.5rem;margin-top:3rem;align-items:center;opacity:0;animation:slideIn 1s 0.9s forwards}
.btn-primary{background:var(--violet);color:var(--white);padding:0.9rem 2.4rem;font-family:var(--mono);font-size:0.72rem;letter-spacing:0.1em;text-transform:uppercase;text-decoration:none;transition:all 0.35s;border:1px solid var(--violet);box-shadow:0 0 30px rgba(124,58,237,0.4);position:relative;overflow:hidden}
.btn-primary::after{content:'';position:absolute;inset:0;background:linear-gradient(135deg,transparent 40%,rgba(255,255,255,0.08) 50%,transparent 60%);transform:translateX(-100%);transition:transform 0.5s}
.btn-primary:hover::after{transform:translateX(100%)}
.btn-primary:hover{box-shadow:0 0 50px rgba(124,58,237,0.7);transform:translateY(-1px)}
.btn-ghost{color:var(--muted);font-family:var(--mono);font-size:0.68rem;letter-spacing:0.12em;text-decoration:none;text-transform:uppercase;position:relative;padding-bottom:2px}
.btn-ghost::after{content:'';position:absolute;bottom:0;left:0;right:0;height:1px;background:var(--purple);transform:scaleX(0.3);transform-origin:left;transition:transform 0.3s}
.btn-ghost:hover::after{transform:scaleX(1)}
.btn-ghost:hover{color:var(--pale)}
.hero-floaters{position:absolute;right:4rem;top:50%;transform:translateY(-50%);z-index:2;display:flex;flex-direction:column;gap:2rem;opacity:0;animation:slideIn 1s 1.1s forwards}
.hero-float{text-align:right}
.hero-float-num{font-family:var(--display);font-size:2.6rem;font-weight:900;color:var(--lilac);line-height:1;letter-spacing:-0.03em}
.hero-float-label{font-family:var(--mono);font-size:0.55rem;letter-spacing:0.2em;text-transform:uppercase;color:rgba(224,170,255,0.35);margin-top:0.2rem}
.hero-scroll-hint{position:absolute;bottom:2.5rem;left:3.5rem;z-index:2;font-family:var(--mono);font-size:0.6rem;letter-spacing:0.22em;text-transform:uppercase;color:rgba(224,170,255,0.25);display:flex;align-items:center;gap:1rem}
.hero-scroll-hint::after{content:'';width:44px;height:1px;background:rgba(157,78,221,0.3)}

/* MARQUEE */
.marquee{background:var(--violet);padding:0.65rem 0;overflow:hidden;position:relative;z-index:1}
.marquee-track{display:inline-flex;animation:marquee 20s linear infinite;white-space:nowrap}
.marquee-track span{font-family:var(--mono);font-size:0.62rem;letter-spacing:0.22em;text-transform:uppercase;color:rgba(248,244,255,0.85);padding:0 2rem}
.marquee-track .dot{color:rgba(248,244,255,0.35)}

/* SECTION UTILS */
section{position:relative;z-index:1}
.s-tag{font-family:var(--mono);font-size:0.6rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--lilac);margin-bottom:1.2rem;display:flex;align-items:center;gap:0.8rem}
.s-tag::before{content:'';display:block;width:28px;height:1px;background:var(--violet)}
.divider{height:1px;background:linear-gradient(90deg,transparent,var(--border),transparent);margin:0}

/* ABOUT */
.about{display:grid;grid-template-columns:1fr 1fr;min-height:85vh;border-top:1px solid var(--border)}
.about-left{padding:6rem 3.5rem;display:flex;flex-direction:column;justify-content:center;border-right:1px solid var(--border)}
.about-left h2{font-family:var(--display);font-size:clamp(2.2rem,4vw,3.6rem);font-weight:700;line-height:1.1;margin-bottom:2rem}
.about-left h2 em{font-style:italic;color:var(--lilac);font-weight:400}
.about-left p{font-size:0.92rem;color:var(--muted);line-height:1.95;margin-bottom:1.2rem}
.about-right{display:flex;align-items:center;justify-content:center;padding:4rem 3rem;background:rgba(124,58,237,0.03);position:relative;overflow:hidden}
.about-right::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse at center,rgba(124,58,237,0.08) 0%,transparent 70%)}

/* STATS */
.stats{display:grid;grid-template-columns:repeat(4,1fr);border-top:1px solid var(--border)}
.stat{padding:3rem 2.5rem;border-right:1px solid var(--border);text-align:center;position:relative;overflow:hidden;transition:background 0.4s}
.stat:hover{background:rgba(124,58,237,0.06)}
.stat:last-child{border-right:none}
.stat::after{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,var(--violet),transparent);transform:scaleX(0);transition:transform 0.4s}
.stat:hover::after{transform:scaleX(1)}
.stat-n{font-family:var(--display);font-size:3.2rem;font-weight:900;color:var(--lilac);line-height:1;letter-spacing:-0.03em}
.stat-l{font-family:var(--mono);font-size:0.58rem;letter-spacing:0.2em;text-transform:uppercase;color:rgba(224,170,255,0.35);margin-top:0.6rem}

/* WORKFLOW */
.workflow{padding:7rem 3.5rem;border-top:1px solid var(--border)}
.workflow-head{display:grid;grid-template-columns:1fr 1fr;gap:4rem;margin-bottom:5rem;align-items:end}
.workflow-head h2{font-family:var(--display);font-size:clamp(2.2rem,4vw,3.4rem);font-weight:700;line-height:1.1}
.workflow-head h2 em{font-style:italic;color:var(--lilac);font-weight:400}
.workflow-head p{font-size:0.88rem;color:var(--muted);line-height:1.9}

/* PLATFORMS */
.platforms{padding:6rem 3.5rem;border-top:1px solid var(--border)}
.platforms h2{font-family:var(--display);font-size:clamp(2rem,3.5vw,3rem);font-weight:700;margin-bottom:4rem}
.platforms h2 em{font-style:italic;color:var(--lilac);font-weight:400}
.plat-grid{display:grid;grid-template-columns:repeat(6,1fr);gap:1px;background:var(--border)}
.plat-cell{background:var(--deep);padding:2.5rem 1rem;display:flex;flex-direction:column;align-items:center;gap:1rem;transition:background 0.35s,transform 0.35s;cursor:none}
.plat-cell:hover{background:rgba(124,58,237,0.12);transform:translateY(-4px)}
.plat-icon{width:52px;height:52px}
.plat-name{font-family:var(--mono);font-size:0.58rem;letter-spacing:0.16em;text-transform:uppercase;color:rgba(224,170,255,0.45)}

/* PRICING */
.pricing{padding:8rem 3.5rem;border-top:1px solid var(--border)}
.pricing-head{text-align:center;margin-bottom:5.5rem}
.pricing-head h2{font-family:var(--display);font-size:clamp(2.5rem,5vw,4.2rem);font-weight:900;line-height:1}
.pricing-head h2 em{font-style:italic;color:var(--lilac);font-weight:400}
.pricing-head p{font-family:var(--mono);font-size:0.7rem;letter-spacing:0.14em;color:var(--muted);margin-top:1.2rem}
.plans{display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem}
.plan{background:var(--card);border:1px solid var(--border);padding:3rem 2.4rem;position:relative;transition:border-color 0.4s,transform 0.35s,box-shadow 0.4s;overflow:hidden}
.plan::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,var(--violet),transparent);transform:scaleX(0);transition:transform 0.4s}
.plan:hover{border-color:var(--border-hi);transform:translateY(-6px);box-shadow:0 20px 60px rgba(124,58,237,0.2)}
.plan:hover::before{transform:scaleX(1)}
.plan.featured{border-color:var(--purple);background:linear-gradient(135deg,var(--card) 0%,rgba(124,58,237,0.08) 100%);transform:translateY(-10px);box-shadow:0 0 80px rgba(124,58,237,0.25)}
.plan.featured::before{transform:scaleX(1);background:linear-gradient(90deg,transparent,var(--lilac),transparent)}
.plan.featured:hover{transform:translateY(-14px)}
.plan-badge{position:absolute;top:0;right:0;background:var(--violet);color:var(--white);font-family:var(--mono);font-size:0.55rem;letter-spacing:0.2em;text-transform:uppercase;padding:0.3rem 1rem}
.plan-tier{font-family:var(--mono);font-size:0.6rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--lilac);margin-bottom:0.6rem}
.plan-name{font-family:var(--display);font-size:2.4rem;font-weight:900;margin-bottom:0.3rem;color:var(--white)}
.plan-tag{font-family:var(--mono);font-size:0.7rem;color:var(--muted);margin-bottom:2rem}
.plan-price{font-family:var(--display);font-size:3.5rem;font-weight:900;color:var(--lilac);letter-spacing:-0.03em;margin-bottom:0.2rem;line-height:1}
.plan-price sup{font-size:1.3rem;vertical-align:super;font-weight:400}
.plan-note{font-family:var(--mono);font-size:0.58rem;letter-spacing:0.14em;text-transform:uppercase;color:rgba(224,170,255,0.3);margin-bottom:2.5rem}
.plan-line{height:1px;background:var(--border);margin-bottom:2rem}
.plan-ul{list-style:none;margin-bottom:2.8rem}
.plan-ul li{font-size:0.83rem;color:rgba(224,170,255,0.75);padding:0.5rem 0;border-bottom:1px solid rgba(124,58,237,0.1);display:flex;align-items:flex-start;gap:0.9rem;line-height:1.5}
.plan-ul li::before{content:'';display:inline-block;width:6px;height:6px;background:var(--violet);border-radius:50%;flex-shrink:0;margin-top:0.55rem}
.plan-ul li.no{color:rgba(224,170,255,0.22)}
.plan-ul li.no::before{background:rgba(124,58,237,0.2)}
.plan-btn{display:block;text-align:center;padding:0.92rem;font-family:var(--mono);font-size:0.7rem;letter-spacing:0.12em;text-transform:uppercase;text-decoration:none;transition:all 0.35s;border:1px solid var(--border-hi);color:var(--lilac);position:relative;overflow:hidden}
.plan-btn::before{content:'';position:absolute;inset:0;background:var(--violet);transform:translateY(101%);transition:transform 0.35s ease}
.plan-btn span{position:relative;z-index:1}
.plan-btn:hover::before{transform:translateY(0)}
.plan-btn:hover{border-color:var(--violet);color:var(--white)}
.plan.featured .plan-btn{background:var(--violet);color:var(--white);border-color:var(--violet)}
.plan.featured .plan-btn::before{background:var(--purple)}

/* TESTIMONIALS */
.testimonials{padding:7rem 3.5rem;border-top:1px solid var(--border)}
.testi-head{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:end;margin-bottom:5rem}
.testi-head h2{font-family:var(--display);font-size:clamp(2rem,4vw,3.2rem);font-weight:700;line-height:1.15}
.testi-head h2 em{font-style:italic;color:var(--lilac);font-weight:400}
.testi-head p{font-size:0.88rem;color:var(--muted);line-height:1.85}
.testi-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem}
.testi{background:var(--card);border:1px solid var(--border);padding:2.4rem 2rem;position:relative;overflow:hidden;transition:border-color 0.4s,transform 0.35s}
.testi:hover{border-color:var(--border-hi);transform:translateY(-4px)}
.testi-quote-mark{position:absolute;top:1.5rem;right:1.8rem;font-family:var(--display);font-size:5rem;font-weight:900;color:rgba(124,58,237,0.12);line-height:1;pointer-events:none}
.testi-stars{display:flex;gap:4px;margin-bottom:1.2rem}
.testi-star{width:11px;height:11px;background:var(--violet);clip-path:polygon(50% 0%,61% 35%,98% 35%,68% 57%,79% 91%,50% 70%,21% 91%,32% 57%,2% 35%,39% 35%)}
.testi-q{font-size:0.88rem;line-height:1.9;color:rgba(224,170,255,0.72);font-style:italic;margin-bottom:1.8rem}
.testi-name{font-family:var(--mono);font-size:0.62rem;letter-spacing:0.14em;text-transform:uppercase;color:var(--lilac);margin-bottom:0.2rem}
.testi-role{font-family:var(--mono);font-size:0.58rem;letter-spacing:0.1em;color:rgba(224,170,255,0.28)}

/* FAQ */
.faq{padding:6rem 3.5rem;border-top:1px solid var(--border)}
.faq-wrap{max-width:720px;margin:0 auto}
.faq h2{font-family:var(--display);font-size:clamp(2rem,3.5vw,3rem);font-weight:700;margin-bottom:3.5rem}
.faq h2 em{font-style:italic;color:var(--lilac);font-weight:400}
.faq-item{border-bottom:1px solid var(--border);padding:1.5rem 0;cursor:none}
.faq-q{display:flex;justify-content:space-between;align-items:center;font-family:var(--sans);font-size:0.95rem;font-weight:500;color:var(--white)}
.faq-icon{width:24px;height:24px;border:1px solid var(--border-hi);border-radius:50%;display:flex;align-items:center;justify-content:center;color:var(--lilac);font-size:1rem;flex-shrink:0;transition:all 0.35s;font-family:var(--mono)}
.faq-item.open .faq-icon{background:var(--violet);border-color:var(--violet);transform:rotate(45deg)}
.faq-a{font-size:0.85rem;color:var(--muted);line-height:1.9;max-height:0;overflow:hidden;transition:max-height 0.45s ease,padding-top 0.35s}
.faq-item.open .faq-a{max-height:220px;padding-top:1rem}

/* CTA */
.cta{padding:9rem 3.5rem;border-top:1px solid var(--border);position:relative;overflow:hidden;text-align:center}
.cta::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse at 50% 50%,rgba(124,58,237,0.15) 0%,transparent 70%)}
.cta-inner{position:relative;z-index:1}
.cta h2{font-family:var(--display);font-size:clamp(2.5rem,5.5vw,5rem);font-weight:900;line-height:1;margin-bottom:1.5rem}
.cta h2 em{font-style:italic;color:var(--lilac);font-weight:400}
.cta-sub{font-family:var(--mono);font-size:0.75rem;letter-spacing:0.14em;color:var(--muted);margin-bottom:3rem}
.cta-actions{display:flex;gap:1.5rem;justify-content:center;flex-wrap:wrap;margin-bottom:4rem}
.cta-contacts{display:flex;gap:5rem;justify-content:center;flex-wrap:wrap}
.cta-contact{text-align:center}
.cta-contact-label{font-family:var(--mono);font-size:0.58rem;letter-spacing:0.2em;text-transform:uppercase;color:rgba(224,170,255,0.3);margin-bottom:0.4rem}
.cta-contact a{font-family:var(--sans);font-size:0.95rem;font-weight:500;color:var(--lilac);text-decoration:none;transition:color 0.3s}
.cta-contact a:hover{color:var(--pale)}

/* FOOTER */
footer{padding:2.5rem 3.5rem;border-top:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;position:relative;z-index:1}
.f-logo{font-family:var(--display);font-size:1rem;font-weight:900;color:var(--white)}
.f-logo em{font-style:italic;color:var(--lilac)}
.f-links{display:flex;gap:2.5rem}
.f-links a{font-family:var(--mono);font-size:0.6rem;letter-spacing:0.14em;text-transform:uppercase;color:rgba(224,170,255,0.28);text-decoration:none;transition:color 0.3s}
.f-links a:hover{color:var(--lilac)}
.f-copy{font-family:var(--mono);font-size:0.58rem;letter-spacing:0.08em;color:rgba(224,170,255,0.18)}

/* ANIMATIONS */
@keyframes slideIn{from{opacity:0;transform:translateY(36px)}to{opacity:1;transform:translateY(0)}}
@keyframes marquee{to{transform:translateX(-50%)}}
@keyframes pulse{0%,100%{opacity:0.4}50%{opacity:1}}
.reveal{opacity:0;transform:translateY(36px);transition:opacity 0.8s ease,transform 0.8s ease}
.reveal.vis{opacity:1;transform:translateY(0)}
.d1{transition-delay:0.1s}.d2{transition-delay:0.2s}.d3{transition-delay:0.3s}.d4{transition-delay:0.4s}

@media(max-width:960px){
  nav{padding:1.2rem 1.5rem}.nav-links{display:none}
  .hero{padding:8rem 1.5rem 5rem}.hero-floaters{display:none}
  .about{grid-template-columns:1fr}.about-right{min-height:320px}
  .stats{grid-template-columns:repeat(2,1fr)}
  .workflow,.pricing,.platforms,.testimonials,.faq,.cta{padding:5rem 1.5rem}
  .workflow-head,.testi-head{grid-template-columns:1fr}
  .plans,.testi-grid{grid-template-columns:1fr}
  .plan.featured{transform:none}
  .plat-grid{grid-template-columns:repeat(3,1fr)}
  .cta-contacts{gap:2.5rem}
  footer{flex-direction:column;gap:1.5rem;text-align:center}.f-links{justify-content:center}
}
</style>
</head>
<body>

<!-- AMBIENT BLOBS -->
<div class="blob" id="b1"></div>
<div class="blob" id="b2"></div>
<div class="blob" id="b3"></div>

<!-- CURSOR -->
<div id="cur"></div>
<div id="cur-ring"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo"><em>VS</em>360</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#workflow">Process</a></li>
    <li><a href="#pricing">Pricing</a></li>
    <li><a href="#results">Results</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#pricing" class="nav-cta"><span>Get started →</span></a>
</nav>

<!-- HERO -->
<section class="hero">
  <canvas id="hero-canvas"></canvas>
  <div class="hero-inner">
    <div class="hero-eyebrow">Social media automation agency</div>
    <h1>
      <span class="line">Your brand,</span>
      <span class="line"><em>spiralling</em></span>
      <span class="line"><span class="outline">into every</span></span>
      <span class="line">feed.</span>
    </h1>
    <p class="hero-sub">VS360 builds and runs a complete automated social media engine — strategy, creation, scheduling, engagement, analytics. All 360°.</p>
    <div class="hero-actions">
      <a href="#pricing" class="btn-primary">See packages</a>
      <a href="#workflow" class="btn-ghost">How it works</a>
    </div>
  </div>
  <div class="hero-floaters">
    <div class="hero-float"><div class="hero-float-num">5×</div><div class="hero-float-label">Content velocity</div></div>
    <div class="hero-float"><div class="hero-float-num">360°</div><div class="hero-float-label">Platform coverage</div></div>
    <div class="hero-float"><div class="hero-float-num">24/7</div><div class="hero-float-label">Live automation</div></div>
  </div>
  <div class="hero-scroll-hint">Scroll to explore</div>
</section>

<!-- MARQUEE -->
<div class="marquee">
  <div class="marquee-track">
    <span>Strategy</span><span class="dot">◆</span><span>AI Content</span><span class="dot">◆</span><span>Scheduling</span><span class="dot">◆</span><span>Engagement Bots</span><span class="dot">◆</span><span>Analytics</span><span class="dot">◆</span><span>CRM Sync</span><span class="dot">◆</span><span>A/B Testing</span><span class="dot">◆</span><span>Lead Capture</span><span class="dot">◆</span>
    <span>Strategy</span><span class="dot">◆</span><span>AI Content</span><span class="dot">◆</span><span>Scheduling</span><span class="dot">◆</span><span>Engagement Bots</span><span class="dot">◆</span><span>Analytics</span><span class="dot">◆</span><span class="dot">◆</span><span>CRM Sync</span><span class="dot">◆</span><span>A/B Testing</span><span class="dot">◆</span><span>Lead Capture</span><span class="dot">◆</span>
  </div>
</div>

<!-- ABOUT + ORBIT -->
<section class="about" id="about">
  <div class="about-left">
    <div class="s-tag reveal">What we do</div>
    <h2 class="reveal">A complete marketing engine — <em>set to rotate</em> on its own.</h2>
    <p class="reveal">Most businesses waste thousands of hours on social media with nothing to show for it. VS360 replaces that chaos with a precision-automated system: the right content, the right platform, the right moment.</p>
    <p class="reveal">AI content generation + intelligent scheduling + real-time engagement + weekly insight reports — all reviewed by a dedicated strategist. Your brand stays on. Always.</p>
    <div style="margin-top:2.5rem" class="reveal">
      <a href="#pricing" class="btn-primary">Start your orbit</a>
    </div>
  </div>
  <div class="about-right">
    <!-- ORBIT SVG -->
    <svg id="orbit-svg" viewBox="0 0 440 440" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:400px">
      <defs>
        <radialGradient id="cg" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stop-color="#7c3aed" stop-opacity="0.4"/>
          <stop offset="100%" stop-color="#7c3aed" stop-opacity="0"/>
        </radialGradient>
        <filter id="glow-filter">
          <feGaussianBlur stdDeviation="3" result="blur"/>
          <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
        </filter>
      </defs>
      <!-- rings -->
      <circle cx="220" cy="220" r="190" fill="none" stroke="rgba(124,58,237,0.07)" stroke-width="1"/>
      <circle cx="220" cy="220" r="155" fill="none" stroke="rgba(124,58,237,0.1)" stroke-width="1"/>
      <circle cx="220" cy="220" r="118" fill="none" stroke="rgba(124,58,237,0.16)" stroke-width="1"/>
      <circle cx="220" cy="220" r="80" fill="none" stroke="rgba(157,78,221,0.28)" stroke-width="1"/>
      <!-- core glow -->
      <circle cx="220" cy="220" r="80" fill="url(#cg)"/>
      <circle cx="220" cy="220" r="42" fill="rgba(124,58,237,0.1)" stroke="rgba(157,78,221,0.6)" stroke-width="1"/>
      <text x="220" y="213" text-anchor="middle" font-family="'Playfair Display',serif" font-size="16" font-weight="900" fill="#c77dff" letter-spacing="2">VS</text>
      <text x="220" y="232" text-anchor="middle" font-family="'Playfair Display',serif" font-size="11" font-weight="400" fill="rgba(199,125,255,0.6)" letter-spacing="2">360</text>
      <!-- spokes -->
      <line x1="220" y1="178" x2="220" y2="58" stroke="rgba(124,58,237,0.18)" stroke-width="0.5" stroke-dasharray="3 5"/>
      <line x1="220" y1="262" x2="220" y2="382" stroke="rgba(124,58,237,0.18)" stroke-width="0.5" stroke-dasharray="3 5"/>
      <line x1="259" y1="200" x2="353" y2="148" stroke="rgba(124,58,237,0.14)" stroke-width="0.5" stroke-dasharray="3 5"/>
      <line x1="181" y1="240" x2="87" y2="292" stroke="rgba(124,58,237,0.14)" stroke-width="0.5" stroke-dasharray="3 5"/>
      <line x1="259" y1="240" x2="353" y2="292" stroke="rgba(124,58,237,0.14)" stroke-width="0.5" stroke-dasharray="3 5"/>
      <line x1="181" y1="200" x2="87" y2="148" stroke="rgba(124,58,237,0.14)" stroke-width="0.5" stroke-dasharray="3 5"/>
      <!-- orbiting dots ring 1 -->
      <g id="r1">
        <circle r="7" fill="#7c3aed" filter="url(#glow-filter)"/>
        <circle r="4.5" fill="rgba(124,58,237,0.55)"/>
        <circle r="4.5" fill="rgba(124,58,237,0.55)"/>
        <circle r="4.5" fill="rgba(124,58,237,0.55)"/>
        <circle r="4.5" fill="rgba(124,58,237,0.55)"/>
        <circle r="4.5" fill="rgba(124,58,237,0.55)"/>
      </g>
      <!-- orbiting dots ring 2 -->
      <g id="r2">
        <circle r="5" fill="#9d4edd" opacity="0.7"/>
        <circle r="3" fill="rgba(157,78,221,0.4)"/>
        <circle r="3" fill="rgba(157,78,221,0.4)"/>
        <circle r="3" fill="rgba(157,78,221,0.4)"/>
        <circle r="3" fill="rgba(157,78,221,0.4)"/>
        <circle r="3" fill="rgba(157,78,221,0.4)"/>
      </g>
      <!-- labels -->
      <text x="220" y="22" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="9" fill="rgba(199,125,255,0.9)" letter-spacing="2">STRATEGY</text>
      <text x="408" y="125" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="9" fill="rgba(199,125,255,0.65)" letter-spacing="2">CREATION</text>
      <text x="408" y="320" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="9" fill="rgba(199,125,255,0.65)" letter-spacing="2">SCHEDULE</text>
      <text x="220" y="428" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="9" fill="rgba(199,125,255,0.65)" letter-spacing="2">ANALYTICS</text>
      <text x="32" y="320" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="9" fill="rgba(199,125,255,0.65)" letter-spacing="2">ENGAGE</text>
      <text x="32" y="125" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="9" fill="rgba(199,125,255,0.65)" letter-spacing="2">PUBLISH</text>
    </svg>
  </div>
</section>

<!-- STATS -->
<div class="stats">
  <div class="stat reveal"><div class="stat-n">5×</div><div class="stat-l">Content velocity</div></div>
  <div class="stat reveal d1"><div class="stat-n">340%</div><div class="stat-l">Avg engagement lift</div></div>
  <div class="stat reveal d2"><div class="stat-n">60+</div><div class="stat-l">Clients globally</div></div>
  <div class="stat reveal d3"><div class="stat-n">24/7</div><div class="stat-l">Automation uptime</div></div>
</div>

<!-- WORKFLOW -->
<section class="workflow" id="workflow">
  <div class="workflow-head">
    <div>
      <div class="s-tag reveal">The process</div>
      <h2 class="reveal">Five phases.<br><em>One seamless machine.</em></h2>
    </div>
    <p class="reveal">Each phase is automated but human-reviewed — you get AI speed with strategist quality. Every post, every week, on autopilot.</p>
  </div>
  <!-- WORKFLOW SVG -->
  <svg viewBox="0 0 900 220" style="width:100%" class="reveal" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <marker id="wa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M2 2L8 5L2 8" fill="none" stroke="#9d4edd" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
      </marker>
    </defs>
    <line x1="80" y1="88" x2="820" y2="88" stroke="rgba(124,58,237,0.2)" stroke-width="1" stroke-dasharray="5 7"/>
    <!-- nodes -->
    <g>
      <!-- 01 -->
      <circle cx="80" cy="88" r="42" fill="rgba(124,58,237,0.06)" stroke="rgba(157,78,221,0.35)" stroke-width="1"/>
      <circle cx="80" cy="88" r="28" fill="rgba(124,58,237,0.12)" stroke="rgba(157,78,221,0.55)" stroke-width="0.5"/>
      <text x="80" y="83" text-anchor="middle" font-family="'Playfair Display',serif" font-size="20" font-weight="900" fill="#c77dff">01</text>
      <text x="80" y="97" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="7" fill="rgba(199,125,255,0.6)" letter-spacing="1">PLAN</text>
      <text x="80" y="148" text-anchor="middle" font-family="'Playfair Display',serif" font-size="15" font-weight="700" fill="rgba(248,244,255,0.85)">Strategy</text>
      <text x="80" y="164" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Brand · Audience</text>
      <text x="80" y="176" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Calendar · Goals</text>
      <line x1="124" y1="88" x2="158" y2="88" stroke="rgba(157,78,221,0.55)" stroke-width="1" marker-end="url(#wa)"/>
      <!-- 02 -->
      <circle cx="200" cy="88" r="42" fill="rgba(124,58,237,0.06)" stroke="rgba(157,78,221,0.35)" stroke-width="1"/>
      <circle cx="200" cy="88" r="28" fill="rgba(124,58,237,0.12)" stroke="rgba(157,78,221,0.55)" stroke-width="0.5"/>
      <text x="200" y="83" text-anchor="middle" font-family="'Playfair Display',serif" font-size="20" font-weight="900" fill="#c77dff">02</text>
      <text x="200" y="97" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="7" fill="rgba(199,125,255,0.6)" letter-spacing="1">CREATE</text>
      <text x="200" y="148" text-anchor="middle" font-family="'Playfair Display',serif" font-size="15" font-weight="700" fill="rgba(248,244,255,0.85)">Creation</text>
      <text x="200" y="164" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">AI captions · Hooks</text>
      <text x="200" y="176" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Visuals · Review</text>
      <line x1="244" y1="88" x2="278" y2="88" stroke="rgba(157,78,221,0.55)" stroke-width="1" marker-end="url(#wa)"/>
      <!-- 03 -->
      <circle cx="320" cy="88" r="42" fill="rgba(124,58,237,0.06)" stroke="rgba(157,78,221,0.35)" stroke-width="1"/>
      <circle cx="320" cy="88" r="28" fill="rgba(124,58,237,0.12)" stroke="rgba(157,78,221,0.55)" stroke-width="0.5"/>
      <text x="320" y="83" text-anchor="middle" font-family="'Playfair Display',serif" font-size="20" font-weight="900" fill="#c77dff">03</text>
      <text x="320" y="97" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="7" fill="rgba(199,125,255,0.6)" letter-spacing="1">QUEUE</text>
      <text x="320" y="148" text-anchor="middle" font-family="'Playfair Display',serif" font-size="15" font-weight="700" fill="rgba(248,244,255,0.85)">Scheduling</text>
      <text x="320" y="164" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Optimal timing</text>
      <text x="320" y="176" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">A/B · Multi-channel</text>
      <line x1="364" y1="88" x2="398" y2="88" stroke="rgba(157,78,221,0.55)" stroke-width="1" marker-end="url(#wa)"/>
      <!-- 04 -->
      <circle cx="440" cy="88" r="42" fill="rgba(124,58,237,0.06)" stroke="rgba(157,78,221,0.35)" stroke-width="1"/>
      <circle cx="440" cy="88" r="28" fill="rgba(124,58,237,0.12)" stroke="rgba(157,78,221,0.55)" stroke-width="0.5"/>
      <text x="440" y="83" text-anchor="middle" font-family="'Playfair Display',serif" font-size="20" font-weight="900" fill="#c77dff">04</text>
      <text x="440" y="97" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="7" fill="rgba(199,125,255,0.6)" letter-spacing="1">ENGAGE</text>
      <text x="440" y="148" text-anchor="middle" font-family="'Playfair Display',serif" font-size="15" font-weight="700" fill="rgba(248,244,255,0.85)">Engagement</text>
      <text x="440" y="164" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Auto-reply · DMs</text>
      <text x="440" y="176" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Sentiment · Leads</text>
      <line x1="484" y1="88" x2="518" y2="88" stroke="rgba(157,78,221,0.55)" stroke-width="1" marker-end="url(#wa)"/>
      <!-- 05 -->
      <circle cx="560" cy="88" r="42" fill="rgba(124,58,237,0.06)" stroke="rgba(157,78,221,0.35)" stroke-width="1"/>
      <circle cx="560" cy="88" r="28" fill="rgba(124,58,237,0.12)" stroke="rgba(157,78,221,0.55)" stroke-width="0.5"/>
      <text x="560" y="83" text-anchor="middle" font-family="'Playfair Display',serif" font-size="20" font-weight="900" fill="#c77dff">05</text>
      <text x="560" y="97" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="7" fill="rgba(199,125,255,0.6)" letter-spacing="1">ANALYSE</text>
      <text x="560" y="148" text-anchor="middle" font-family="'Playfair Display',serif" font-size="15" font-weight="700" fill="rgba(248,244,255,0.85)">Analytics</text>
      <text x="560" y="164" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Dashboard · Insights</text>
      <text x="560" y="176" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(224,170,255,0.4)">Reports · Optimise</text>
    </g>
    <!-- feedback loop arc -->
    <path d="M 560 46 Q 320 -18 80 46" fill="none" stroke="rgba(157,78,221,0.28)" stroke-width="1" stroke-dasharray="4 6" marker-end="url(#wa)"/>
    <text x="320" y="16" text-anchor="middle" font-family="'JetBrains Mono',monospace" font-size="8" fill="rgba(199,125,255,0.5)" letter-spacing="2">CONTINUOUS OPTIMISATION LOOP</text>
  </svg>
</section>

<!-- PLATFORMS -->
<section class="platforms" id="platforms">
  <div class="s-tag reveal">Coverage</div>
  <h2 class="reveal" style="font-family:var(--display);font-weight:700;font-size:clamp(2rem,3.5vw,3rem);margin-bottom:4rem">Every platform.<br><em style="font-style:italic;color:var(--lilac);font-weight:400">One command centre.</em></h2>
  <div class="plat-grid">
    <div class="plat-cell reveal">
      <svg class="plat-icon" viewBox="0 0 52 52" fill="none"><rect x="6" y="6" width="40" height="40" rx="12" stroke="rgba(157,78,221,0.65)" stroke-width="1.5"/><circle cx="26" cy="26" r="9" stroke="rgba(157,78,221,0.65)" stroke-width="1.5"/><circle cx="38" cy="14" r="2.5" fill="rgba(157,78,221,0.65)"/></svg>
      <div class="plat-name">Instagram</div>
    </div>
    <div class="plat-cell reveal d1">
      <svg class="plat-icon" viewBox="0 0 52 52" fill="none"><rect x="6" y="6" width="40" height="40" rx="8" stroke="rgba(157,78,221,0.55)" stroke-width="1.5"/><rect x="14" y="22" width="6" height="16" fill="rgba(157,78,221,0.65)"/><circle cx="17" cy="16" r="3" fill="rgba(157,78,221,0.65)"/><path d="M23 22h6v3s1-3 5-3 5 2 5 7v9h-6v-8c0-2-1-3-2.5-3S28 28 28 30v8h-5V22z" fill="rgba(157,78,221,0.65)"/></svg>
      <div class="plat-name">LinkedIn</div>
    </div>
    <div class="plat-cell reveal d2">
      <svg class="plat-icon" viewBox="0 0 52 52" fill="none"><rect x="6" y="6" width="40" height="40" rx="8" stroke="rgba(157,78,221,0.45)" stroke-width="1.5"/><path d="M13 13L26 29M13 39L32 18M39 13L26 29M39 39L20 18" stroke="rgba(157,78,221,0.65)" stroke-width="2" stroke-linecap="round"/></svg>
      <div class="plat-name">X / Twitter</div>
    </div>
    <div class="plat-cell reveal d3">
      <svg class="plat-icon" viewBox="0 0 52 52" fill="none"><rect x="6" y="6" width="40" height="40" rx="8" stroke="rgba(157,78,221,0.45)" stroke-width="1.5"/><path d="M30 14v20a6 6 0 1 1-6-6" stroke="rgba(157,78,221,0.65)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/><path d="M30 14c1 3.5 4 6 8 6" stroke="rgba(157,78,221,0.65)" stroke-width="2" stroke-linecap="round"/></svg>
      <div class="plat-name">TikTok</div>
    </div>
    <div class="plat-cell reveal d4">
      <svg class="plat-icon" viewBox="0 0 52 52" fill="none"><rect x="6" y="6" width="40" height="40" rx="8" stroke="rgba(157,78,221,0.45)" stroke-width="1.5"/><path d="M28 26h6l1-6h-7v-3c0-2 .6-3 3-3H37v-5s-2-.5-5-.5c-5 0-8 3-8 8.5V20h-5v6h5v16h6V26z" fill="rgba(157,78,221,0.65)"/></svg>
      <div class="plat-name">Facebook</div>
    </div>
    <div class="plat-cell reveal d4">
      <svg class="plat-icon" viewBox="0 0 52 52" fill="none"><rect x="6" y="6" width="40" height="40" rx="8" stroke="rgba(157,78,221,0.45)" stroke-width="1.5"/><rect x="11" y="18" width="30" height="18" rx="5" stroke="rgba(157,78,221,0.65)" stroke-width="1.5"/><path d="M23 23l10 4-10 4V23z" fill="rgba(157,78,221,0.65)"/></svg>
      <div class="plat-name">YouTube</div>
    </div>
  </div>
</section>

<!-- PRICING -->
<section class="pricing" id="pricing">
  <div class="pricing-head">
    <div class="s-tag reveal" style="justify-content:center">Packages</div>
    <h2 class="reveal">Choose your <em>orbit</em></h2>
    <p class="reveal">All plans include onboarding + dedicated strategist. No setup fees, ever.</p>
  </div>
  <div class="plans">
    <div class="plan reveal">
      <div class="plan-tier">Basic</div>
      <div class="plan-name">Spark</div>
      <div class="plan-tag">Launch your presence</div>
      <div class="plan-price"><sup>$</sup>497</div>
      <div class="plan-note">per month · 2-month min.</div>
      <div class="plan-line"></div>
      <ul class="plan-ul">
        <li>2 social platforms</li>
        <li>12 posts/month (AI-generated)</li>
        <li>Custom branded visuals</li>
        <li>Monthly content calendar</li>
        <li>Optimal-time scheduling</li>
        <li>Monthly performance report</li>
        <li>Email support (48h response)</li>
        <li class="no">Engagement automation</li>
        <li class="no">A/B testing</li>
        <li class="no">CRM integration</li>
        <li class="no">Strategy calls</li>
      </ul>
      <a href="#contact" class="plan-btn"><span>Start with Spark</span></a>
    </div>
    <div class="plan featured reveal d1">
      <div class="plan-badge">Most popular</div>
      <div class="plan-tier">Standard</div>
      <div class="plan-name">Spiral</div>
      <div class="plan-tag">Grow &amp; engage at scale</div>
      <div class="plan-price"><sup>$</sup>1,197</div>
      <div class="plan-note">per month · 2-month min.</div>
      <div class="plan-line"></div>
      <ul class="plan-ul">
        <li>4 social platforms</li>
        <li>30 posts/month + Stories &amp; Reels</li>
        <li>AI captions, hooks &amp; hashtag sets</li>
        <li>Bi-weekly calendar reviews</li>
        <li>Smart scheduling + A/B testing</li>
        <li>Comment &amp; DM auto-reply bot</li>
        <li>Sentiment filter &amp; escalation</li>
        <li>Lead capture + CRM sync</li>
        <li>Weekly analytics dashboard</li>
        <li>Bi-weekly strategy call (30 min)</li>
        <li class="no">Paid ads management</li>
        <li class="no">Influencer outreach</li>
      </ul>
      <a href="#contact" class="plan-btn"><span>Start with Spiral</span></a>
    </div>
    <div class="plan reveal d2">
      <div class="plan-tier">Premium</div>
      <div class="plan-name">Orbit</div>
      <div class="plan-tag">Total domination, automated</div>
      <div class="plan-price"><sup>$</sup>2,497</div>
      <div class="plan-note">per month · rolling monthly</div>
      <div class="plan-line"></div>
      <ul class="plan-ul">
        <li>All 6+ platforms incl. TikTok &amp; YouTube</li>
        <li>60+ posts/month + video editing</li>
        <li>Human + AI hybrid content</li>
        <li>Unlimited calendar revisions</li>
        <li>Full A/B testing suite</li>
        <li>Full engagement suite (all channels)</li>
        <li>Paid social ads (up to $5k spend)</li>
        <li>Influencer outreach &amp; coordination</li>
        <li>CRM pipeline integration</li>
        <li>Real-time live dashboard</li>
        <li>Weekly calls + priority Slack access</li>
        <li>Quarterly brand audit</li>
      </ul>
      <a href="#contact" class="plan-btn"><span>Start with Orbit</span></a>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="testimonials" id="results">
  <div class="testi-head">
    <div>
      <div class="s-tag reveal">Results</div>
      <h2 class="reveal">Clients who've<br><em>spiralled ahead</em></h2>
    </div>
    <div>
      <p class="reveal" style="font-size:0.88rem;color:var(--muted);line-height:1.9">Average client sees 340% engagement lift within 90 days and 5× content output from day one. These are their words.</p>
      <!-- mini chart -->
      <div style="margin-top:2rem;height:140px;position:relative" class="reveal">
        <canvas id="mini-chart" role="img" aria-label="Engagement growth chart"></canvas>
      </div>
    </div>
  </div>
  <div class="testi-grid">
    <div class="testi reveal">
      <div class="testi-quote-mark">"</div>
      <div class="testi-stars"><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div></div>
      <p class="testi-q">Within 60 days on the Spiral plan, our Instagram engagement tripled and we were landing DM inquiries on autopilot. VS360 genuinely changed how we think about marketing.</p>
      <div class="testi-name">Layla Al-Rashid</div>
      <div class="testi-role">Founder, Luxe Interior Co. — Dubai</div>
    </div>
    <div class="testi reveal d1">
      <div class="testi-quote-mark">"</div>
      <div class="testi-stars"><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div></div>
      <p class="testi-q">I was skeptical about automation feeling "cold." But VS360's AI content sounds exactly like us — maybe better. LinkedIn follower count doubled in three months.</p>
      <div class="testi-name">Marcus Owusu</div>
      <div class="testi-role">CEO, Apex Consulting Group</div>
    </div>
    <div class="testi reveal d2">
      <div class="testi-quote-mark">"</div>
      <div class="testi-stars"><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div><div class="testi-star"></div></div>
      <p class="testi-q">The Orbit package is worth every dirham. Social channels are now a full sales funnel — leads come in while I sleep. The weekly strategy calls keep everything sharp.</p>
      <div class="testi-name">Nour El-Amin</div>
      <div class="testi-role">Co-founder, Bloom Wellness Studio</div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="faq">
  <div class="faq-wrap">
    <div class="s-tag reveal">FAQ</div>
    <h2 class="reveal">Questions <em>answered</em></h2>
    <div class="faq-item reveal" onclick="toggleFaq(this)">
      <div class="faq-q">How long until I see results? <div class="faq-icon">+</div></div>
      <div class="faq-a">Most clients see measurable improvements in reach and engagement within 30 days. Significant follower growth and lead generation typically takes 60–90 days as algorithms recognise your consistent, quality presence.</div>
    </div>
    <div class="faq-item reveal" onclick="toggleFaq(this)">
      <div class="faq-q">Do I keep control of my brand voice? <div class="faq-icon">+</div></div>
      <div class="faq-a">Absolutely. Your onboarding session captures your tone, language preferences, and brand personality in full. All AI-generated content goes through a human review checkpoint before publishing. Nothing goes live without your brand DNA built in.</div>
    </div>
    <div class="faq-item reveal" onclick="toggleFaq(this)">
      <div class="faq-q">Which platforms do you support? <div class="faq-icon">+</div></div>
      <div class="faq-a">Instagram, LinkedIn, X (Twitter), Facebook, TikTok, and YouTube. Spark covers 2; Spiral covers 4; Orbit covers all 6+ with full video production support included.</div>
    </div>
    <div class="faq-item reveal" onclick="toggleFaq(this)">
      <div class="faq-q">Can I upgrade or cancel at any time? <div class="faq-icon">+</div></div>
      <div class="faq-a">Upgrades happen immediately on your next billing cycle. After the initial 2-month commitment (Spark & Spiral), you're on rolling monthly — cancel with 30 days notice. Orbit clients get rolling monthly from day one.</div>
    </div>
    <div class="faq-item reveal" onclick="toggleFaq(this)">
      <div class="faq-q">Is there a setup fee? <div class="faq-icon">+</div></div>
      <div class="faq-a">No setup fee, ever. Your first month includes full onboarding: brand audit, audience persona workshop, platform strategy, and calendar build — all included in the monthly fee.</div>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta" id="contact">
  <div class="cta-inner">
    <div class="s-tag reveal" style="justify-content:center">Ready?</div>
    <h2 class="reveal">Let's put your brand<br>into <em>full orbit.</em></h2>
    <p class="cta-sub reveal">Book a free 30-minute strategy call. No commitment, no pitch deck. Just clarity.</p>
    <div class="cta-actions reveal">
      <a href="mailto:hello@vs360.agency" class="btn-primary">Book a free strategy call</a>
      <a href="#pricing" class="btn-ghost">See packages</a>
    </div>
    <div class="cta-contacts reveal">
      <div class="cta-contact"><div class="cta-contact-label">Email</div><a href="mailto:hello@vs360.agency">hello@vs360.agency</a></div>
      <div class="cta-contact"><div class="cta-contact-label">WhatsApp / Phone</div><a href="tel:+971000000000">+971 00 000 0000</a></div>
      <div class="cta-contact"><div class="cta-contact-label">Based in</div><a style="cursor:default">Dubai, UAE · Global</a></div>
    </div>
  </div>
</section>

<footer>
  <div class="f-logo"><em>VS</em>360</div>
  <div class="f-links">
    <a href="#about">About</a><a href="#workflow">Process</a><a href="#pricing">Pricing</a><a href="#contact">Contact</a>
  </div>
  <div class="f-copy">© 2026 Visual Spiral 360. All rights reserved.</div>
</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
/* CURSOR */
const C=document.getElementById('cur'),R=document.getElementById('cur-ring');
document.addEventListener('mousemove',e=>{C.style.left=e.clientX+'px';C.style.top=e.clientY+'px';R.style.left=e.clientX+'px';R.style.top=e.clientY+'px'});
document.querySelectorAll('a,button,[onclick],.plat-cell,.stat,.testi,.plan').forEach(el=>{
  el.addEventListener('mouseenter',()=>document.body.classList.add('link-hover'));
  el.addEventListener('mouseleave',()=>document.body.classList.remove('link-hover'));
});

/* HERO CANVAS */
const hc=document.getElementById('hero-canvas');
const hx=hc.getContext('2d');
function rsz(){hc.width=hc.offsetWidth;hc.height=hc.offsetHeight}
rsz();window.addEventListener('resize',rsz);
const pts=[];
for(let i=0;i<280;i++)pts.push({a:Math.random()*Math.PI*2,r:Math.random()*Math.min(hc.width,hc.height)*0.44,spd:0.00015+Math.random()*0.0004,sz:Math.random()*2+0.3,op:Math.random()*0.55+0.05,hue:Math.random()<0.7?260:290});
let ht=0;
function dh(){
  hx.clearRect(0,0,hc.width,hc.height);
  const cx=hc.width*0.66,cy=hc.height*0.5;
  for(let i=0;i<6;i++){
    hx.beginPath();
    for(let a=0;a<18*Math.PI;a+=0.025){
      const r=a*20+i*50;
      const x=cx+r*Math.cos(a+ht*(0.03+i*0.005));
      const y=cy+r*Math.sin(a+ht*(0.03+i*0.005))*0.5;
      a<0.025?hx.moveTo(x,y):hx.lineTo(x,y);
    }
    hx.strokeStyle=`rgba(${i%2===0?'124,58,237':'157,78,221'},${0.14-i*0.018})`;
    hx.lineWidth=0.7;hx.stroke();
  }
  pts.forEach(p=>{
    p.a+=p.spd;
    const x=cx+p.r*Math.cos(p.a),y=cy+p.r*Math.sin(p.a)*0.5;
    hx.beginPath();hx.arc(x,y,p.sz,0,Math.PI*2);
    hx.fillStyle=`hsla(${p.hue},70%,70%,${p.op})`;hx.fill();
  });
  ht+=0.004;requestAnimationFrame(dh);
}
dh();

/* ORBIT ANIMATION */
let oa=0;
function animOrbit(){
  oa+=0.009;
  const cx=220,cy=220;
  const r1dots=document.querySelectorAll('#r1 circle');
  const r2dots=document.querySelectorAll('#r2 circle');
  r1dots.forEach((d,i)=>{const a=oa+i*(Math.PI*2/6);d.setAttribute('cx',cx+80*Math.cos(a));d.setAttribute('cy',cy+80*Math.sin(a)*0.82)});
  r2dots.forEach((d,i)=>{const a=-oa*0.65+i*(Math.PI*2/6);d.setAttribute('cx',cx+118*Math.cos(a));d.setAttribute('cy',cy+118*Math.sin(a)*0.78)});
  requestAnimationFrame(animOrbit);
}
animOrbit();

/* REVEAL */
const revs=document.querySelectorAll('.reveal');
const obs=new IntersectionObserver(ens=>{ens.forEach(e=>{if(e.isIntersecting){e.target.classList.add('vis');obs.unobserve(e.target)}})},{threshold:0.08,rootMargin:'0px 0px -30px 0px'});
revs.forEach(el=>obs.observe(el));

/* FAQ */
function toggleFaq(el){const o=el.classList.contains('open');document.querySelectorAll('.faq-item').forEach(i=>i.classList.remove('open'));if(!o)el.classList.add('open')}

/* CHART */
const mc=document.getElementById('mini-chart');
if(mc){
  new Chart(mc,{
    type:'bar',
    data:{
      labels:['Month 1','Month 2','Month 3'],
      datasets:[{
        data:[38,117,284],
        backgroundColor:['rgba(124,58,237,0.35)','rgba(157,78,221,0.6)','rgba(199,125,255,0.9)'],
        borderColor:['rgba(124,58,237,0.8)','rgba(157,78,221,0.9)','rgba(199,125,255,1)'],
        borderWidth:1,borderRadius:3,
      }]
    },
    options:{
      responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{callbacks:{label:c=>'+'+c.parsed.y+'%'}}},
      scales:{
        x:{grid:{color:'rgba(124,58,237,0.08)'},ticks:{color:'rgba(224,170,255,0.4)',font:{family:"'JetBrains Mono',monospace",size:9}}},
        y:{grid:{color:'rgba(124,58,237,0.08)'},ticks:{color:'rgba(224,170,255,0.4)',font:{family:"'JetBrains Mono',monospace",size:9},callback:v=>'+'+v+'%'},beginAtZero:true}
      }
    }
  });
}

/* NAV */
window.addEventListener('scroll',()=>{
  document.querySelector('nav').style.borderBottomColor=window.scrollY>60?'rgba(124,58,237,0.3)':'rgba(124,58,237,0.15)';
});
</script>
</body>
</html>
