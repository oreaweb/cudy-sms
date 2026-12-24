# Cudy SMS · LT400 EU V3.0

Lecteur local de SMS pour Tampermonkey dans Microsoft Edge. Version 0.5.2, testée en simulation. La lecture directe reste à vérifier sur le routeur.

## Installation et mise à jour

1. Ouvre [Installer Cudy SMS](https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js) dans Edge avec Tampermonkey activé.
2. Confirme l’installation ou la mise à jour dans Tampermonkey, puis recharge la page du routeur. Si tu as installé une version antérieure, fais cette étape une fois pour activer les nouveaux liens de mise à jour.
3. Si Edge affiche du texte, copie le bloc [Code](#code) ci-dessous. Dans le tableau de bord Tampermonkey, ouvre le script existant ou crée un script, remplace le contenu et enregistre.

Les mises à jour suivent la branche `main` selon les réglages de Tampermonkey. Aucun compte GitHub requis.

## Accès rapide

Dans **Cellulaire → Commande AT**, ouvre **SMS** pour lancer la première lecture. L’association de la version précédente reste utilisable. Si nécessaire, utilise **Réglages → Associer** puis désigne le champ vide et le bouton bleu du routeur.

Depuis l’accueil, **SMS** retrouve la page mémorisée et recherche l’onglet **Paramètres** voisin de **Statistiques**, puis **Commande AT**. Si un onglet ne réagit pas, touche celui indiqué par le bandeau. La lecture démarre dès que la messagerie s’ouvre avec les contrôles associés. En cas de redirection vers la connexion, reconnecte-toi puis réessaie.

## Lecture et suppression

- **Actualiser** lit la mémoire active uniquement. Le modem peut marquer les messages comme lus. Le filtre **Nouveaux** conserve leur état initial pendant l’ouverture du panneau.
- L’actualisation toutes les 60 secondes est cochée à chaque ouverture et se suspend quand la page est masquée. Fermer le panneau arrête le minuteur. **Réglages** permet de décocher cette option ou de lire une réponse par collage.
- La **corbeille** lance la suppression d’un seul SMS. Tu as quatre secondes pour annuler. La suppression est définitive une fois la commande transmise. Évite de changer de mémoire ou d’utiliser les commandes AT dans un autre onglet pendant l’opération.
- Le lecteur relit l’emplacement avec `AT+CMGR` et compare l’expéditeur, la date, l’heure et le texte avant de demander `AT+CMGD=<index>`. Une réponse inattendue bloque la demande. Si le résultat est incertain, actualise avant de réessayer. Les messages collés ne peuvent pas être supprimés.

Si l’interface réaffiche la dernière commande envoyée par le script, le lecteur peut poursuivre l’opération. Une autre commande saisie dans le champ bloque la suppression et reste en place pour vérification.

Si le routeur recrée le champ AT pendant la vérification, le script vérifie à nouveau la réponse affichée et l’index du SMS avant de continuer. En cas de champ occupé, D1 indique un arrêt avant la relecture du SMS et D2 un arrêt avant l’ordre de suppression. La lecture automatique est alors suspendue pour laisser le diagnostic visible. Les saisies manuelles sont préservées.

Le script mémorise localement les sélecteurs des contrôles et le chemin de la page AT. Aucun SMS n’est enregistré dans le stockage local ni envoyé à GitHub.

## Envoi expérimental

Choisis **Nouveau SMS** ou **Répondre** sur un SMS provenant d’un numéro compatible. Utilise un mobile français en 06 ou 07 ou un numéro international commençant par + ou 00. Les numéros courts et les expéditeurs alphanumériques sont exclus. Le texte est limité à 70 caractères pour ce premier essai. Vérifie le numéro, le message et le tarif avant de confirmer l’envoi depuis la SIM du routeur.

Le script utilise le formulaire SMS local du Cudy. Certains firmwares demandent une seconde étape via `sendsms`. Le script traite une redirection explicite sans relancer automatiquement une demande incertaine. Le routeur peut conserver le numéro et le contenu dans sa boîte d’envoi ou ses journaux. Le succès annoncé par le routeur ne garantit pas la livraison. Vérifie la réception sur le téléphone avant tout nouvel essai. La compatibilité avec le LT400 EU 3.0 reste à confirmer.

## Diagnostic d’envoi

Dans **SMS → Réglages → Tester sans envoyer**, le script ouvre le formulaire local en lecture seule et interroge le modem avec `AT+CSMS?`. La capacité annoncée par le modem ne garantit pas la livraison. Le rapport résume la dernière tentative effectuée depuis le chargement de la page, sans reprendre le numéro, le message ou les identifiants. Il ne consulte pas l’historique des envois et ne relance aucun SMS.

## Test manuel de l’invite AT

Ferme la messagerie et n’utilise qu’un onglet du routeur. Dans Commande AT, active le mode texte avec `AT+CMGF=1`. Une fois la réponse OK reçue, saisis `AT+CMGS="<numéro international>"` avec le numéro de ton choix et utilise le bouton bleu. Après une nouvelle invite `>`, le bouton **Préparer « test » + Ctrl+Z** remplit le champ supérieur. Il ne valide rien. Vérifie le destinataire et touche une seule fois **Commande AT** pour tenter l’envoi. Facturation possible.

La présence de l’invite ne garantit pas que le routeur accepte une deuxième saisie dans la même session. Attends la réponse avant toute autre commande. En l’absence de confirmation, vérifie la réception avant tout nouvel essai. Masquer le panneau ne ferme pas la session du modem.

## Code

```javascript
// ==UserScript==
// @name         Cudy SMS • LT400
// @namespace    local.cudy.sms
// @version      0.5.2
// @homepageURL  https://github.com/oreaweb/cudy-sms
// @updateURL    https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js
// @downloadURL  https://raw.githubusercontent.com/oreaweb/cudy-sms/main/Cudy-SMS.user.js
// @description  Lecture, envoi expérimental et suppression individuelle des SMS du LT400.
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
 trash:'M3 6h18M9 6V3h6v3M5 6l1 15h12l1-15M10 10v7m4-7v7',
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
#open{border-radius:36px;padding:0 26px;min-height:64px;font-size:21px;gap:11px;border:2px solid white}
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
#open svg{width:27px;height:27px}.trash{background:#fff0f1;color:#b22739;width:44px;min-width:44px;padding:0}
#undo{background:#b22739;color:white;margin:6px 12px;align-self:center}
#info{overflow-wrap:anywhere}
@media(max-width:440px){.avatar{display:none}.row{gap:4px}article{padding:10px}.sender{font-size:15px}}
#compose{overflow:auto;padding:16px;flex:1}
#compose label{display:block;font-weight:600;margin:8px 0}
#recipient{display:block;width:100%;padding:12px;border:1px solid #aebfd0;border-radius:10px;font-size:17px}
#draft{margin:0;resize:vertical}#send,#write{background:#006bca;color:white}
#delivery{font-weight:600;overflow-wrap:anywhere}.reply{margin-top:12px;color:#075992}
#write{margin:0 0 12px;min-width:140px}
#trial{position:fixed;z-index:2147483647;bottom:calc(82px + env(safe-area-inset-bottom));right:12px;width:min(365px,94vw);padding:14px;background:#123d68;color:white;border-radius:16px;box-shadow:0 6px 24px #1235}
#trial button{color:#123d68;margin:8px 4px 0 0}
</style>
<aside>
<button id="open">${icon('mail')} SMS</button>
<div id="hint" hidden><span></span><button id="cancel">Annuler</button></div>
<div id="trial" hidden><div id="trialText" role="status"></div><button id="prepare">Préparer « test » + Ctrl+Z</button><button id="dismissTest">Masquer</button></div>
<section hidden role="dialog" aria-label="Messagerie SMS">
<main>
<header><h2>Mes SMS</h2>
<button id="read" aria-label="Actualiser">${icon('refresh')}<b>Actualiser</b></button>
<button id="prefs" aria-expanded="false" aria-label="Réglages" title="Réglages">${icon('settings')}</button>
<button id="close" aria-label="Fermer" title="Fermer">${icon('close')}</button></header>
<nav><label>${icon('search')}<input type="search" autocomplete="off" placeholder="Rechercher" aria-label="Numéro ou texte"></label>
<button id="fresh" aria-pressed="false">Nouveaux</button></nav>
<div id="info" role="status"></div>
<button id="undo" hidden>Annuler la suppression</button><div id="inbox"><button id="write">＋ Nouveau SMS</button><div id="list"></div><div id="empty">${icon('mail')}<div id="msg">Appuie sur Actualiser pour lire les SMS de la mémoire active.</div></div></div>
<div id="options" hidden>
<div class="setting"><strong>Réglages de lecture</strong>
<label><input type="checkbox" id="auto" checked>Actualiser toutes les 60 s</label>
<small>Quand le panneau est ouvert et l’onglet visible. La lecture peut marquer les SMS comme lus. Seule la mémoire sélectionnée sur le modem est consultée.</small></div>
<div class="setting"><strong>Diagnostic d’envoi</strong><p>Lit les capacités du modem et le formulaire du routeur, sans envoyer de SMS.</p><button id="diagnose">Tester sans envoyer</button><p id="report" style="white-space:pre-line" role="status"></p></div>
<div class="setting"><strong>Connexion au Cudy</strong><p>Dans Cellulaire → Commande AT, désigne le champ puis le bouton bleu du routeur.</p><button id="bind">Associer</button></div>
<details><summary>Lire par collage</summary><p>Exécute AT+CMGF=1 puis AT+CMGL="ALL" et colle la réponse.</p>
<textarea rows="4" placeholder="Réponse +CMGL…" autocomplete="off" spellcheck="false"></textarea><button id="paste">Afficher</button></details>
<small>Cudy SMS · v0.5.2 · <a href="https://github.com/oreaweb/cudy-sms" target="_blank" rel="noopener noreferrer">GitHub</a></small>
</div>
<div id="compose" hidden><div class="setting">
<label for="recipient">Destinataire</label>
<input id="recipient" type="tel" autocomplete="off" placeholder="06, 07 ou numéro international avec +">
<label for="draft">Message</label>
<textarea id="draft" rows="4" placeholder="Ton message…" spellcheck="false" autocomplete="off"></textarea>
<small><b id="count"></b> · Un SMS court, sans emoji. Accents acceptés.</small>
<p role="status" id="delivery"></p>
<div class="line"><button id="back">Retour</button><button id="send" disabled>Envoyer</button></div>
</div></div></main></section></aside>`;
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
  items.push({index:Number(m[1]),from:m[3]||'Inconnu',fresh:m[2]==='REC UNREAD',date:d?d[3]+'/'+d[2]+'/20'+d[1]+' · '+d[4]:'',stamp:d?d[0]:'',body:body.join('\n').trim()});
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
function show(raw,live=false){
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
  row.append(avatar,sender,copy);
  if(live&&x.stamp&&Number.isSafeInteger(x.index)){
   const trash=element('button','trash','');
   trash.innerHTML=icon('trash');trash.title='Supprimer ce SMS';trash.setAttribute('aria-label',trash.title);
   trash.onclick=e=>{if(e.isTrusted)removeOne(x)};
   row.append(trash);
  }
  card.append(row,body);
  const number=numberForSMS(x.from);
  if(live&&number){
   const reply=element('button','reply','Répondre');
   reply.onclick=()=>compose(true,number);card.append(reply);
  }
  list.append(card);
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
let refreshTimer;
function schedule(){
 clearInterval(refreshTimer);
 if(auto.checked&&!panel.hidden&&pair){
  refreshTimer=setInterval(()=>{
   if(auto.checked&&!document.hidden&&!panel.hidden&&!busy&&!deleting)read();
  },60000);
 }
}
auto.onchange=()=>{
 schedule();
 if(/^\d+ SMS reçu/.test(info.textContent)){
  info.textContent=info.textContent.replace(/ · Auto 60 s$/,'')+(auto.checked?' · Auto 60 s':'');
 }
};
function stop(){
 clearInterval(refreshTimer);
 epoch++;busy=false;auto.checked=false;q('#write').disabled=q('#read').disabled=q('#diagnose').disabled=false;
 window.removeEventListener('click',capture,true);
}
const routeKey=key+'.page',pendingKey=key+'.jump';
const sleep=ms=>new Promise(resolve=>setTimeout(resolve,ms));
function safeRoute(p){
 return typeof p==='string'&&/^\/cgi-bin\/luci\/admin\/[a-z0-9_/-]+$/i.test(p)&&!/(reboot|reset|logout|remove|delete|flash|upgrade)/i.test(p);
}
function remember(){
 try{if(pair&&valid(...pair)&&safeRoute(location.pathname))localStorage.setItem(routeKey,location.pathname)}catch{}
}
function visibleTabs(){
 const tabs=[];
 for(const node of document.querySelectorAll('a,button,li,span,div,label,[role=tab],[data-toggle=tab]')){
  if(!node.offsetWidth||node.children?.length>6||node.closest?.('footer,.navbar-fixed-bottom,[role=contentinfo]'))continue;
  const text=fold((node.innerText||'').trim().replace(/\s+/g,' '));
  if(!/^(statut|status|statistiques|statistics|parametres|settings|commandes? at|at commands?|apn|parametres de donnees|data settings)$/.test(text))continue;
  const target=node.closest?.('a,button,[role=tab],[data-toggle=tab],[onclick]')||node;
  if(target.disabled||target.matches?.('button[type=submit]'))continue;
  const href=target.getAttribute?.('href')||'';
  if(href&&!href.startsWith('#')&&!/^javascript:\s*(?:void\s*\(\s*0\s*\))?;?$/i.test(href)&&
     !(target.origin===location.origin&&target.pathname===location.pathname))continue;
  const rect=target.getBoundingClientRect();
  if(rect.width&&rect.height&&getComputedStyle(target).visibility!=='hidden'){
   tabs.push({target,text,y:rect.top+rect.height/2,priority:target.matches('a,button,[role=tab],[onclick],[data-toggle=tab]')?0:1});
  }
 }
 return tabs.sort((a,b)=>a.priority-b.priority);
}
function pickTab(tabs,at){
 const target=at?/^(commandes? at|at commands?)$/:/^(parametres|settings)$/;
 const sibling=at?/^(apn|parametres de donnees|data settings)$/:/^(statut|status|statistiques|statistics)$/;
 const choices=tabs.filter(t=>target.test(t.text)), peers=tabs.filter(t=>sibling.test(t.text));
 const aligned=choices.find(t=>peers.some(p=>Math.abs(p.y-t.y)<26));
 if(aligned)return aligned.target;
 if(at)return choices[0]?.target;
 // Avoid the global settings menu even when the cellular tabs wrap.
 for(const t of choices){
  const group=t.target.closest('ul,[role=tablist],.nav,.btn-group');
  if(group&&peers.some(p=>group.contains(p.target)))return t.target;
 }
}
let jumping=false;
function cancelJump(){
 jumping=false;stop();view('closed');
}
async function jump(resume=false){
 let dest;
 try{dest=localStorage.getItem(routeKey)}catch{}
 restore();
 if(pair&&valid(...pair)){remember();open();return}
 if(!resume&&safeRoute(dest)&&dest!==location.pathname&&!pickTab(visibleTabs(),true)){
  try{sessionStorage.setItem(pendingKey,String(Date.now()));location.assign(dest);return}catch{}
 }
 if(!resume&&!dest&&!/Cellulaire|Cellular|Commande AT|AT Command/i.test(document.body.innerText)){open();return}
 const token=++epoch;
 jumping=true;view('select');
 const hint=q('#hint span');
 hint.textContent='Ouverture de la commande AT…';
 let last=-10,stage='',attempts=0,visible=0;
 try{
  for(let i=0;i<60;i++){
   if(token!==epoch)return;
   restore();
   if(pair&&valid(...pair)){remember();jumping=false;open();return}
   const tabs=visibleTabs(),link=pickTab(tabs,true);
   const fieldVisible=link&&[...document.querySelectorAll(fieldSel)].some(f=>f.offsetWidth&&!f.readOnly&&!f.disabled&&
     /(?:^|\n)\s*(?:Commande|Command)\s*:?\s*(?:\n|$)/im.test(document.body.innerText));
   if(fieldVisible){
    if(++visible>=4){jumping=false;open();return}
   }else{
    visible=0;
    const target=link||pickTab(tabs,false),next=link?'Commande AT':'Paramètres';
    if(stage!==next){stage=next;attempts=0;last=-10}
    hint.textContent=attempts>=2?'Touche « '+next+' » dans Cellulaire pour continuer.':'Ouverture de Cellulaire → '+next+'…';
    if(target&&attempts<2&&i-last>=9){
     attempts++;last=i;target.click();
    }
   }
   await sleep(200);
  }
 }catch{if(token!==epoch)return}
 if(token!==epoch)return;
 hint.textContent='Ouvre Cellulaire → Paramètres → Commande AT, puis retouche SMS.';
 await sleep(4000);
 if(token===epoch)cancelJump();
}
function resumeJump(){
 try{
  const time=Number(sessionStorage.getItem(pendingKey));sessionStorage.removeItem(pendingKey);
  if(time&&Date.now()-time<20000&&location.pathname===localStorage.getItem(routeKey))jump(true);
 }catch{}
}
function open(){
 stop();view('panel');restore();auto.checked=true;
 const connected=pair&&valid(...pair);
 settings(!connected);
 if(connected){schedule();read();return}
 info.textContent='Dans Commande AT, ouvre les réglages et touche Associer.';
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
 stop();view('panel');auto.checked=true;
 if(!valid(chosen,b)||!confirm('Utiliser le bouton « '+label(b)+' » pour exécuter AT+CMGF=1 puis AT+CMGL="ALL" ?')){
  info.textContent='Association annulée. Vérifie que tu es dans Commande AT.';return;
 }
 pair=[chosen,b];remember();
 try{localStorage.setItem(key,JSON.stringify([path(chosen),path(b),label(b)]))}catch{}
 schedule();read();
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
// Some firmware versions rewrite the input while rendering a response.
// Only reuse values observed in our own transaction, never a manual edit.
const submitted=new WeakMap(),edited=new WeakSet();
function noticeEdit(e){
 const f=e.target;
 if(!e.isTrusted||!f||typeof f.value!=='string')return;
 if(!submitted.has(f)&&pair?.[0]!==f){
  if(!deleting||!f.matches?.(fieldSel))return;
  // A new input can receive a keystroke before restore() reacquires it.
 }
 editSerial++;submitted.delete(f);
 if(f.value.trim())edited.add(f);else edited.delete(f);
}
window.addEventListener?.('input',noticeEdit,true);
function normalAT(value){
 return value.trim().replace(/&(?:quot|#34|#x22);|%22|[“”]/gi,'"')
  .replace(/\\+"/g,'"').replace(/[\s\u200b-\u200f\ufeff]/g,'').toUpperCase();
}
function available(f){
 const value=f.value.trim(),last=submitted.get(f);
 if(!value)return true;
 if(edited.has(f))return false;
 if(value===mode||value===cmd)return true;
 if(!last)return false;
 return value===last.echo||normalAT(value)===normalAT(last.command);
}
function inputError(command,f){
 const stage=command.startsWith('AT+CMGD=')?'D2':command.startsWith('AT+CMGR=')?'D1':'L';
 const kind=edited.has(f)?'saisie manuelle':/^AT\+CMGL/i.test(f.value.trim())?'liste':/^AT\+CMGR/i.test(f.value.trim())?'lecture':/^AT\+CMGD/i.test(f.value.trim())?'suppression':'autre valeur';
 return Error('Champ AT occupé ('+stage+' · '+kind+'). Saisie conservée. Vide le champ Commande puis actualise.');
}
// The AT form can be rebuilt after a response. Bind the handoff to the
// verified message and this action rather than to the lifetime of a DOM node.
let editSerial=0;
function matchesCheck(value,check){
 const normalized=normalAT(value).replace(/(?:\\R|\\N|\\0|\x00)+$/g,'');
 return normalized===check;
}
function canProceed(f,command,proof,id){
 if(!proof)return available(f);
 if(id!==proof.id||editSerial!==proof.serial||edited.has(f)||
    command!=='AT+CMGD='+proof.sms.index||!deleting||issued)return false;
 const value=f.value.trim();
 if(value&&!matchesCheck(value,proof.check))return false;
 // Recheck the echoed command and its response after the router has settled.
 return [...outputs(f).values()].some(text=>text.startsWith(proof.check+'\n')&&
   text.slice(proof.check.length).trim()===proof.reply&&sameMessage(proof.sms,proof.reply));
}
async function ready(id,command,proof){
 for(let tries=0;tries<60;tries++){
  if(id!==epoch)throw Error('Arrêt');
  if(!pair||!valid(...pair))restore();
  if(pair&&valid(...pair)&&!pair[1].classList?.contains('disabled')&&pair[1].getAttribute?.('aria-disabled')!=='true'){
   if(!canProceed(pair[0],command,proof,id)){
    if(proof&&matchesCheck(pair[0].value,proof.check)&&!edited.has(pair[0]))throw Error('D2 · La réponse du modem a changé. Actualise les SMS.');
    throw inputError(command,pair[0]);
   }
   return pair;
  }
  await new Promise(r=>setTimeout(r,250));
 }
 throw Error('Commande AT indisponible après 15 s. Vérifie que le bouton bleu est actif puis réessaie ou touche Associer.');
}
async function run(command,id,proof){
 const special=/^AT\+CMG[RD]=\d+$/.test(command);
 const erase=command.startsWith('AT+CMGD=');
 const [f,b]=await ready(id,command,proof);
 if(id!==epoch)throw Error('Arrêt');
 if(!canProceed(f,command,proof,id))throw inputError(command,f);
 if(command===mode&&modeConfirmed(f))return 'OK';
 if(erase&&(!special||!deleting||!proof||issued||document.hidden||panel.hidden))throw Error('Vérification interrompue.');
 const prev=outputs(f);
 try{
 f.value=command;f.dispatchEvent(new Event('input',{bubbles:true}));
 if(f.value!==command||id!==epoch||(erase&&proof.serial!==editSerial))throw Error('Commande interrompue.');
 edited.delete(f);
 const own={command,echo:command};
 submitted.set(f,own);
 function completed(reply){
  // Record the exact output-side value only after a matching, successful reply.
  const value=f.value.trim();
  if(submitted.get(f)===own&&!edited.has(f)&&value&&
     (!/^AT[+&]/i.test(value)||normalAT(value).startsWith(command.split('=')[0]+'='))){
    own.echo=value;
  }
  return reply;
 }
 if(erase){issued=true;q('#undo').hidden=true;info.textContent='Suppression en cours…'}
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
   if(special&&s.startsWith(command+'\n')&&(erase?reply==='OK':reply.startsWith('+CMGR:')))return completed(reply);
   if(command==='AT+CSMS?'&&/^\+CSMS:/m.test(reply))return completed(reply);
   if(command===mode&&reply==='OK'||command===cmd&&(reply==='OK'||reply.includes('+CMGL:')))return completed(reply);
  }
  for(const node of prev.keys())if(!current.has(node))prev.delete(node);
 }
 throw Error('Aucune nouvelle réponse identifiable. Vérifie le résultat AT ou utilise la lecture par collage.');
 }finally{if(erase||command==='AT+CSMS?')clearCommand(f,command)}
}
let deleting=false, issued=false;
function clearCommand(f,c){
 if(edited.has(f)||!available(f)||submitted.get(f)?.command!==c)return;
 f.value='';f.dispatchEvent(new Event('input',{bubbles:true}));
 // Never leave a deletion command in the input if the UI immediately restores it.
 if(available(f)&&!edited.has(f))f.value='';
}
function sameMessage(x,reply){
 const body=reply.replace(/\r/g,'').trim().replace(/\n\s*OK$/,'').trim();
 if(!/^\+CMGR:\s*"REC (?:READ|UNREAD)",/.test(body))return false;
 const rows=parse(body.replace(/^\+CMGR:\s*/,'+CMGL: '+x.index+',')+'\nOK');
 return rows.length===1&&!!x.stamp&&rows[0].from===x.from&&rows[0].stamp===x.stamp&&rows[0].body===x.body;
}
async function removeOne(x){
 if(busy||deleting||!latest.includes(x)||!Number.isSafeInteger(x.index)||x.index<0)return;
 const id=++epoch;
 const undo=q('#undo'),readBtn=q('#read');
 busy=deleting=true;issued=false;
 readBtn.disabled=q('#prefs').disabled=true;undo.hidden=false;
 let refresh=false;
 try{
  for(let n=4;n>0;n--){
   info.textContent='Suppression dans '+n+' s · '+x.from+' · '+x.date;
   await sleep(1000);
   if(id!==epoch||document.hidden||panel.hidden)return;
  }
  info.textContent='Vérification du SMS…';
  const check='AT+CMGR='+x.index;
  // A prior interrupted check can leave an identical response on screen.
  if(pair&&[...outputs(pair[0]).values()].some(s=>s.startsWith(check+'\n'))){
   await run(mode,id);
   await sleep(1000);
   if(id!==epoch||document.hidden||panel.hidden)return;
  }
  const serial=editSerial;
  const verified=await run(check,id);
  if(id!==epoch)return;
  if(!sameMessage(x,verified))throw Error('SMS différent ou introuvable. Actualise la liste.');
  const proof={id,serial,check,reply:verified,sms:x};
  await sleep(1000);
  if(id!==epoch||document.hidden||panel.hidden)return;

  await run('AT+CMGD='+x.index,id,proof);
  if(pair&&!valid(...pair))restore();
  if(pair&&editSerial===serial&&matchesCheck(pair[0].value,'AT+CMGD='+x.index)&&!edited.has(pair[0])){
   pair[0].value='';
  }
  refresh=true;
 }catch(err){
  if(id===epoch){auto.checked=false;clearInterval(refreshTimer);info.textContent=issued?'Suppression non confirmée. Actualise avant de réessayer.':'Aucune suppression. '+err.message;}
 }finally{
  undo.hidden=true;deleting=false;issued=false;readBtn.disabled=q('#prefs').disabled=false;
  busy=false;
  if(id===epoch&&refresh&&!panel.hidden&&!document.hidden)await read();
  else if(id===epoch&&document.hidden)info.textContent='Actualise la liste pour vérifier les SMS.';
 }
}
q('#undo').onclick=()=>{
 if(!deleting||issued)return;
 epoch++;q('#undo').hidden=true;info.textContent='Suppression annulée.';
};
async function read(){
 if(composing||deleting||busy||panel.hidden||document.hidden)return;
 if(!pair){auto.checked=false;info.textContent='Ouvre Commande AT, puis Réglages → Associer.';return}
 const id=++epoch;busy=true;q('#write').disabled=q('#read').disabled=q('#diagnose').disabled=true;info.textContent='Lecture en cours…';
 try{
  info.textContent='1/2 · Préparation du modem…';
  await run(mode,id);
  if(id!==epoch)return;
  info.textContent='2/2 · Lecture des SMS…';
  await new Promise(r=>setTimeout(r,1000));
  if(id!==epoch)return;
  const result=await run(cmd,id);
  if(id===epoch){remember();show(result,true)}
 }
 catch(err){if(id===epoch){auto.checked=false;clearInterval(refreshTimer);info.textContent=err.message}}
 finally{if(id===epoch){busy=false;q('#write').disabled=q('#read').disabled=q('#diagnose').disabled=false}}
}
let lastSend='Aucun essai depuis le chargement',diagnosing=false;
function statusSMS(r){
 const cms=r.body.match(/^\+CMS ERROR:\s*(\d{1,4})\s*$/im);
 const label=cms?'CMS '+cms[1]:/^\+CMGS:\s*\d+/im.test(r.body)?'CMGS':/^(OK|Sent|Success)$/i.test(r.body.trim())?'OK':/sendsms/i.test(r.body)?'mention sendsms':/smsbox=send|outbox|boîte d.envoi/i.test(r.body)?'boîte d’envoi':'autre réponse';
 return (r.redirected?'redirection · ':'')+(r.route||'réponse')+' · '+label;
}
function inspectSMS(html){
 const formData=formDataSMS(html,'','');
 if(!formData)return 'Formulaire non reconnu ou session expirée';
 const encoding=formData instanceof FormData?'multipart':'urlencoded';
 return 'Formulaire reconnu · '+encoding+' · '+(/sendsms\b/i.test(html)?'sendsms mentionné':'sendsms non indiqué');
}
function reportService(reply){
 const m=reply.match(/^\+CSMS:\s*(\d+),\s*([01]),\s*([01]),\s*([01])\s*$/m);
 if(!m)return 'Réponse non reconnue';
 return 'SMS sortants '+(m[3]==='1'?'pris en charge':'non pris en charge')+' (service '+m[1]+')';
}
async function diagnostic(){
 if(busy||deleting||sending||composing||diagnosing||panel.hidden)return;
 diagnosing=busy=true;
 const id=++epoch,out=q('#report');
 const lock=v=>{for(const selector of ['#diagnose','#read','#prefs','#bind','#paste','#write'])q(selector).disabled=v};
 lock(true);out.textContent='Vérification locale en cours…';
 let web='Page SMS inaccessible',modem='Commande AT indisponible';
 try{
  try{
   const r=await requestSMS(smsBase+'smsnew?nomodal=&iface=4g',{method:'GET',redirect:'error'});
   web=inspectSMS(r.body);
  }catch{}
  if(id!==epoch||panel.hidden||document.hidden)return;
  if(pair){
   try{modem=reportService(await run('AT+CSMS?',id))}catch{modem='Réponse AT indisponible'}
  }
  if(id===epoch)out.textContent='Modem · '+modem+'\nCudy · '+web+'\nDernier essai · '+lastSend+'\nAucun SMS envoyé par ce contrôle.';
 }finally{
  diagnosing=false;
  if(id===epoch){busy=false;lock(false)}
 }
}
q('#diagnose').onclick=diagnostic;
let composing=false,sending=false,submittedSMS=false;
const smsBase='/cgi-bin/luci/admin/network/gcom/sms/';
const phoneField=q('#recipient'),draft=q('#draft'),statusLine=q('#delivery');
function numberForSMS(value){
 const n=value.replace(/[ .()-]/g,'').replace(/^00/,'+');
 if(/^0[67]\d{8}$/.test(n))return '+33'+n.slice(1);
 return /^\+[1-9]\d{7,14}$/.test(n)?n:'';
}
function validText(text){
 return text.trim().length>0&&text.length<=70&&!/[\x00-\x09\x0b-\x1f\x7f\ud800-\udfff\u202a-\u202e\u2066-\u2069]/.test(text);
}
function hexSMS(text){
 return Array.from(text,c=>c.charCodeAt(0).toString(16).padStart(4,'0')).join('').toUpperCase();
}
function updateDraft(){
 q('#count').textContent=draft.value.length+' / 70';
 q('#send').disabled=sending||submittedSMS||!numberForSMS(phoneField.value)||!validText(draft.value);
}
function compose(on,to=''){
 if(sending||deleting||(on&&busy))return;
 composing=on;
 q('#compose').hidden=!on;
 for(const id of ['#read','#prefs','#info','nav','#inbox'])q(id).hidden=on;
 q('#options').hidden=true;
 q('#prefs').setAttribute('aria-expanded','false');
 q('h2').textContent=on?'Nouveau SMS':'Mes SMS';
 if(on){
  q('#report').textContent='';clearInterval(refreshTimer);
  phoneField.disabled=draft.disabled=false;phoneField.value=to;draft.value='';submittedSMS=false;
  statusLine.textContent='Envoi expérimental via la SIM du Cudy. Vérifie le numéro et le tarif de ton forfait.';
  updateDraft();(to?draft:phoneField).focus();
 }else{
  phoneField.value=draft.value=statusLine.textContent='';
  settings(!pair||!valid(...pair));
  if(!panel.hidden)schedule();
 }
}
async function requestSMS(url,options={}){
 const controller=new AbortController(),timeout=setTimeout(()=>controller.abort(),30000);
 try{
  const response=await fetch(url,{mode:'same-origin',credentials:'same-origin',cache:'no-store',signal:controller.signal,...options});
  if(!response.ok)throw Error('HTTP '+response.status);
  const end=response.url?new URL(response.url).pathname.split('/').pop():'';
  const route=['sendsms','smsnew','smslist','sms'].includes(end)?end:'autre page';
  return {body:await response.text(),redirected:response.redirected,route};
 }finally{clearTimeout(timeout)}
}
function formDataSMS(html,phone,text){
 const doc=new DOMParser().parseFromString(html,'text/html');
 const form=[...doc.forms].find(f=>f.elements.namedItem('cbid.smsnew.1.phone')&&f.elements.namedItem('cbid.smsnew.1.content'));
 if(!form)return null;
 const val=name=>form.elements.namedItem(name)?.value;
 if(!val('token'))return null;
 const data=form.enctype==='multipart/form-data'?new FormData():new URLSearchParams();
 data.set('token',val('token'));data.set('timeclock',val('timeclock')??'0');
 data.set('cbi.submit','1');data.set('cbid.smsnew.1.phone',phone);
 data.set('cbid.smsnew.1.content',text);data.set('cbid.smsnew.1.send',val('cbid.smsnew.1.send')||'Send');
 return data;
}
function needsSend(r){
 if(r.redirected||/\+CMGS:|\+CMS ERROR|^ERROR/im.test(r.body))return false;
 return /<script\b[^>]*>(?:(?!<\/script>)[\s\S])*?(?:location(?:\.href)?\s*=|location\.(?:replace|assign)\s*\()\s*['"][^'"\s]*\/admin\/network\/gcom\/sms\/sendsms\?/i.test(r.body);
}
async function transmit(phone,text,transport=requestSMS,build=formDataSMS){
 const url=smsBase+'smsnew?nomodal=&iface=4g';
 const form=await transport(url);
 const data=build(form.body,phone,text);
 if(!data)throw Error('form');
 submittedSMS=true;lastSend='Formulaire soumis, résultat inconnu';
 let result=await transport(url,{method:'POST',body:data});
 lastSend=statusSMS(result);
 // A normal redirect was already followed by fetch. Never repeat it.
 if(needsSend(result)){
  lastSend='Étape sendsms, résultat inconnu';
  result=await transport(smsBase+'sendsms?iface=4g&phone='+hexSMS(phone)+'&content='+hexSMS(text),{redirect:'error'});
 }
 lastSend=statusSMS(result);
 const answer=result.body.trim();
 if(/^\+CMS ERROR:|^ERROR$/im.test(answer))return 'Le modem a signalé une erreur. Vérifie la ligne avant tout nouvel essai.';
 if(/^\+CMGS:\s*\d+(?:,[^\n]*)?\s+OK$/i.test(answer))return 'Envoi accepté par le modem. Livraison non confirmée.';
 if(/^(OK|Sent|Success)$/i.test(answer))return 'Le routeur signale un succès. Livraison non confirmée.';
 return 'Envoi non confirmé. Vérifie la réception avant tout nouvel essai.';
}
async function sendSMS(event){
 if(!event.isTrusted||!composing||sending||submittedSMS||busy||deleting||panel.hidden||document.hidden)return;
 const phone=numberForSMS(phoneField.value),text=draft.value;
 if(!phone||!validText(text)||!confirm('Envoyer depuis la SIM du Cudy au '+phone+' ?\n\n'+text+'\n\nFacturation possible selon ton forfait.'))return;
 sending=true;phoneField.disabled=draft.disabled=q('#back').disabled=q('#close').disabled=true;
 statusLine.textContent='Envoi en cours…';updateDraft();
 try{statusLine.textContent=await transmit(phone,text)+' · '+lastSend}
 catch{statusLine.textContent=submittedSMS?'Envoi incertain. Aucun renvoi automatique. Vérifie la réception.':'Aucun envoi. Formulaire SMS indisponible. Vérifie la connexion au Cudy.'}
 finally{
  sending=false;q('#back').disabled=q('#close').disabled=false;
  phoneField.disabled=draft.disabled=submittedSMS;updateDraft();
 }
}
q('#write').onclick=()=>compose(true);
q('#back').onclick=()=>compose(false);
q('#send').onclick=sendSMS;
phoneField.oninput=draft.oninput=updateDraft;

q('#open').onclick=()=>jump();q('#cancel').onclick=()=>jumping?cancelJump():open();
q('#close').onclick=()=>{if(issued||sending)return;
 if(diagnosing){for(const selector of ['#diagnose','#prefs','#bind','#paste'])q(selector).disabled=false}
 stop();view('closed');if(composing)compose(false);resetList();q('textarea').value='';search.value=''};
q('#bind').onclick=()=>{if(deleting)return;
 stop();settings(false);chosen=null;view('select');q('span').textContent='1/2 • Touche le champ de saisie de la commande AT.';
 window.addEventListener('click',capture,true);
};
q('#prefs').onclick=()=>settings(q('#options').hidden);
q('#fresh').onclick=()=>{onlyNew=!onlyNew;filter()};
q('#read').onclick=()=>{settings(false);read()};
panel.onkeydown=e=>{if(e.key==='Escape')q('#close').click()};
search.oninput=filter;
q('#paste').onclick=()=>{if(deleting)return;stop();resetList();show(q('textarea').value)};
// Manual CMGS test. No click on the router's button, no automatic submission.
function cmgsTarget(value){
 const match=value.trim().match(/^AT\+CMGS="(\+[1-9]\d{7,14}|0[67]\d{8})"$/i);
 return match?.[1]||'';
}
function hasPrompt(field,command){
 return [...document.querySelectorAll('textarea,pre,code,output,[readonly],td,div,span,p')].some(node=>{
  if(node===field||!node.offsetWidth||node.contains(host)||node.contains(field)||node.querySelector('div,pre,textarea,button,table'))return false;
  const text=(node.value||node.innerText||'').replace(/\r/g,'').trim();
  return text.startsWith(command)&&/^\s*>\s*$/.test(text.slice(command.length));
 });
}
let manualTest=null;
function hideTest(){
 manualTest=null;q('#trial').hidden=true;q('#open').hidden=false;
}
function watchTest(e){
 if(!e.isTrusted||busy||sending||deleting||jumping||!panel.hidden||!q('#hint').hidden||e.composedPath().includes(host))return;
 const button=e.target.closest(buttonSel);
 if(!button||!/^commande AT$|^AT Command$/i.test(label(button)))return;
 if(manualTest)hideTest();
 const fields=[...document.querySelectorAll(fieldSel)].filter(f=>valid(f,button)&&cmgsTarget(f.value));
 if(fields.length!==1)return;
 const field=fields[0],command=field.value.trim();
 if(hasPrompt(field,command))return;
 const test={command,button,until:Date.now()+45000};
 manualTest=test;
 async function waitForPrompt(){
  for(let i=0;i<80&&manualTest===test;i++){
   await sleep(200);
   if(manualTest!==test||!panel.hidden)return;
   if(hasPrompt(field,command)){
    q('#open').hidden=true;q('#trial').hidden=false;
    q('#prepare').hidden=false;
    q('#trialText').textContent='Invite reçue pour '+cmgsTarget(command)+'.';
    return;
   }
  }
  if(manualTest===test)hideTest();
 }
 waitForPrompt();
 setTimeout(()=>{if(manualTest===test)hideTest()},45000);
}
function prepareTest(e){
 const test=manualTest;
 if(!e.isTrusted||!test||!panel.hidden||document.hidden||Date.now()>test.until)return;
 const fields=[...document.querySelectorAll(fieldSel)].filter(f=>f.offsetWidth&&!f.disabled&&!f.readOnly&&f.value.trim()===test.command);
 if(fields.length!==1||!hasPrompt(fields[0],test.command)){
  q('#trialText').textContent='Invite ou champ modifié. Aucun texte préparé.';return;
 }
 const f=fields[0],payload='test'+String.fromCharCode(26);
 f.value=payload;f.dispatchEvent(new Event('input',{bubbles:true}));
 q('#prepare').hidden=true;
 q('#trialText').textContent=f.value===payload?'Texte prêt. Pour envoyer, touche une fois le bouton bleu Commande AT.':'Caractère final refusé. Ne valide pas.';
}
q('#prepare').onclick=prepareTest;
q('#dismissTest').onclick=hideTest;
window.addEventListener?.('click',watchTest,true);

resumeJump();

})();
```
