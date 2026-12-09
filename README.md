# project-eddie
Sistema pessoal de treinamento e acompanhamento físico.
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#111318">
<title>Project Eddie — Treino</title>
<style>
:root{--bg:#101216;--panel:#191d24;--panel2:#222833;--text:#f3f4f6;--muted:#a5adba;--gold:#e7c778;--green:#8bd49b;--line:#303744;--red:#f08b8b}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:16px system-ui,-apple-system,Segoe UI,sans-serif}
header{padding:22px 18px 14px;background:linear-gradient(135deg,#1b2029,#111318);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5}
h1{font-size:22px;margin:0;color:var(--gold);letter-spacing:.08em}header p{margin:4px 0 0;color:var(--muted);font-size:12px}
nav{display:flex;gap:8px;padding:12px;overflow:auto;background:#141820;position:sticky;top:79px;z-index:4}
nav button,.btn{border:1px solid var(--line);background:var(--panel2);color:var(--text);border-radius:12px;padding:10px 13px;font-weight:650;white-space:nowrap}
nav button.active,.primary{background:var(--gold);color:#171717;border-color:var(--gold)}
main{max-width:760px;margin:auto;padding:14px 14px 90px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:15px;margin:0 0 13px}
.row{display:flex;gap:10px;align-items:center;justify-content:space-between}.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.metric{background:var(--panel2);border-radius:12px;padding:13px}.metric small{color:var(--muted);display:block}.metric strong{font-size:23px}
h2{font-size:19px;margin:4px 0 12px}h3{font-size:16px;margin:0 0 6px}p{color:var(--muted);line-height:1.45}
.day{display:inline-block;border-radius:8px;background:#34303a;color:var(--gold);font-size:11px;padding:4px 7px;font-weight:800}
.exercise{padding:12px 0;border-top:1px solid var(--line)}.exercise:first-of-type{border-top:0}
.exercise small{color:var(--muted)}.exercise input{width:68px}
input,select,textarea{background:#10141a;border:1px solid #414a58;border-radius:9px;padding:10px;color:var(--text);font:inherit;min-width:0}
label{font-size:12px;color:var(--muted);display:block;margin:8px 0 4px}
.fields{display:flex;gap:7px;flex-wrap:wrap;align-items:center}.fields label{margin:0}
.fields input{width:76px;padding:8px}.btn{cursor:pointer}.btn.small{font-size:12px;padding:7px 9px}.btn.danger{color:var(--red)}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.hidden{display:none!important}.muted{color:var(--muted)}.notice{font-size:12px;color:var(--muted)}
input[type=checkbox]{width:20px;height:20px;accent-color:var(--green)}
.progress{height:8px;background:#343b46;border-radius:20px;overflow:hidden;margin:9px 0}.progress span{display:block;height:100%;background:var(--green);width:0}
footer{position:fixed;bottom:0;left:0;right:0;background:#151920;border-top:1px solid var(--line);padding:9px;text-align:center;color:var(--muted);font-size:11px}
@media(min-width:650px){main{padding-top:22px}.grid{grid-template-columns:repeat(4,minmax(0,1fr))}}
</style>
</head>
<body>
<header><h1>PROJECT EDDIE</h1><p>FITNESS PERFORMANCE SYSTEM · CICLO INICIAL DE 8 SEMANAS</p></header>
<nav id="tabs">
<button class="active" data-tab="inicio">Visão geral</button><button data-tab="treinos">Treinos</button><button data-tab="medidas">Medidas</button><button data-tab="historico">Histórico</button><button data-tab="dados">Backup</button>
</nav>
<main>
<section id="inicio">
<div class="card"><div class="row"><div><span class="day">OBJETIVO</span><h2 style="margin-top:8px">Recomposição corporal</h2><p>Reduzir gordura, preservar e desenvolver massa muscular e recuperar o condicionamento.</p></div><div style="font-size:34px">🏋️</div></div></div>
<div class="grid">
<div class="metric"><small>Peso inicial</small><strong>—</strong></div><div class="metric"><small>Altura</small><strong>177 cm</strong></div><div class="metric"><small>Cintura inicial</small><strong>—</strong></div><div class="metric"><small>IMC inicial</small><strong>—</strong></div>
</div>
<div class="card" style="margin-top:13px"><h2>Agenda semanal</h2><div id="week"></div></div>
<div class="card"><h2>Registro rápido</h2><p>Registre o peso e a cintura para acompanhar a tendência, não apenas um dia isolado.</p><div class="fields"><label>Peso (kg)<br><input id="quickWeight" type="number" step=".1" placeholder="103"></label><label>Cintura (cm)<br><input id="quickWaist" type="number" step=".1" placeholder="113"></label><button class="btn primary" onclick="quickLog()">Salvar</button></div></div>
<div class="card"><h2>Regras do ciclo</h2><p>Semanas 1–2: esforço moderado, deixando 3–4 repetições na reserva. Semanas 3–4: consolidar 2–3 séries. Semanas 5–8: aumentar a carga gradualmente quando atingir o topo das repetições com técnica consistente e cerca de 2 repetições na reserva.</p><p>Interrompa se houver dor aguda, tontura, dor no peito ou falta de ar incomum. Após longo período sedentário, faça avaliação clínica antes de intensificar.</p></div>
</section>
<section id="treinos" class="hidden"><div class="row"><div><h2>Plano de treinamento</h2><p>Edite exercícios, séries, repetições e cargas. Registre o treino ao terminar.</p></div></div><div id="workoutList"></div></section>
<section id="medidas" class="hidden"><div class="card"><h2>Nova avaliação</h2><div class="grid"><div><label>Data</label><input id="mDate" type="date"></div><div><label>Peso (kg)</label><input id="mWeight" type="number" step=".1" placeholder="103"></div><div><label>Cintura (cm)</label><input id="mWaist" type="number" step=".1" placeholder="113"></div><div><label>Observações</label><input id="mNote" placeholder="Sono, disposição..."></div></div><div class="actions"><button class="btn primary" onclick="addMeasure()">Salvar avaliação</button></div></div><div id="measureList"></div></section>
<section id="historico" class="hidden"><h2>Treinos concluídos</h2><div id="historyList"></div></section>
<section id="dados" class="hidden"><div class="card"><h2>Seus dados ficam neste aparelho</h2><p>Esta versão salva os registros no armazenamento local do navegador. Exporte um backup regularmente. Limpar os dados do navegador pode apagar seu histórico.</p><div class="actions"><button class="btn primary" onclick="exportData()">Exportar backup</button><label class="btn">Importar backup<input type="file" accept="application/json" onchange="importData(event)" hidden></label><button class="btn danger" onclick="resetData()">Apagar dados locais</button></div></div><div class="card"><h2>Sobre esta versão</h2><p>Aplicativo web inicial, sem conta, sem sincronização em nuvem e sem integração automática com o Fitify. Pode ser instalado na tela inicial pelo menu do navegador quando publicado em HTTPS.</p></div></section>
</main>
<footer>PROJECT EDDIE · Registre com consistência. Progrida com segurança.</footer>
<script>
const initial = [
{day:"SEGUNDA",name:"Full Body A",type:"Musculação",items:[["Leg press",2,"10–12",""],["Supino reto com halteres",2,"10–12",""],["Puxada frontal",2,"10–12",""],["Mesa flexora",2,"12",""],["Elevação lateral",2,"12–15",""],["Tríceps corda",2,"12",""],["Prancha",2,"20–30 s",""]]},
{day:"TERÇA",name:"Cardio e mobilidade",type:"Condicionamento",items:[["Caminhada confortável",1,"25–30 min",""],["Mobilidade de quadril e ombros",1,"10 min",""]]},
{day:"QUARTA",name:"Full Body B",type:"Musculação",items:[["Agachamento no Smith ou sentar-levantar",2,"10–12",""],["Remada baixa",2,"10–12",""],["Supino inclinado máquina",2,"10–12",""],["Cadeira extensora",2,"12",""],["Desenvolvimento máquina",2,"10–12",""],["Rosca direta",2,"12",""],["Panturrilha",2,"15",""]]},
{day:"QUINTA",name:"Cardio e recuperação",type:"Condicionamento",items:[["Bicicleta ergométrica",1,"20 min",""],["Caminhada leve",1,"10 min",""],["Mobilidade geral",1,"10 min",""]]},
{day:"SEXTA",name:"Full Body C",type:"Musculação",items:[["Leg press",2,"10–12",""],["Terra romeno com halteres leves",2,"10",""],["Puxada frontal neutra",2,"12",""],["Supino máquina",2,"12",""],["Mesa flexora",2,"12",""],["Rosca martelo",2,"12",""],["Abdominal máquina",2,"12–15",""]]},
{day:"SÁBADO",name:"Condicionamento geral",type:"Condicionamento",items:[["Caminhada ou bicicleta",1,"30–35 min",""],["Mobilidade geral",1,"10 min",""]]},
{day:"DOMINGO",name:"Descanso",type:"Recuperação",items:[["Descanso ou passeio leve",1,"Opcional",""]]}
];
let state = load();
function load(){try{return JSON.parse(localStorage.getItem("projectEddie")||"null")||{plan:initial,measures:[],history:[]}}catch(e){return {plan:initial,measures:[],history:[]}}}
function save(){localStorage.setItem("projectEddie",JSON.stringify(state))}
function show(tab){document.querySelectorAll("main section").forEach(x=>x.classList.add("hidden"));document.getElementById(tab).classList.remove("hidden");document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.tab===tab));render()}
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>show(b.dataset.tab));
function render(){document.getElementById("week").innerHTML=state.plan.map((w,i)=>`<div class="row" style="padding:9px 0;border-top:1px solid var(--line)"><span><span class="day">${w.day.slice(0,3)}</span> &nbsp;${w.name}</span><small>${w.type}</small></div>`).join("");renderWorkouts();renderMeasures();renderHistory()}
function renderWorkouts(){document.getElementById("workoutList").innerHTML=state.plan.map((w,wi)=>`<div class="card"><div class="row"><div><span class="day">${w.day}</span><h2 style="margin:7px 0 2px">${w.name}</h2><small class="muted">${w.type}</small></div><button class="btn small" onclick="addExercise(${wi})">+ Exercício</button></div>${w.items.map((e,ei)=>`<div class="exercise"><div class="row"><div><b>${e[0]}</b><br><small>${e[1]} série(s) · ${e[2]} repetições/tempo</small></div><button class="btn small" onclick="editExercise(${wi},${ei})">Editar</button></div><label>Carga utilizada (kg) — opcional</label><input type="number" min="0" step=".5" placeholder="Registrar carga" id="load-${wi}-${ei}" style="width:140px"></div>`).join("")}<div class="actions"><button class="btn primary" onclick="finishWorkout(${wi})">Concluir e registrar treino</button><button class="btn small" onclick="editWorkout(${wi})">Renomear dia</button></div></div>`).join("")}
function editExercise(wi,ei){let e=state.plan[wi].items[ei],name=prompt("Nome do exercício:",e[0]);if(name===null)return;let sets=prompt("Quantidade de séries:",e[1]);if(sets===null)return;let reps=prompt("Repetições ou duração:",e[2]);if(reps===null)return;if(!name.trim()||!Number.isFinite(+sets)||+sets<1)return alert("Confira o nome e a quantidade de séries.");state.plan[wi].items[ei]=[name.trim(),+sets,reps,e[3]||""];save();render()}
function addExercise(wi){let name=prompt("Nome do novo exercício:");if(!name)return;let sets=prompt("Séries:","2");let reps=prompt("Repetições ou duração:","10–12");if(!Number.isFinite(+sets)||+sets<1)return;state.plan[wi].items.push([name,+sets,reps,""]);save();render()}
function editWorkout(wi){let n=prompt("Nome do treino:",state.plan[wi].name);if(n){state.plan[wi].name=n;save();render()}}
function finishWorkout(wi){let w=state.plan[wi],loads=w.items.map((e,i)=>({exercise:e[0],load:document.getElementById(`load-${wi}-${i}`)?.value||""}));state.history.unshift({date:new Date().toISOString(),name:w.name,day:w.day,loads});save();alert("Treino registrado!");render()}
function quickLog(){let weight=document.getElementById("quickWeight").value,waist=document.getElementById("quickWaist").value;if(!weight&&!waist)return alert("Informe pelo menos um valor.");state.measures.unshift({date:new Date().toISOString().slice(0,10),weight:weight?+weight:null,waist:waist?+waist:null,note:"Registro rápido"});save();alert("Medidas salvas.");document.getElementById("quickWeight").value="";document.getElementById("quickWaist").value="";renderMeasures()}
function addMeasure(){let date=document.getElementById("mDate").value||new Date().toISOString().slice(0,10),weight=document.getElementById("mWeight").value,waist=document.getElementById("mWaist").value,note=document.getElementById("mNote").value;if(!weight&&!waist)return alert("Informe peso ou cintura.");state.measures.unshift({date,weight:weight?+weight:null,waist:waist?+waist:null,note});save();renderMeasures();["mWeight","mWaist","mNote"].forEach(id=>document.getElementById(id).value="")}
function renderMeasures(){let el=document.getElementById("measureList");el.innerHTML=state.measures.length?state.measures.map(m=>`<div class="card"><div class="row"><b>${m.date}</b><button class="btn small danger" onclick="deleteMeasure('${m.date}',${state.measures.indexOf(m)})">Excluir</button></div><p>Peso: ${m.weight??"—"} kg · Cintura: ${m.waist??"—"} cm<br>${m.note||""}</p></div>`).join(""):"<p>Nenhuma avaliação registrada.</p>"}
function deleteMeasure(d,i){if(confirm("Excluir este registro?")){state.measures.splice(i,1);save();renderMeasures()}}
function renderHistory(){let el=document.getElementById("historyList");el.innerHTML=state.history.length?state.history.map(h=>`<div class="card"><b>${h.name}</b><p>${new Date(h.date).toLocaleString("pt-BR")}<br>${h.loads.map(x=>x.exercise+(x.load?" — "+x.load+" kg":"")).join("<br>")}</p></div>`).join(""):"<p class='muted'>Ainda não há treinos concluídos.</p>"}
function exportData(){let blob=new Blob([JSON.stringify(state,null,2)],{type:"application/json"}),a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="project-eddie-backup.json";a.click();URL.revokeObjectURL(a.href)}
function importData(ev){let f=ev.target.files[0];if(!f)return;let r=new FileReader();r.onload=()=>{try{let x=JSON.parse(r.result);if(!x.plan||!x.measures||!x.history)throw 0;state=x;save();render();alert("Backup importado.")}catch(e){alert("Arquivo de backup inválido.")}};r.readAsText(f)}
function resetData(){if(confirm("Isso apagará treinos e medidas salvos neste navegador. Tem certeza?")){localStorage.removeItem("projectEddie");state=load();render()}}
document.getElementById("mDate").value=new Date().toISOString().slice(0,10);
render();
</script>
</body></html>