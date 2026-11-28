<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Tu lote en Mirador de Piedras Azules</title>
<style>
:root{--bg:#f4f8f9;--card:#fff;--ink:#1b2a34;--mut:#5d6f7a;--pri:#0f4c5c;--on:#fff;--acc:#c2410c;--line:#d5e2e7;--chip:#e8f1f3;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1a20;--card:#17262e;--ink:#e8f1f3;--mut:#9fb3bd;--pri:#5fb3c4;--on:#0f1a20;--acc:#ff8a4c;--line:#2a3d47;--chip:#203540;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1a20;--card:#17262e;--ink:#e8f1f3;--mut:#9fb3bd;--pri:#5fb3c4;--on:#0f1a20;--acc:#ff8a4c;--line:#2a3d47;--chip:#203540;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif}
main{max-width:560px;margin:0 auto;padding:16px}
h1{font-size:26px;line-height:1.2;margin:8px 0 6px;color:var(--pri)}
h2{font-size:19px;margin:0 0 10px;color:var(--pri)}
p{margin:0 0 10px}.mut{color:var(--mut);font-size:14px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;margin:14px 0}
.row{display:flex;justify-content:space-between;gap:12px;padding:8px 0;border-bottom:1px solid var(--line)}
.row:last-child{border-bottom:0}.row b{text-align:right}
.big{font-size:30px;font-weight:700;color:var(--acc);line-height:1.1}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.stat{background:var(--chip);border-radius:10px;padding:10px}.stat span{display:block;font-size:13px;color:var(--mut)}.stat strong{font-size:18px}
input[type=range]{width:100%;accent-color:var(--acc)}
input[type=text],select{width:100%;min-height:48px;padding:10px 12px;border:1px solid var(--line);border-radius:10px;background:var(--card);color:var(--ink);font:inherit;margin:6px 0 12px}
.chips{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:6px 0 14px}
.chip{min-height:56px;border:1px solid var(--line);background:var(--chip);color:var(--ink);border-radius:10px;font:inherit;padding:6px;cursor:pointer;line-height:1.25}
.chip small{display:block;color:var(--mut);font-size:12px}
.chip[aria-pressed="true"]{background:var(--pri);color:var(--on);border-color:var(--pri)}.chip[aria-pressed="true"] small{color:var(--on)}
.btn{display:block;width:100%;min-height:50px;text-align:center;padding:13px;border-radius:12px;background:var(--pri);color:var(--on);font-weight:700;text-decoration:none;border:0;font-size:16px;margin-top:8px}
.btn.alt{background:transparent;color:var(--pri);border:2px solid var(--pri)}
.btn[aria-disabled="true"]{opacity:.45;pointer-events:none}
</style>
</head>
<body>
<main>
<h1>Tu lote en Mirador de Piedras Azules</h1>
<p class="mut">Lote de 200 m² con calles de material selecto y cordón cuneta. Calcula tu plan y agenda una videollamada para ver los lotes disponibles y los documentos legales.</p>

<section class="card">
<h2>Tu plan de financiamiento</h2>
<div class="row"><span>Precio del lote PREMIUM</span><b>$25,000.00</b></div>
<div class="row"><span>Prima: 24 cuotas sin intereses</span><b>$291.67 c/u</b></div>
<div class="row"><span>Saldo a financiar</span><b>$18,000.00</b></div>
<div class="row"><span>Desde el mes 25: 156 cuotas de (máximo 13 años, consulte otros plazos)</span><b>$206.61</b></div>
<div class="row"><span>Total con prima e intereses</span><b>$39,231.57</b></div>
</section>

<section class="card">
<h2>¿Y si abonas cada año?</h2>
<p class="mut">Mueve la barra: un abono anual, por ejemplo con tu abono o remesa de diciembre, reduce el saldo y los intereses.</p>
<label for="ab">Abono anual: <b id="abv">$0</b></label>
<input id="ab" type="range" min="0" max="3000" step="250" value="0">
<div class="big" id="sv">$0</div>
<p class="mut">menos que el total del plan (aproximado)</p>
<div class="grid">
<div class="stat"><span>Cuotas de $206.61 durante</span><strong id="yrs">13 años</strong></div>
<div class="stat"><span>Total a pagar</span><strong id="tot">$39,231.57</strong></div>
</div>
<p class="mut" style="margin-top:10px">Cálculo estimado, con el abono al final de cada año de financiamiento y la cuota sin cambios.</p>
</section>

<section class="card">
<h2>Agenda tu videollamada</h2>
<p class="mut">Te mostramos los lotes disponibles, los documentos legales y el avance de la calle y del puente. Los horarios se muestran también en tu hora local.</p>
<label for="nm">Tu nombre</label>
<input id="nm" type="text" placeholder="Nombre y apellido" autocomplete="name">
<label for="dy">Día</label>
<select id="dy"></select>
<div>Hora</div>
<div class="chips" id="ch"></div>
<a class="btn" id="wa" href="#" aria-disabled="true" target="_blank" rel="noopener">Confirmar por WhatsApp</a>
<a class="btn alt" id="gc" href="#" aria-disabled="true" target="_blank" rel="noopener">Agregar a mi calendario</a>
</section>

<section class="card">
<h2>¿Prefieres otro plan?</h2>
<p>También hay planes sin prima y/o con descuento por pronto pago.</p>
<a class="btn alt" id="op" href="#" target="_blank" rel="noopener">Preguntar por otros planes</a>
</section>
<p class="mut">Tasa de 10% anual sobre saldo. Cifras aproximadas; las condiciones finales constan en el contrato. Reserva de lote con tu primer cuota.</p>
</main>
<script>
var WA="50375871281";
var $=function(i){return document.getElementById(i)};
var fm=function(n){return "$"+n.toLocaleString("en-US",{minimumFractionDigits:2,maximumFractionDigits:2})};
function sim(ab){var b=18000,m=0,paid=0,r=0.1/12,pay=206.6128;
 while(b>0.005&&m<400){m++;b*=1+r;var p=Math.min(pay,b);b-=p;paid+=p;if(m%12===0&&b>0.005){var a=Math.min(ab,b);b-=a;paid+=a}}
 return {m:m,total:paid+7000}}
function calc(){var ab=+$("ab").value,s=sim(ab),base=39231.57;
 $("abv").textContent="$"+ab.toLocaleString("en-US");
 var m=ab?s.m:156,y=Math.floor(m/12),mo=m%12;
 $("yrs").textContent=y+" años"+(mo?" y "+mo+" m":"");
 $("tot").textContent=fm(ab?s.total:base);
 $("sv").textContent=ab?fm(Math.max(0,base-s.total)):"$0";}
$("ab").addEventListener("input",calc);calc();

var WD=["domingo","lunes","martes","miércoles","jueves","viernes","sábado"],MO=["ene","feb","mar","abr","may","jun","jul","ago","sep","oct","nov","dic"];
var now=new Date(Date.now()-6*3600000),days=[],sel=null;
for(var i=1;i<=14;i++)days.push(new Date(Date.UTC(now.getUTCFullYear(),now.getUTCMonth(),now.getUTCDate()+i)));
var dy=$("dy");
days.forEach(function(d,i){var o=document.createElement("option");o.value=i;o.textContent=WD[d.getUTCDay()]+" "+d.getUTCDate()+" de "+MO[d.getUTCMonth()];dy.appendChild(o)});
function h12(h){return (h%12||12)+":00 "+(h<12?"a. m.":"p. m.")}
function slots(){var d=days[+dy.value],wk=d.getUTCDay(),hs=(wk===0||wk===6)?[10,12,15,18]:[18,19,20,21],c=$("ch");c.innerHTML="";sel=null;upd();
 hs.forEach(function(h){var t=new Date(Date.UTC(d.getUTCFullYear(),d.getUTCMonth(),d.getUTCDate(),h+6)),b=document.createElement("button");
  b.type="button";b.className="chip";b.setAttribute("aria-pressed","false");
  b.innerHTML=h12(h)+"<small>Tu hora: "+t.toLocaleTimeString("es",{hour:"numeric",minute:"2-digit",timeZoneName:"short"})+"</small>";
  b.onclick=function(){[].forEach.call(c.children,function(x){x.setAttribute("aria-pressed","false")});b.setAttribute("aria-pressed","true");sel={t:t,h:h,d:d};upd()};
  c.appendChild(b)})}
function upd(){var wa=$("wa"),gc=$("gc");
 if(!sel){wa.setAttribute("aria-disabled","true");gc.setAttribute("aria-disabled","true");wa.href=gc.href="#";return}
 var nm=$("nm").value.trim()||"[mi nombre]",lbl=WD[sel.d.getUTCDay()]+" "+sel.d.getUTCDate()+" de "+MO[sel.d.getUTCMonth()]+" a las "+h12(sel.h)+" (hora de El Salvador)";
 wa.href="https://wa.me/"+WA+"?text="+encodeURIComponent("Hola, soy "+nm+". Quiero agendar una videollamada para ver los lotes disponibles de Mirador de Piedras Azules el "+lbl+".");
 var f=function(x){return x.toISOString().replace(/[-:]|\.\d{3}/g,"")},e=new Date(sel.t.getTime()+1800000);
 gc.href="https://calendar.google.com/calendar/render?action=TEMPLATE&text="+encodeURIComponent("Videollamada Mirador de Piedras Azules")+"&dates="+f(sel.t)+"/"+f(e)+"&details="+encodeURIComponent("Lotes disponibles y documentos legales. Confirmar por WhatsApp.");
 wa.removeAttribute("aria-disabled");gc.removeAttribute("aria-disabled")}
dy.addEventListener("change",slots);$("nm").addEventListener("input",upd);slots();
$("op").href="https://wa.me/"+WA+"?text="+encodeURIComponent("Hola, me interesa conocer los planes de pago sin prima y con descuento por pronto pago de Mirador de Piedras Azules.");
</script>
</body>
</html>
