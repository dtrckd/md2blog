---
marp: true
theme: default
paginate: true
lang: fr
title: "Pi 1.0 : Codemode & Pi Durable"
style: |
  section {
    background: #0f1117;
    color: #d8dee9;
    font-family: "Inter", "Helvetica Neue", sans-serif;
    font-size: 24px;
    padding: 46px 60px;
  }
  h1 { color: #88c0d0; font-size: 1.7em; margin-bottom: 0.3em; }
  h2 { color: #88c0d0; font-size: 1.3em; margin: 0 0 0.5em; }
  h3 { color: #ebcb8b; font-size: 0.9em; margin: 0.2em 0; }
  strong { color: #ebcb8b; }
  code { background: #1c2030; color: #a3be8c; border-radius: 4px; padding: 0 4px; }
  pre { background: #161a24; border: 1px solid #2b3245; border-radius: 8px; font-size: 0.66em; line-height: 1.35; }
  pre code { background: none; padding: 0; color: #d8dee9; }
  pre [class^=hljs-] { color: #d8dee9 !important; }
  pre .hljs-string { color: #a3be8c !important; }
  pre .hljs-comment { color: #6b7488 !important; }
  pre .hljs-keyword, pre .hljs-built_in { color: #b48ead !important; }
  pre .hljs-title, pre .hljs-attr, pre .hljs-property { color: #88c0d0 !important; }
  pre .hljs-number, pre .hljs-literal { color: #d08770 !important; }
  section::after { color: #4c566a; }
  section.lead { justify-content: center; }
  section.lead h1 { font-size: 2.4em; }
  .muted { color: #7b8496; font-size: 0.75em; }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: start; }
  /* diagram primitives */
  .d { display: flex; align-items: center; justify-content: center; gap: 10px; flex-wrap: wrap; margin: 10px 0; }
  .d.v { flex-direction: column; gap: 8px; }
  .d.l { justify-content: flex-start; }
  .n { background: #161a24; border: 1px solid #3b4252; border-radius: 8px; padding: 6px 14px; font-size: 0.72em; text-align: center; line-height: 1.3; }
  .n.b { border-color: #88c0d0; color: #88c0d0; }
  .n.y { border-color: #ebcb8b; color: #ebcb8b; }
  .n.g { border-color: #a3be8c; color: #a3be8c; }
  .n.p { border-color: #b48ead; color: #b48ead; }
  .n.r { border-color: #bf616a; color: #bf616a; }
  .n.o { border-color: #d08770; color: #d08770; }
  .n.dim { opacity: 0.45; text-decoration: line-through; }
  .n small { display: block; color: #7b8496; font-size: 0.85em; }
  .ar { color: #5e6779; font-size: 0.75em; }
  .d code { font-size: 0.7em; }
  .zone { border: 1px solid #2b3245; border-radius: 12px; padding: 10px 14px; background: #12151d; }
  .zone.dash { border-style: dashed; }
  .zt { font-size: 0.6em; color: #7b8496; text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 6px; }
  .cap { text-align: center; color: #7b8496; font-size: 0.68em; margin-top: 4px; }
  .lane { display: grid; grid-template-columns: 190px 1fr; align-items: center; gap: 12px; margin: 14px 0; }
  .lane > .zt { margin: 0; text-align: right; }
  .wall { width: 0; border-left: 3px dashed #bf616a; align-self: stretch; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Pi 1.0
## Codemode & Pi Durable

<div class="d l">
  <div class="n b">Codemode<small>l'agent orchestre le harness en code</small></div>
  <div class="n y">Pi Durable<small>agents long-running, crash-proof, multiplayer</small></div>
</div>

<p class="muted">Sources : lucumr.pocoo.org/2026/10/6/codemode · earendil.com/posts/pi-durable</p>

---

## Deux endroits où les choses s'exécutent

<div class="d" style="align-items:stretch; gap:22px">
  <div class="zone" style="flex:1">
    <div class="zt">Harness (Pi) · programme de confiance</div>
    <div class="d v">
      <div class="n b">LLM<small>décide quoi faire</small></div>
      <div class="ar">↓ tool calls</div>
      <div class="n p">montrer une image au LLM</div>
      <div class="n p">lancer un subagent</div>
      <div class="n p">appeler un autre modèle<small>image · classifier</small></div>
      <div class="n p">parler aux MCP servers</div>
    </div>
  </div>
  <div class="wall"></div>
  <div class="zone dash" style="flex:1">
    <div class="zt">Machine cible (execution env)</div>
    <div class="d v">
      <div class="n g">bash</div>
      <div class="n g">commandes · fichiers</div>
      <div class="n">laptop · VM distante · sandbox</div>
    </div>
  </div>
</div>

<p class="cap">À gauche : des capacités du harness, pas des programmes, bash ne peut pas les lancer.<br><b>bash</b> enchaîne des commandes à droite. Rien n'enchaîne celles de gauche : c'est le rôle de <b>Codemode</b>.</p>

---

## Codemode : un script au lieu de N tool calls

<div class="lane">
  <div class="zt">Tool calling classique</div>
  <div class="d l">
    <div class="n b">LLM</div><span class="ar">→</span><div class="n g">tool</div><span class="ar">→</span>
    <div class="n b">LLM</div><span class="ar">→</span><div class="n g">tool</div><span class="ar">→</span>
    <div class="n b">LLM</div><span class="ar">→</span><div class="n g">tool</div><span class="ar">→</span><div class="n b">LLM</div>
  </div>
</div>
<p class="cap" style="text-align:left; margin-left:202px">chaque résultat traverse le contexte, tronqué à 2000 lignes</p>

<div class="lane">
  <div class="zt">Codemode</div>
  <div class="d l">
    <div class="n b">LLM</div><span class="ar">→</span>
    <div class="zone">
      <div class="zt">script JS</div>
      <div class="d">
        <div class="d v"><div class="n g">tool</div><div class="n g">tool</div><div class="n g">tool</div></div>
        <span class="ar">→</span><div class="n">filter · sort · loop</div>
      </div>
    </div>
    <span class="ar">→</span><div class="n y">résultat compact</div><span class="ar">→</span><div class="n b">LLM</div>
  </div>
</div>
<p class="cap" style="text-align:left; margin-left:202px">1 aller-retour · parallélisme <code>Promise.all</code> · sorties structurées complètes</p>

<p class="muted">Nom inventé par Cloudflare.</p>

---

## Le sandbox Codemode

<div class="d" style="align-items:stretch; gap:26px">
  <div class="zone" style="flex:1.1">
    <div class="zt">Harness</div>
    <div class="zone dash">
      <div class="zt">QuickJS dans WASM</div>
      <div class="d">
        <div class="n dim">réseau</div><div class="n dim">file system</div><div class="n dim">timers</div><div class="n">RAM limitée</div>
      </div>
      <p class="cap">seul effet possible : appeler des tools</p>
    </div>
  </div>
  <div class="d v" style="flex:1; align-items:stretch">
    <div class="d l"><span class="ar">→</span><code>tools.*</code><span class="ar">→</span><div class="n g">bash · read · MCP</div></div>
    <div class="d l"><span class="ar">→</span><code>models.*</code><span class="ar">→</span><div class="n p">image · classifier</div></div>
    <div class="d l"><span class="ar">→</span><code>store()</code><span class="ar">→</span><div class="n y">transcript (état réutilisable)</div></div>
    <div class="d l"><span class="ar">→</span><code>image()</code><span class="ar">→</span><div class="n b">LLM + fichier temporaire</div></div>
  </div>
</div>

<p class="cap">Activer : <code>"defaultTools": ["+codemode"]</code> (actif par défaut avec MCP)</p>

---

## Exemple : sentiment des issues GitHub

<div class="d">
  <div class="n g">bash<small>gh issue list</small></div><span class="ar">→</span>
  <div class="n">100 issues</div><span class="ar">→</span>
  <div class="n p">models.classify ×100<small>parallèle, max 4</small></div><span class="ar">→</span>
  <div class="n y">store()</div><span class="ar">→</span>
  <div class="n b">top 12 → LLM</div>
</div>

```js
const jev = await models.getModelOfType("classifier", "typesafe", "jev-latest");
const issues = JSON.parse((await tools.bash({ command: "gh issue list --json ..." })).output);
const results = await Promise.all(issues.map(async (i) => ({
  n: i.number,
  ...(await models.classify(jev, { state: { title: i.title }, questions })).answers,
})));
store("sentiment_results", results);
return results.sort((a, b) => b.frustration.score - a.frustration.score).slice(0, 12);
```

<p class="cap">Autres cas réels : génération d'images, game loop de 30 steps pilotée par un classifier</p>

---

## Codemode × MCP

<div class="lane">
  <div class="zt">Dans Pi</div>
  <div class="d l">
    <div class="n b">LLM</div><span class="ar">→</span><div class="n">Codemode</div><span class="ar">→</span>
    <div class="n y">tool search</div><span class="ar">→</span><div class="n g">mcp__sentry__*</div><span class="ar">→</span><div class="n">JSON</div>
  </div>
</div>
<p class="cap" style="text-align:left; margin-left:202px">tools MCP jamais exposés au LLM : progressive discovery</p>

<div class="lane">
  <div class="zt" style="color:#bf616a">Anti-pattern</div>
  <div class="d l">
    <div class="n b">LLM</div><span class="ar">→</span>
    <div class="zone"><div class="zt">JS (Pi)</div>
      <div class="zone dash"><div class="zt">mcp execute → JS (Cloudflare)</div><div class="n r">API</div></div>
    </div>
    <div class="n r">double escaping<small>le JS interne n'atteint pas les tools externes</small></div>
  </div>
</div>

<div class="d">
  <span class="muted">Ce que les MCP servers devraient fournir :</span>
  <div class="n g">outputSchema</div><div class="n g">résultats cohérents</div><div class="n g">gros binaires</div><div class="n g">tool search composable</div>
</div>

---

## Pi Durable : pourquoi ?

<div class="d" style="align-items:stretch; gap:22px">
  <div class="zone" style="flex:1">
    <div class="zt">Pi (coding agent)</div>
    <div class="d v">
      <div class="n">1 personne · 1 terminal</div>
      <div class="n">1 conversation à la fois</div>
      <div class="n r">crash : on relance à la main</div>
    </div>
  </div>
  <div class="ar" style="align-self:center; font-size:1.4em">→</div>
  <div class="zone" style="flex:1; border-color:#ebcb8b">
    <div class="zt">Pi Durable (framework)</div>
    <div class="d v">
      <div class="n y">tourne partout<small>laptop · serveur · Cloudflare</small></div>
      <div class="n y">plusieurs conversations en parallèle</div>
      <div class="n g">crash : reprend tout seul</div>
    </div>
  </div>
</div>

<p class="cap">Une base pour construire n'importe quel agent : coding agent, bot Slack, bot GitHub...</p>

---

## Survivre aux crashes

<div class="d">
  <div class="n g">étape 1<small>sauvegardée ✓</small></div><span class="ar">→</span>
  <div class="n g">étape 2<small>sauvegardée ✓</small></div><span class="ar">→</span>
  <div class="n r">étape 3<small>crash ✗</small></div><span class="ar">⇢ redémarrage ⇢</span>
  <div class="n y">reprend à l'étape 3</div>
</div>

<p class="cap">Chaque étape (appel au modèle, tool call) est enregistrée dans le storage avant de passer à la suivante.</p>

<div class="d v" style="margin-top:22px">
  <div class="d"><div class="n">réponse du modèle coupée</div><span class="ar">→</span><div class="n g">redemandée</div></div>
  <div class="d"><div class="n">tool sans risque<small>ex : recherche</small></div><span class="ar">→</span><div class="n g">relancé</div></div>
  <div class="d"><div class="n">tool risqué<small>ex : deploy</small></div><span class="ar">→</span><div class="n r">pas relancé, le modèle est prévenu</div></div>
</div>

---

## Plusieurs conversations, plusieurs humains

<div class="d" style="align-items:center; gap:18px">
  <div class="d v"><div class="n">TUI</div><div class="n">Slack</div><div class="n">Web</div></div>
  <span class="ar">⇄<br>suivre<br>et piloter</span>
  <div class="zone" style="flex:1">
    <div class="zt">Harness</div>
    <div class="d v" style="align-items:flex-start">
      <div class="d l"><div class="n b">#channel</div><span class="ar">→ fork →</span><div class="n b">thread<small>voit l'historique, tourne en parallèle</small></div></div>
      <div class="d l"><div class="n b">conversation</div><span class="ar">→ tool call →</span><div class="n p">subagent<small>= une conversation de plus</small></div></div>
    </div>
  </div>
  <span class="ar">⇅</span>
  <div class="n g">Storage<small>SQLite · JSONL · ...</small></div>
</div>

<p class="cap">Tout est sauvegardé : un client peut arriver en retard, se reconnecter, ou réorienter l'agent pendant qu'il travaille.</p>

---

## À retenir

<div class="cols">
<div class="zone">
  <div class="zt">Codemode</div>
  <div class="d v" style="align-items:stretch">
    <div class="n b">Codemode pilote le cerveau, bash pilote les mains</div>
    <div class="n b">moins d'allers-retours, moins de contexte</div>
    <div class="n b">MCP utilisable via progressive discovery</div>
  </div>
</div>
<div class="zone">
  <div class="zt">Pi Durable</div>
  <div class="d v" style="align-items:stretch">
    <div class="n y">chaque étape est sauvegardée</div>
    <div class="n y">reprend tout seul après un crash</div>
    <div class="n y">plusieurs conversations, plusieurs humains</div>
  </div>
</div>
</div>

<div class="d">
  <span class="muted">Questions ouvertes :</span>
  <div class="n r">Codemode durable ?<small>snapshots · Starlark</small></div><div class="n r">données binaires</div><div class="n r">petits modèles</div>
</div>

<p class="cap"><code>npm install @earendil-works/pi-durable @earendil-works/pi-ai @earendil-works/chord</code></p>
