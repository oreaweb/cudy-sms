# Cudy SMS · LT400 EU V3.0

Lecteur local de SMS pour Tampermonkey dans Microsoft Edge. Version 0.3.0, testée en simulation. La lecture directe reste à vérifier sur le routeur.

## Installation et mise à jour

1. Ouvre [Installer Cudy SMS](https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js) dans Edge avec Tampermonkey activé.
2. Confirme l’installation ou la mise à jour dans Tampermonkey, puis recharge la page du routeur. Si tu as installé une version antérieure, fais cette étape une fois pour activer les nouveaux liens de mise à jour.
3. Si Edge affiche du texte, copie le bloc [Code](#code) ci-dessous. Dans le tableau de bord Tampermonkey, ouvre le script existant ou crée un script, remplace le contenu et enregistre.

Les mises à jour suivent la branche `main` selon les réglages de Tampermonkey. Aucun compte GitHub requis.

## Lecture

1. Sur [le routeur](http://192.168.10.1/), ouvre **Cellulaire → Commande AT** puis **SMS**. Si la commande est déjà associée, touche **Actualiser**.
2. Pour configurer la lecture, utilise le bouton de réglages à côté d’Actualiser puis **Associer**. Désigne le champ vide et le bouton bleu d’exécution AT du routeur.
3. Les SMS sont triés du plus récent au plus ancien. Le filtre **Nouveaux** conserve les messages détectés comme non lus tant que le panneau reste ouvert. La recherche ignore les accents. L’icône de copie place le texte du message dans le presse-papiers si le navigateur le permet.
4. Le menu de réglages contient aussi la lecture par collage et l’actualisation toutes les 60 secondes lorsque l’onglet est visible. Fermer le panneau arrête l’actualisation et efface sa liste.

Le lecteur interroge uniquement la mémoire active avec `AT+CMGF=1` et `AT+CMGL="ALL"`. Les messages peuvent passer à l’état lu sur le modem. Le script ne les envoie pas à GitHub et ne les enregistre pas dans le stockage local. Seule l’association des contrôles AT y est conservée. Aucun envoi ni suppression.

## Code

```javascript
// ==UserScript==
// @name         Cudy SMS • LT400
// @namespace    local.cudy.sms
// @version      0.3.0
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
const icons={
 mail:'M3 5h18v14H3z M3 6l9 7 9-7',
 close:'M6 6l12 12M6 18L18 6',
 refresh:'M20 11a8 8 0 1 0-2 6M20 4v7h-7',
 settings:'M3 7h4m4 0h10M3 17h10m4 0h4M7 5h4v4H7zM13 15h4v4h-4z',
 search:'M18 10a7 7 0 1 1-14 0 7 7 0 0 1 14 0M16 15l5 6',
 copy:'M8 8h12v13H8zM15 5V3H4v13h1'
};
const icon=name=>'<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="'+icons[name]+'"/></svg>';
root.innerHTML=`
<style>
:host{all:initial}*{box-sizing:border-box}aside{font:15px/1.45 system-ui,sans-serif;color:#142e47}
[hidden]{display:none!important}button,input,textarea{font:inherit;color:inherit}
button,summary{cursor:pointer}button{border:0;display:inline-flex;align-items:center;justify-content:center;gap:7px;background:#edf3fa;border-radius:12px;padding:0 12px;min-height:44px;font-weight:600;white-space:nowrap}
button:active{transform:scale(.97)}button:disabled{opacity:.6}button:focus-visible,summary:focus-visible{outline:3px solid #0098ff}
#open,#hint,section{position:fixed;z-index:2147483646}
#open,#hint{bottom:calc(84px + env(safe-area-inset-bottom));right:14px;box-shadow:0 5px 22px #052d5540}
#open,#read,#bind,#paste{background:#006bca;color:white}
#open{border-radius:24px;padding:0 20px;min-height:48px}
#hint{max-width:min(360px,92vw);background:#143454;color:white;padding:14px;border-radius:16px}
#cancel{color:#143454;margin:6px}
section{inset:0;background:#06233d80;display:grid;place-items:center;overscroll-behavior:contain}
main{width:min(720px,95vw);height:min(800px,92vh);height:min(800px,92dvh);background:#f2f6fb;border-radius:23px;display:flex;flex-direction:column;overflow:hidden;box-shadow:0 16px 70px #001c3740}
header,nav,.line,.row,label{display:flex;align-items:center;gap:9px}
header,nav,#info{background:white;padding:16px 20px 0}
h2{font-size:23px;letter-spacing:-.6px;margin:0 auto 0 0}
#close,#prefs,.copy{width:44px;padding:0}
#prefs[aria-expanded=true],#fresh[aria-pressed=true]{background:#123d68;color:white}
#info{font-size:13px;color:#425b72;padding:8px 20px 12px;border-bottom:1px solid #dfe7ef;overflow:auto;max-height:22vh}
#read:disabled svg{animation:spin 1.2s linear infinite}@keyframes spin{to{transform:rotate(360deg)}}
nav{padding-top:12px}nav label{min-width:0;flex:1;background:#f2f6fb;border-radius:12px;padding:0 10px;color:#54718b}
nav label:focus-within{box-shadow:inset 0 0 0 2px #007ddd}
input[type=search]{width:100%;min-width:0;height:44px;font-size:16px;outline:none;border:none;background:transparent;color:#143454}
#inbox,#options{overflow:auto;overscroll-behavior:contain;padding:16px 20px;flex:1}
article,#empty,details,.setting{background:white;border:1px solid #dee8f2;border-radius:16px;padding:14px 16px;margin:0 0 12px}
article.fresh{border-left:4px solid #0075de}
.row{gap:10px}.avatar{flex:none;display:grid;place-items:center;width:40px;height:40px;border-radius:50%;background:#e2efff;color:#155da6;font-weight:700}
.sender{flex:1;min-width:0;overflow-wrap:anywhere;font-size:16px}
small{display:block;color:#546c83;font-size:13px}
em{display:inline-block;color:#006756;background:#d9f7ec;border-radius:10px;font:600 12px system-ui;padding:3px 8px;margin-left:6px}
.body{margin:10px 0 0;white-space:pre-wrap;overflow-wrap:anywhere;font-size:16px;line-height:1.55;user-select:text}
.copy{background:transparent;color:#426486;font-size:12px}
#empty{text-align:center;color:#47637b;padding:28px 12px}
#empty svg{display:block;margin:0 auto 10px;width:32px;height:32px}
#options label{padding:10px 0}input[type=checkbox]{width:20px;height:20px;accent-color:#006bca}
textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #aebfd0;font-size:16px;margin:10px 0}
summary{font-weight:600}a{color:#0064bd}
@media(max-width:540px),(max-height:480px){
main{width:100vw;height:100vh;height:100dvh;border-radius:0;padding:env(safe-area-inset-top) 0 env(safe-area-inset-bottom)}
header,nav,#inbox,#options{padding:10px 12px 0}#info{padding:6px 12px 9px}
header{gap:5px}h2{font-size:19px}#read{font-size:14px;padding:0 9px}article{padding:12px}
}
@media(max-width:365px){#read b{display:none}#read{width:44px}}
</style>
<aside>
<button id="open">${icon('mail')} SMS</button>
<div id="hint" hidden><span></span><button id="cancel">Annuler</button></div>
<section hidden role="dialog" aria-label="Messagerie SMS">
<main>
<header><h2>Mes SMS</h2>
<button id="read" aria-label="Actualiser">${icon('refresh')}<b>Actualiser</b></button>
<button id="prefs" aria-expanded="false" aria-label="Réglages" title="Réglages">${icon('settings')}</button>
<button id="close" aria-label="Fermer" title="Fermer">${icon('close')}</button></header>
<nav><label>${icon('search')}<input type="search" autocomplete="off" placeholder="Rechercher" aria-label="Numéro ou texte"></label>
<button id="fresh" aria-pressed="false">Nouveaux</button></nav>
<div id="info" role="status"></div>
<div id="inbox"><div id="list"></div><div id="empty">${icon('mail')}<div id="msg">Appuie sur Actualiser pour lire les SMS de la mémoire active.</div></div></div>
<div id="options" hidden>
<div class="setting"><strong>Réglages de lecture</strong>
<label><input type="checkbox" id="auto">Actualiser toutes les 60 s</label>
<small>Quand le panneau est ouvert et l’onglet visible. La lecture peut marquer les SMS comme lus. Seule la mémoire sélectionnée sur le modem est consultée.</small></div>
<div class="setting"><strong>Connexion au Cudy</strong><p>Dans Cellulaire → Commande AT, désigne le champ puis le bouton bleu du routeur.</p><button id="bind">Associer</button></div>
<details><summary>Lire par collage</summary><p>Exécute AT+CMGF=1 puis AT+CMGL="ALL" et colle la réponse.</p>
<textarea rows="4" placeholder="Réponse +CMGL…" autocomplete="off" spellcheck="false"></textarea><button id="paste">Afficher</button></details>
<small>Cudy SMS · v0.3.0 · <a href="https://github.com/oreaweb/cudy-sms" target="_blank" rel="noopener noreferrer">GitHub</a></small>
</div></main></section></aside>`;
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
let onlyNew=false,latest=[],newKeys=new Set();
function settings(on){
 q('#options').hidden=!on;q('#inbox').hidden=on;q('nav').hidden=on;
 q('#prefs').setAttribute('aria-expanded',String(on));
}
function resetList(){
 latest=[];newKeys.clear();onlyNew=false;search.value='';list.replaceChildren();
 q('#fresh').textContent='Nouveaux';q('#fresh').setAttribute('aria-pressed','false');
 q('#empty').hidden=false;q('#msg').textContent='Appuie sur Actualiser pour lire les SMS de la mémoire active.';
 settings(false);
}
const fold=s=>s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');
function filter(){
 const term=fold(search.value.trim());
 let count=0;
 latest.forEach((x,i)=>{
  const match=(!onlyNew||x.fresh)&&fold(x.from+' '+x.body).includes(term);
  list.children[i].hidden=!match;if(match)count++;
 });
 q('#empty').hidden=count>0;
 q('#msg').textContent=term?'Aucun résultat pour cette recherche.':onlyNew?'Aucun nouveau SMS.':'Aucun SMS reçu reconnu dans cette mémoire.';
 q('#fresh').setAttribute('aria-pressed',String(onlyNew));
}
function element(tag,cls,text){
 const node=document.createElement(tag);node.className=cls;node.textContent=text;return node;
}
async function copyBody(button,body){
 try{
  if(navigator.clipboard?.writeText)await navigator.clipboard.writeText(body.textContent);
  else{
   const range=document.createRange(),selection=window.getSelection();
   range.selectNodeContents(body);selection.removeAllRanges();selection.addRange(range);
   if(!document.execCommand('copy'))throw Error();
   selection.removeAllRanges();
  }
  button.textContent='Copié';setTimeout(()=>button.innerHTML=icon('copy'),1500);
 }catch{info.textContent='Copie indisponible. Maintiens le doigt sur le texte pour le sélectionner.'}
}
function show(raw){
 const scroll=q('#inbox').scrollTop;
 latest=parse(raw);list.replaceChildren();
 const current=new Set();
 for(const x of latest){
  const k=JSON.stringify([x.from,x.stamp,x.body]);
  x.fresh=x.fresh||newKeys.has(k);if(x.fresh)current.add(k);
  const card=element('article',x.fresh?'fresh':'',''),row=element('div','row','');
  const avatar=element('div','avatar',/^\+?\d+$/.test(x.from)?x.from.slice(-2):x.from.slice(0,2).toUpperCase());
  avatar.setAttribute('aria-hidden','true');
  const sender=element('div','sender','');
  sender.append(element('strong','',x.from));
  if(x.fresh)sender.append(element('em','','Nouveau'));
  sender.append(element('small','',x.date));
  const body=element('div','body',x.body),copy=element('button','copy','');
  copy.innerHTML=icon('copy');copy.title='Copier le texte';copy.setAttribute('aria-label',copy.title);
  copy.onclick=()=>copyBody(copy,body);
  row.append(avatar,sender,copy);card.append(row,body);list.append(card);
 }
 newKeys=current;
 const n=latest.length;
 q('#fresh').textContent='Nouveaux · '+latest.filter(x=>x.fresh).length;
 info.textContent=n+' SMS reçu'+(n>1?'s':'')+' · '+new Date().toLocaleTimeString('fr-FR')+(auto.checked?' · Auto 60 s':'');
 filter();q('#inbox').scrollTop=scroll;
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
 stop();view('panel');restore();settings(!pair||!valid(...pair));
 info.textContent=pair&&valid(...pair)?'Prêt à lire les SMS.':'Dans Commande AT, ouvre les réglages et touche Associer.';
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
 if(!pair){auto.checked=false;info.textContent='Ouvre Commande AT, puis Réglages → Associer.';return}
 const id=++epoch;busy=true;q('#read').disabled=true;info.textContent='Lecture en cours…';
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
q('#close').onclick=()=>{stop();view('closed');resetList();q('textarea').value='';search.value=''};
q('#bind').onclick=()=>{
 stop();settings(false);chosen=null;view('select');q('span').textContent='1/2 • Touche le champ de saisie de la commande AT.';
 window.addEventListener('click',capture,true);
};
q('#prefs').onclick=()=>settings(q('#options').hidden);
q('#fresh').onclick=()=>{onlyNew=!onlyNew;filter()};
q('#read').onclick=()=>{settings(false);read()};
panel.onkeydown=e=>{if(e.key==='Escape')q('#close').click()};
search.oninput=filter;
q('#paste').onclick=()=>{stop();resetList();show(q('textarea').value)};
setInterval(()=>{if(auto.checked&&!document.hidden&&!panel.hidden)read()},60000);
})();
```
