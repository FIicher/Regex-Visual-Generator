<DIV align="center">
  <img src="https://dihu.fr/appgithub/iconedihu/9.png" width="120" style="border-radius: 20px; margin-bottom: 15px;">
  <H3>🔍 Regex Visual Generator</H3>
  <h4>Générateur visuel de regex avec explications instantanées</h4>
</DIV>

<b>Utilité :</b><br>
<i>Les développeurs ont souvent besoin de créer des expressions régulières complexes pour capturer des emails, IP, dates, hashtags ou tout autre motif.  
Ce générateur permet de transformer des phrases en langage naturel en regex fonctionnelles, avec explications claires et détaillées, évitant les erreurs et accélérant le développement.</i><br><br>

<b>Fonctionnement :</b><br>
1- <i>Écrire ce que vous voulez capturer (ex : "je veux capturer un email")<br></i>
2- <i>Le générateur crée automatiquement la regex correspondante<br></i>
3- <i>Vous obtenez aussi une explication détaillée de chaque partie de la regex<br></i>
4- <i>Copiez facilement la regex ou l’explication grâce aux boutons<br></i>
5- <i>Tout fonctionne 100% localement dans votre navigateur ou via Node.js<br><br></i>

<b>Options avancées :</b><br>
- Capture multiple : vous pouvez demander de capturer plusieurs types en une seule fois (emails + IP + hashtags...)  
- Explications détaillées pour chaque motif  
- Regex prête à l'emploi pour validations, filtrages ou traitements automatisés  

<b>Technos utilisées :</b><br>
<i>- JavaScript + Node.js<br>
- HTML minimal (pour interface web)<br>
- TailwindCSS (CDN)<br>
- Clipboard.js (CDN)<br><br></i>
<BR>
<b>Installation via npm :</b><br>
<i>Pour l’installer localement :</i>

<pre><code>npm install regex-visual-generator
</code></pre>

<b>Usage Node.js :</b>

<pre><code>const { generateRegexExplanation } = require('regex-visual-generator');

// Exemple simple
const result = generateRegexExplanation("je veux capturer une IPv4");
console.log(result.regex);        // \b(?:\d{1,3}\.){3}\d{1,3}\b
console.log(result.explanation);  // Correspond à une adresse IPv4

// Exemple multiple
const multi = generateRegexExplanation("je veux capturer des emails et des hashtags");
console.log(multi.regex);         // Combine regex pour emails et hashtags
console.log(multi.explanation);   // Explications détaillées pour chaque motif
</code></pre>

<b>Tips :</b><br>
- Supporte emails, IPs, dates, heures, hashtags, mentions, URLs, fichiers et bien plus<br>
- Idéal pour tester ou générer rapidement vos regex dans vos projets<br>
- Fonctionne localement ou dans n’importe quel projet Node.js
---

<DIV align="center">
  
![BadgeCustom](https://img.shields.io/badge/Regex--Generator-OpenSource%20%E2%9C%85-blue?style=for-the-badge) <BR>
![BadgeFast](https://img.shields.io/badge/Instant-%F0%9F%94%82%20Fast%20&%20Safe-0B8FEA?style=for-the-badge)
<h5>Générez vos regex. Comprenez-les. Codez plus vite 🖥️</h5>
<br><br><br>| ENGLISH |
</DIV>

<DIV align="center">
  <h4>Visual Regex Generator with instant explanations</h4>
</DIV>

<b>Purpose:</b><br>
<i>Developers often need complex regex to capture emails, IPs, dates, hashtags, or other patterns.  
This visual generator turns natural language phrases into ready-to-use regex with clear explanations, avoiding errors and speeding up development.</i><br><br>

<b>How it works:</b><br>
1- <i>Type what you want to capture (ex: "I want to capture an email")<br></i>
2- <i>The generator produces the corresponding regex automatically<br></i>
3- <i>Receive detailed explanations for each part of the regex<br></i>
4- <i>Copy regex or explanation easily with the buttons<br></i>
5- <i>Works 100% locally in your browser or via Node.js<br><br></i>

<b>Advanced features:</b><br>
- Multiple capture: generate regex for several patterns at once (emails + IPs + hashtags...)  
- Full explanations for each regex component  
- Ready-to-use regex for validation, filtering, or automation  

<b>Technologies used:</b><br>
<i>- JavaScript + Node.js<br>
- Minimal HTML (for web interface)<br>
- TailwindCSS (CDN)<br>
- Clipboard.js (CDN)<br><br></i>
<BR>
<b>Installation via npm:</b><br>
<i>Install locally:</i>

<pre><code>npm install regex-visual-generator
</code></pre>

<b>Usage Node.js:</b>

<pre><code>const { generateRegexExplanation } = require('regex-visual-generator');

// Simple example
const result = generateRegexExplanation("I want to capture an IPv4");
console.log(result.regex);        // \b(?:\d{1,3}\.){3}\d{1,3}\b
console.log(result.explanation);  // Matches an IPv4 address

// Multiple capture
const multi = generateRegexExplanation("I want to capture emails and hashtags");
console.log(multi.regex);         // Combines regex for emails and hashtags
console.log(multi.explanation);   // Detailed explanations for each pattern
</code></pre>

<b>Tips:</b><br>
- Supports emails, IPs, dates, times, hashtags, mentions, URLs, files, and more<br>
- Perfect for testing or quickly generating regex in your projects<br>
- Works locally or in any Node.js project
---

<DIV align="center">
  
![BadgeCustom](https://img.shields.io/badge/Regex--Generator-OpenSource%20%E2%9C%85-blue?style=for-the-badge) <BR>
![BadgeFast](https://img.shields.io/badge/Instant-%F0%9F%94%82%20Fast%20&%20Safe-0B8FEA?style=for-the-badge)
<h5>Generate regex. Understand them. Code faster 🖥️</h5>
</DIV>

---


