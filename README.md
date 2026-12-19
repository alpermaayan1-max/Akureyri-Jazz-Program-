# Akureyri-Jazz-Program-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AKUREYRI JAZZ LAB — Summer Program</title>
<style>
:root{--ink:#101714;--paper:#f4f0e6;--gold:#d8ad62;--muted:#b8c0b8;--line:rgba(244,240,230,.18)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--ink);color:var(--paper);font-family:Inter,Arial,sans-serif}
a{color:inherit;text-decoration:none}.wrap{width:min(1120px,90%);margin:auto}
nav{height:76px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line)}
.logo{font-weight:900;letter-spacing:.18em;font-size:17px}.logo span{color:var(--gold)}
.navlinks{display:flex;gap:26px;color:var(--muted);font-size:13px}.navlinks a:hover{color:var(--gold)}
.menu{display:none}
.hero{min-height:650px;display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:50px;padding:70px 0}
.eyebrow{color:var(--gold);letter-spacing:.23em;text-transform:uppercase;font-size:11px;font-weight:800}
h1{font-size:clamp(54px,8vw,104px);line-height:.9;letter-spacing:-.065em;margin:22px 0}
h1 em{font-family:Georgia,serif;font-weight:400;color:var(--gold)}
.lead{max-width:480px;color:var(--muted);font-size:17px;line-height:1.7}
.actions{display:flex;gap:13px;flex-wrap:wrap;margin-top:30px}.btn{padding:15px 22px;background:var(--gold);color:#171a16;font-size:12px;font-weight:900;letter-spacing:.1em;text-transform:uppercase;border:1px solid var(--gold)}.btn.secondary{background:transparent;color:var(--paper);border-color:var(--line)}
.hero-art{height:480px;position:relative;overflow:hidden;border-radius:4px;background:linear-gradient(145deg,rgba(12,27,25,.05),rgba(5,10,9,.85)),radial-gradient(ellipse at 65% 25%,#c48b4d 0%,#5a5946 24%,#263b35 55%,#101714 78%)}
.hero-art:before{content:"";position:absolute;width:360px;height:360px;border:1px solid rgba(244,240,230,.32);border-radius:50%;top:55px;left:50%;transform:translateX(-50%)}
.hero-art:after{content:"";position:absolute;inset:0;background:repeating-linear-gradient(115deg,transparent 0 38px,rgba(255,255,255,.035) 39px 40px)}
.art-label{position:absolute;z-index:1;bottom:28px;left:28px;right:28px;display:flex;justify-content:space-between;align-items:end}
.art-label strong{font-family:Georgia,serif;font-size:32px;font-weight:400}.art-label small{letter-spacing:.15em;color:#e8d7b9}
.stats{border-top:1px solid var(--line);border-bottom:1px solid var(--line);display:grid;grid-template-columns:repeat(3,1fr);padding:25px 0;margin-bottom:100px}
.stat{padding:0 25px;border-right:1px solid var(--line)}.stat:first-child{padding-left:0}.stat:last-child{border:0}.stat b{font-size:30px;color:var(--gold);display:block}.stat span{font-size:11px;letter-spacing:.16em;color:var(--muted);text-transform:uppercase}
section{padding:35px 0 95px}.section-head{display:flex;justify-content:space-between;align-items:end;gap:30px;margin-bottom:35px}h2{font-size:clamp(35px,5vw,58px);letter-spacing:-.05em;margin:12px 0 0}.section-head p{max-width:380px;color:var(--muted);line-height:1.65;font-size:14px}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.card{padding:28px;border:1px solid var(--line);min-height:230px;background:rgba(255,255,255,.025)}.card .num{color:var(--gold);font-size:12px;letter-spacing:.15em}.card h3{font-family:Georgia,serif;font-size:27px;font-weight:400;margin:35px 0 12px}.card p{color:var(--muted);line-height:1.65;font-size:14px;margin:0}
.schedule{display:grid;grid-template-columns:1fr 1fr;gap:50px}.day{display:grid;grid-template-columns:90px 1fr;gap:20px;padding:18px 0;border-top:1px solid var(--line)}.time{color:var(--gold);font-size:12px;letter-spacing:.08em}.day strong{font-size:15px}.day p{margin:6px 0 0;color:var(--muted);font-size:13px}
.place{background:linear-gradient(110deg,#263a33,#17231f);padding:55px;display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}.place p{color:#d1d8d0;line-height:1.8}.place .coords{font-family:Georgia,serif;font-size:27px;color:var(--gold);line-height:1.35}
.apply{padding:75px 0;text-align:center}.apply p{color:var(--muted);max-width:560px;margin:18px auto 28px;line-height:1.7}
footer{border-top:1px solid var(--line);padding:25px 0;color:var(--muted);font-size:11px;letter-spacing:.1em;display:flex;justify-content:space-between;gap:15px}
@media(max-width:760px){.navlinks{display:none}.menu{display:block;color:var(--gold)}.hero{grid-template-columns:1fr;padding:55px 0}.hero-art{height:340px}.stats{margin-bottom:55px}.stat{padding:0 12px}.stat b{font-size:24px}.section-head{display:block}.cards{grid-template-columns:1fr}.schedule{grid-template-columns:1fr;gap:0}.place{grid-template-columns:1fr;padding:32px}.hero{gap:30px}footer{flex-direction:column}}
</style>
</head>
<body>
<header class="wrap">
<nav><a class="logo" href="#">AKUREYRI<span>.</span> JAZZ LAB</a><div class="navlinks"><a href="#about">THE LAB</a><a href="#program">PROGRAM</a><a href="#schedule">SCHEDULE</a><a href="#apply">APPLY</a></div><div class="menu">SUMMER 2027</div></nav>
</header>
<main>
<div class="wrap hero">
<div><div class="eyebrow">North Iceland · Summer 2027 · Ages 14–18</div><h1>FIND<br>YOUR <em>sound.</em></h1><p class="lead">Two weeks of fearless music-making in Akureyri. Learn from working musicians, build a band, explore the language of jazz, and make the stage your own.</p><div class="actions"><a class="btn" href="#apply">Explore the program ↗</a><a class="btn secondary" href="#program">Discover the lab</a></div></div>
<div class="hero-art"><div class="art-label"><strong>Listen deeply.<br>Play boldly.</strong><small>65°41′ N<br>18°06′ W</small></div></div>
</div>
<div class="wrap stats"><div class="stat"><b>14–18</b><span>Young musicians</span></div><div class="stat"><b>14 days</b><span>Immersive program</span></div><div class="stat"><b>1 stage</b><span>Your final concert</span></div></div>
<section class="wrap" id="about"><div class="section-head"><div><div class="eyebrow">More than a summer camp</div><h2>A place to grow<br>as a musician.</h2></div><p>AKUREYRI JAZZ LAB is a fictional summer-program concept for young musicians who want to go beyond learning notes: listening, creating, collaborating and finding their own musical voice.</p></div>
<div class="cards"><article class="card"><span class="num">01 / LISTEN</span><h3>Deep listening</h3><p>Train your ears, study jazz language, explore rhythm, harmony and the art of interacting in an ensemble.</p></article><article class="card"><span class="num">02 / CREATE</span><h3>Make it yours</h3><p>Improvise, arrange, compose and experiment with ideas in a supportive creative environment.</p></article><article class="card"><span class="num">03 / CONNECT</span><h3>Play together</h3><p>Meet young musicians, form small groups and build the trust that makes a band sound alive.</p></article></div></section>
<section class="wrap" id="program"><div class="section-head"><div><div class="eyebrow">Choose your path</div><h2>The program.</h2></div><p>Individual development meets the energy of playing together. Every participant takes part in ensembles and group workshops.</p></div>
<div class="cards"><article class="card"><span class="num">INSTRUMENT LAB</span><h3>Your instrument</h3><p>Drums · Piano · Bass · Guitar · Saxophone · Trumpet · Trombone · Voice. Technique, sound, time and musical expression.</p></article><article class="card"><span class="num">SMALL GROUPS</span><h3>Combo sessions</h3><p>Daily rehearsals in small jazz groups, with coaching in communication, repertoire, improvisation and ensemble playing.</p></article><article class="card"><span class="num">JAZZ WORKSHOP</span><h3>The bigger picture</h3><p>Jazz history, listening sessions, rhythm labs, harmony, transcription, arranging and guided jam sessions.</p></article></div></section>
<section class="wrap" id="schedule"><div class="section-head"><div><div class="eyebrow">A day at the lab</div><h2>Make every<br>note count.</h2></div><p>A sample daily rhythm. The final schedule would be adapted to faculty, student groups and performance days.</p></div>
<div class="schedule"><div><div class="day"><span class="time">09:30</span><div><strong>Warm-up & listening</strong><p>Start together with rhythm, ears and ideas.</p></div></div><div class="day"><span class="time">10:30</span><div><strong>Instrument workshops</strong><p>Focused sessions with faculty musicians.</p></div></div><div class="day"><span class="time">12:30</span><div><strong>Lunch & reset</strong><p>Time to recharge and connect.</p></div></div></div><div><div class="day"><span class="time">13:30</span><div><strong>Combo rehearsals</strong><p>Small-group coaching and repertoire.</p></div></div><div class="day"><span class="time">15:30</span><div><strong>Jazz lab</strong><p>Improvisation, arranging and special topics.</p></div></div><div class="day"><span class="time">19:00</span><div><strong>Open jam</strong><p>Play, listen, take chances and have fun.</p></div></div></div></div></section>
<section class="wrap"><div class="place"><div><div class="eyebrow">A northern setting</div><h2>Jazz in<br>Akureyri.</h2><p>Surrounded by the mountains and the waters of Eyjafjörður, Akureyri offers a memorable setting to focus on music, meet new people and experience a different summer.</p></div><div class="coords">A summer up north.<br>A sound of your own.<br><span style="font:12px Arial;letter-spacing:.18em;color:#d1d8d0">AKUREYRI · ICELAND</span></div></div></section>
<section class="wrap apply" id="apply"><div class="eyebrow">Your next chapter starts here</div><h2>Ready to play?</h2><p>Imagine two weeks of music, discovery and new friendships. Applications for this concept program are not open; this page is a creative website mockup, not an official registration site.</p><a class="btn" href="mailto:hello@example.com?subject=Akureyri%20Jazz%20Lab">Get in touch (demo)</a></section>
</main>
<footer class="wrap"><span>© 2027 AKUREYRI JAZZ LAB · CONCEPT WEBSITE</span><span>MADE FOR THE NEXT GENERATION OF JAZZ</span></footer>
</body></html>
