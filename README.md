<!DOCTYPE html>
<html lang="fr"><head><meta charset="UTF-8"><title>Carte de vœux</title>
<style>
  body{margin:0;min-height:100vh;display:flex;align-items:center;justify-content:center;background:#0f0a14;font-family:Georgia,serif}
  .card{position:relative;width:min(90vw,420px);aspect-ratio:3/4;border-radius:16px;overflow:hidden;box-shadow:0 12px 40px rgba(0,0,0,.6),0 0 0 2px #fbbf24}
  .card img{width:100%;height:100%;object-fit:cover;display:block}
  .overlay{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:flex-end;padding:24px;background:linear-gradient(0deg,rgba(0,0,0,.85) 0%,transparent 60%)}
  .msg{font-size:20px;color:#fff;text-shadow:0 2px 8px rgba(0,0,0,.8);line-height:1.4;font-style:italic}
  .from{font-size:13px;color:#fbbf24;margin-top:8px;text-align:right}
  
    @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-12px)} }
    @keyframes confetti-fall { 0%{transform:translateY(-100vh) rotate(0deg);opacity:1} 100%{transform:translateY(100vh) rotate(720deg);opacity:0} }
    @keyframes petal-fall { 0%{transform:translateY(-100vh) translateX(0) rotate(0deg);opacity:1} 100%{transform:translateY(100vh) translateX(60px) rotate(360deg);opacity:0} }
    @keyframes star-twinkle { 0%,100%{opacity:.2;transform:scale(.8)} 50%{opacity:1;transform:scale(1.3)} }
    @keyframes heart-float { 0%{transform:translateY(0) scale(1);opacity:1} 100%{transform:translateY(-200px) scale(1.8);opacity:0} }
    @keyframes sparkle { 0%,100%{opacity:0;transform:scale(.5) rotate(0deg)} 50%{opacity:1;transform:scale(1) rotate(180deg)} }
    .anim-layer{position:absolute;inset:0;pointer-events:none;overflow:hidden;border-radius:16px}
    .anim-confetti{position:absolute;width:8px;height:14px;top:-20px;animation:confetti-fall linear infinite}
    .anim-petal{position:absolute;width:14px;height:14px;border-radius:50% 0 50% 0;top:-20px;animation:petal-fall linear infinite}
    .anim-star{position:absolute;width:4px;height:4px;background:#fff;border-radius:50%;animation:star-twinkle ease-in-out infinite}
    .anim-heart{position:absolute;font-size:20px;bottom:-30px;animation:heart-float ease-out infinite}
    .anim-sparkle{position:absolute;font-size:16px;animation:sparkle ease-in-out infinite}
  
</style></head>
<body>
<div class="card">
  <img src="https://platform-outputs.agnes-ai.space/images/t2i/task_BD88OWaFo9kgDTURfMolhrdvFNy3A4Fj/output_a1fb9863f7f24d64b8a0d2ddab79e149.png" alt="Carte de vœux">
  <div class="overlay">
    <div class="msg">« Maman, tu es mon pilier, mon modèle et ma plus grande force. Bonne fête des mères ! »</div>
    <div class="from">lacazesir</div>
  </div>
  <div class="anim-layer" id="al"></div>
</div>
<script>
const anim = "hearts";
const layer = document.getElementById('al');
if (anim === 'confetti'){ const colors=['#f43f5e','#fbbf24','#3b82f6','#a855f7','#10b981','#f97316','#ec4899']; for(let i=0;i<40;i++){const c=document.createElement('div');c.className='anim-confetti';c.style.left=Math.random()*100+'%';c.style.background=colors[i%colors.length];c.style.animationDuration=(2+Math.random()*3)+'s';c.style.animationDelay=Math.random()*3+'s';layer.appendChild(c);} }
else if (anim === 'petals'){ const colors=['#f9a8d4','#fbcfe8','#fda4af','#fecdd3','#fef3c7']; for(let i=0;i<30;i++){const c=document.createElement('div');c.className='anim-petal';c.style.left=Math.random()*100+'%';c.style.background=colors[i%colors.length];c.style.width=(10+Math.random()*10)+'px';c.style.height=(10+Math.random()*10)+'px';c.style.animationDuration=(4+Math.random()*4)+'s';c.style.animationDelay=Math.random()*4+'s';layer.appendChild(c);} }
else if (anim === 'stars'){ for(let i=0;i<50;i++){const c=document.createElement('div');c.className='anim-star';c.style.left=Math.random()*100+'%';c.style.top=Math.random()*100+'%';c.style.width=(2+Math.random()*4)+'px';c.style.height=c.style.width;c.style.animationDuration=(1+Math.random()*2)+'s';c.style.animationDelay=Math.random()*2+'s';layer.appendChild(c);} }
else if (anim === 'hearts'){ for(let i=0;i<20;i++){const c=document.createElement('div');c.className='anim-heart';c.textContent='💖';c.style.left=Math.random()*100+'%';c.style.animationDuration=(3+Math.random()*3)+'s';c.style.animationDelay=Math.random()*4+'s';layer.appendChild(c);} }
else if (anim === 'sparkles'){ for(let i=0;i<25;i++){const c=document.createElement('div');c.className='anim-sparkle';c.textContent='✨';c.style.left=Math.random()*100+'%';c.style.top=Math.random()*100+'%';c.style.animationDuration=(1.5+Math.random()*2)+'s';c.style.animationDelay=Math.random()*2+'s';layer.appendChild(c);} }
</script>
</body></html>
