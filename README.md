# Cudy SMS · LT400 EU V3.0

Lecteur local de SMS pour Tampermonkey dans Microsoft Edge. Version 0.2.4, testée en simulation. La lecture directe reste à vérifier sur le routeur.

## Installation et mise à jour

1. Ouvre [Installer Cudy SMS](https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js) dans Edge avec Tampermonkey activé.
2. Confirme l’installation ou la mise à jour dans Tampermonkey, puis recharge la page du routeur. Si tu as installé une version antérieure, fais cette étape une fois pour activer les nouveaux liens de mise à jour.
3. Si Edge affiche du texte, copie le bloc [Code](#code) ci-dessous. Dans le tableau de bord Tampermonkey, ouvre le script existant ou crée un script, remplace le contenu et enregistre.

Les mises à jour suivent la branche `main` selon les réglages de Tampermonkey. Aucun compte GitHub requis.

## Lecture

1. Ouvre [le routeur](http://192.168.10.1/) et va dans **Cellulaire → Commande AT**.
2. Vide le champ de commande, clique sur **SMS → Associer**, puis désigne le champ et le bouton d’exécution AT. Vérifie le bouton avant de confirmer.
3. Utilise **Actualiser** ou active la lecture toutes les 60 secondes. L’onglet doit rester visible et le panneau ouvert.

Si le modem a déjà confirmé le mode texte dans la zone de réponse, le script passe directement à la lecture. Il attend que les commandes redeviennent disponibles pendant 15 secondes au maximum.

Le script utilise `AT+CMGF=1` puis `AT+CMGL="ALL"`. La lecture concerne la mémoire sélectionnée et peut marquer les messages comme lus. Si la réponse ne peut pas être détectée, utilise **Lire par collage** avec la réponse complète du modem.

Le script conserve les sélecteurs des deux commandes de l’interface dans le stockage local du navigateur. Il ne sauvegarde pas les SMS et ne les transmet pas à GitHub. Il ne permet ni l’envoi ni la suppression.


## Code

```javascript
// ==UserScript==
// @name         Cudy SMS • LT400
// @namespace    local.cudy.sms
// @version      0.2.4
// @homepageURL  https://github.com/oreaweb/cudy-sms
// @updateURL    https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js
// @downloadURL  https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js
// @description  Lecture locale des SMS depuis l’onglet Commande AT du LT400.
// @match        http://192.168.10.1/*
// @match        https://192.168.10.1/*
// @grant        none
// @noframes
// @run-at       document-idle
// ==/UserScript==
(() => {
'use strict';
if (document.querySelector('#cudy-sms-local')) return;
const host=document.createElement('div');
host.id='cudy-sms-local';
document.body.append(host);
const root=host.attachShadow({mode:'closed'});
root.innerHTML=`
<style>
:host{all:initial}*{box-sizing:border-box}button,input,textarea{font:inherit}
aside{position:fixed;z-index:2147483646;right:12px;bottom:85px;font:15px/1.45 system-ui;color:#162f46}
section{width:min(415px,calc(100vw - 24px));max-height:72vh;overflow:auto;background:#fff;border-radius:18px;box-shadow:0 6px 36px #1235;padding:16px}
button{border:none;background:#00668a;color:white;border-radius:12px;min-height:42px;padding:8px 14px;cursor:pointer;font-weight:600}
button:disabled{opacity:.55}#open{box-shadow:0 3px 14px #1234}#close,#bind{background:#e5f3fa;color:#064665}
header,nav{display:flex;align-items:center;justify-content:space-between;gap:6px;flex-wrap:wrap}
h2{font-size:21px;margin:0}p{margin:12px 0}label,summary{display:block;margin:12px 0;cursor:pointer}summary{color:#00668a}
input,textarea{max-width:100%;border:1px solid #aac2d0;border-radius:8px;padding:8px;font-size:16px}
textarea,input[type=search]{width:100%}article{padding:12px 0;border-top:1px solid #d5e4ef;white-space:pre-wrap;overflow-wrap:anywhere}strong{color:#005d75}small{color:#526879}
#hint{background:#122f41;color:white;border-radius:14px;padding:12px;max-width:min(360px,92vw)}
[hidden]{display:none!important}
</style>
<aside><button id="open">✉ SMS</button>
<div id="hint" hidden><span></span> <button id="cancel">Annuler</button></div>
<section hidden><header><h2>Mes SMS</h2><button id="close">Fermer</button></header>
<p id="info" role="status"></p>
<nav><button id="read">Actualiser</button><button id="bind">Associer</button></nav>
<label><input type="checkbox" id="auto"> Actualiser toutes les 60 s</label>
<small>Mémoire AT active uniquement. La lecture peut marquer les SMS comme lus. Aucun envoi ni suppression.</small>
<details><summary>Lire par collage</summary>Exécute AT+CMGF=1 puis AT+CMGL="ALL" et colle la réponse ici.
<textarea rows="4" placeholder="Réponse +CMGL…" autocomplete="off" spellcheck="false"></textarea><button id="paste">Afficher</button></details>
<p><input type="search" autocomplete="off" placeholder="Chercher un numéro ou un mot"></p>
<div id="list"></div><p><small>v0.2.4 · <a href="https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js" target="_blank" rel="noopener noreferrer">Voir la dernière version sur GitHub</a></small></p></section></aside>`;
const q=s=>root.querySelector(s), panel=q('section'), info=q('#info'), list=q('#list'),auto=q('#auto'),search=q('[type=search]');
const key='cudy.sms.binding.v2',cmd='AT+CMGL="ALL"',mode='AT+CMGF=1';
let pair, busy=false,epoch=0;
function parse(raw){
 const parts=raw.replace(/\r/g,'').trim().replace(/\n[ \t]*OK\s*$/,'').split(/^[ \t]*\+CMGL:\s*(?=\d+\s*,)/m).slice(1);
 const items=[];
 for(const part of parts){
  const [line,...body]=part.split('\n'),m=line.match(/^(\d+)\s*,\s*"(REC READ|REC UNREAD)"\s*,\s*"([^"]*)"/);
  if(!m)continue;
  const d=line.match(/(\d\d)\/(\d\d)\/(\d\d),(\d\d:\d\d:\d\d)/);
  items.push({from:m[3]||'Inconnu',fresh:m[2]==='REC UNREAD',date:d?d[3]+'/'+d[2]+'/20'+d[1]+' · '+d[4]:'',stamp:d?d[0]:'',body:body.join('\n').trim()});
 }
 return items.sort((a,b)=>b.stamp.localeCompare(a.stamp));
}
function filter(){for(const card of list.children)card.hidden=!card.textContent.toLowerCase().includes(search.value.toLowerCase().trim())}
function show(raw){
 const items=parse(raw);list.replaceChildren();
 for(const x of items){
  const card=document.createElement('article'),title=document.createElement('strong');
  title.textContent=x.from+(x.fresh?' • Nouveau':'');
  card.append(title,document.createTextNode('\n'+x.date+'\n'+x.body));list.append(card);
 }
 info.textContent=items.length?items.length+' SMS reçus • '+new Date().toLocaleTimeString():'Aucun SMS reçu reconnu dans la réponse.';
 filter();
}
function path(el){
 const parts=[];
 while(el&&el!==document.body){
  if(el.id){parts.unshift('#'+CSS.escape(el.id));break}
  parts.unshift(el.localName+':nth-child('+(1+[...el.parentElement.children].indexOf(el))+')');el=el.parentElement;
 }
 return parts.join(' > ');
}
const fieldSel='textarea,input[type=text],input:not([type])',buttonSel='button,input[type=button],input[type=submit],a,[role=button]';
const label=b=>(b.innerText||b.value||b.title||'').trim();
function valid(f,b){
 return f?.matches(fieldSel)&&b?.matches(buttonSel)&&f.offsetWidth&&b.offsetWidth&&!f.disabled&&!f.readOnly&&!b.disabled&&
 /(^|\s)AT(\s|$)|commande\s+at|at command/i.test(document.body.innerText)&&
 !/reset|réinitial|supprim|delete|reboot|redémarr|save|enregistrer|appliquer/i.test(label(b))&&
 (!b.matches('a')||!b.getAttribute('href')||b.getAttribute('href').startsWith('#')||b.getAttribute('href').startsWith('javascript:'));
}
function restore(){
 try{
  const [a,b,t]=JSON.parse(localStorage.getItem(key)),f=document.querySelector(a),btn=document.querySelector(b);
  if(valid(f,btn)&&label(btn)===t)pair=[f,btn];
 }catch{}
}
function view(state){
 panel.hidden=state!=='panel';q('#open').hidden=state!=='closed';q('#hint').hidden=state!=='select';
}
function stop(){
 epoch++;busy=false;auto.checked=false;q('#read').disabled=false;
 window.removeEventListener('click',capture,true);
}
function open(){
 stop();view('panel');restore();
 info.textContent=pair&&valid(...pair)?'Prêt à lire les SMS.':'Ouvre Cellulaire → Commande AT, puis touche Associer pour désigner le champ et le bouton AT.';
}
let chosen;
function capture(e){
 if(e.composedPath().includes(host))return;
 e.preventDefault();e.stopImmediatePropagation();
 if(!chosen){
  const f=e.target.closest(fieldSel);
  if(!f||f.readOnly||f.disabled)return;
  chosen=f;q('span').textContent='2/2 • Touche le bouton qui exécute la commande AT.';return;
 }
 const b=e.target.closest(buttonSel);
 if(!b)return;
 stop();view('panel');
 if(!valid(chosen,b)||!confirm('Utiliser le bouton « '+label(b)+' » pour exécuter AT+CMGF=1 puis AT+CMGL="ALL" ?')){
  info.textContent='Association annulée. Vérifie que tu es dans Commande AT.';return;
 }
 pair=[chosen,b];
 try{localStorage.setItem(key,JSON.stringify([path(chosen),path(b),label(b)]))}catch{}
 read();
}
function outputs(f){
 const out=new Map();
 for(const node of document.querySelectorAll('pre,textarea,code,output,[readonly],td,div,span,p')){
  if(node===f||!node.offsetWidth||node.contains(host)||node.contains(f)||node.querySelector('div,pre,textarea,button,table'))continue;
  const s=(node.value||node.innerText||'').replace(/\r/g,'').trim();
  if(/(?:^|\n)\s*(OK|ERROR|\+CM[ES] ERROR:.*)$/.test(s))out.set(node,s);
 }
 return out;
}
function modeConfirmed(f){
 return [...outputs(f).values()].some(s=>/(?:^|\n)AT\+CMGF=1\s+OK$/.test(s));
}
async function ready(id){
 for(let tries=0;tries<60;tries++){
  if(id!==epoch)throw Error('Arrêt');
  if(!pair||!valid(...pair))restore();
  if(pair&&valid(...pair)&&!pair[1].classList?.contains('disabled')&&pair[1].getAttribute?.('aria-disabled')!=='true'){
   if(![mode,cmd,''].includes(pair[0].value.trim()))throw Error('Une autre commande est saisie. Elle a été conservée. Vide le champ pour lire les SMS.');
   return pair;
  }
  await new Promise(r=>setTimeout(r,250));
 }
 throw Error('Commande AT indisponible après 15 s. Vérifie que le bouton bleu est actif puis réessaie ou touche Associer.');
}
async function run(command,id){
 const [f,b]=await ready(id);
 if(id!==epoch)throw Error('Arrêt');
 if(command===mode&&modeConfirmed(f))return 'OK';
 const prev=outputs(f);
 f.value=command;f.dispatchEvent(new Event('input',{bubbles:true}));
 if(f.value!==command||id!==epoch)throw Error('Commande interrompue.');
 b.click();
 for(let i=0;i<50;i++){
  await new Promise(r=>setTimeout(r,200));
  if(id!==epoch)throw Error('Arrêt');
  const current=outputs(f);
  for(const [node,s] of current){
   if(prev.get(node)===s)continue;
   if(command===cmd&&s.includes(mode)&&!s.includes(cmd+'\n')&&!s.includes('+CMGL:'))continue;
   const pos=s.lastIndexOf(command+'\n'),reply=pos>=0?s.slice(pos+command.length).trim():s;
   if(/(?:^|\n)(ERROR|\+CM[ES] ERROR:.*)$/.test(reply))throw Error('Erreur du modem. Consulte la réponse dans Commande AT.');
   if(command===mode&&reply==='OK'||command===cmd&&(reply==='OK'||reply.includes('+CMGL:')))return reply;
  }
  for(const node of prev.keys())if(!current.has(node))prev.delete(node);
 }
 throw Error('Aucune nouvelle réponse identifiable. Vérifie le résultat AT ou utilise la lecture par collage.');
}
async function read(){
 if(busy||panel.hidden||document.hidden)return;
 if(!pair){auto.checked=false;info.textContent='Ouvre Commande AT puis touche Associer.';return}
 const id=++epoch;busy=true;q('#read').disabled=true;info.textContent='Lecture en cours…';list.replaceChildren();
 try{
  info.textContent='1/2 · Préparation du modem…';
  await run(mode,id);
  if(id!==epoch)return;
  info.textContent='2/2 · Lecture des SMS…';
  await new Promise(r=>setTimeout(r,1000));
  if(id!==epoch)return;
  const result=await run(cmd,id);
  if(id===epoch)show(result);
 }
 catch(err){if(id===epoch){auto.checked=false;info.textContent=err.message}}
 finally{if(id===epoch){busy=false;q('#read').disabled=false}}
}
q('#open').onclick=open;q('#cancel').onclick=open;
q('#close').onclick=()=>{stop();view('closed');list.replaceChildren();q('textarea').value='';search.value=''};
q('#bind').onclick=()=>{
 stop();chosen=null;view('select');q('span').textContent='1/2 • Touche le champ de saisie de la commande AT.';
 window.addEventListener('click',capture,true);
};
q('#read').onclick=read;search.oninput=filter;
q('#paste').onclick=()=>{stop();show(q('textarea').value)};
setInterval(()=>{if(auto.checked&&!document.hidden&&!panel.hidden)read()},60000);
})();
```
