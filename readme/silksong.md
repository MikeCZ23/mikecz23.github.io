---
title: Hollow Knight Silksong – Čeština
sidebar: false
author: MikeCZ
publish: false
editLink: false
lastUpdated: false
tags:
  - Silksong
  - Čeština
category: Češtiny
outline: [2, 4]
---
<script setup lang="ts">
//import { onMounted, onUnmounted } from 'vue';

//onMounted(() => {
// document.body.classList.add('special-page');
//});

//onUnmounted(() => {
// document.body.classList.remove('special-page');
//});
  
import { ref, onMounted } from 'vue';

// Zadej sem svůj unikátní identifikátor (např. "projekt1")
const fileId = 'silk';

// Sestav URL s parametrem file podle ID
const apiUrl = `https://mikeproject.4fan.cz/update.php?file=${fileId}`;

// Reaktivní proměnná pro počet stažení
const downloadCount = ref('Načítám počet stažení...');

async function loadCounter() {
  try {
    const response = await fetch(apiUrl);
    const data = await response.json();
    downloadCount.value = data.count;
  } catch {
    downloadCount.value = 'Nepodařilo se načíst počet stažení.';
  }
}

async function incrementCounter() {
  try {
    await fetch(apiUrl, { method: 'POST' });
    await loadCounter();
  } catch {
    console.error('Chyba při zvyšování počítadla');
  }
}

onMounted(() => {
  loadCounter();
  const downloadLink = document.getElementById('download-link');
  if (downloadLink) {
    downloadLink.addEventListener('click', incrementCounter);
  }
});

  
  const people = {
  lead: [
    { name: "MikeCZ", role: "Vedení projektu"}
  ],
  l10n: [
    { name: "deer_god_K", role: "Překlad"},
    { name: "desoloSVK", role: "Překlad"},
    { name: "JLai", role: "Překlad"},
    { name: "JoshTheSnom", role: "Překlad"},
    { name: "lexie", role: "Překlad, Korektura"},
    { name: "majernikmatus464", role: "Překlad"},
    { name: "Manz_z", role: "Překlad, Korektura"},
    { name: "martin.kostka", role: "Překlad"},
    { name: "Uzer", role: "Překlad, Korektura"},
    { name: "zemenantonin", role: "Překlad"},
    { name: "WhoIsLag", role: "Překlad"},
  ],
  support: [
    { name: "Zhilian", role: "Fonty" },
  ],
  partners: [
    { name: "", role: "", url: ""},
  ]
};
</script>


<div style="border-radius: 16px; overflow: hidden; margin-bottom: 16px;">
  <img src="https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1030300/70d7e70ae2fd0f8a46661d4a425cd84479dc7a61/library_hero_2x.jpg?t=1756279645">
</div> 

# Hollow Knight: Silksong – Čeština
<div class="page-tag-info" aria-label="Tag🏷" data-balloon-pos="up">
<svg xmlns="http://www.w3.org/2000/svg" class="icon tag-icon" viewBox="0 0 1024 1024" fill="currentColor" aria-label="tag icon" name="tag"><path d="M939.902 458.563L910.17 144.567c-1.507-16.272-14.465-29.13-30.737-30.737L565.438 84.098h-.402c-3.215 0-5.726 1.005-7.634 2.913l-470.39 470.39a10.004 10.004 0 000 14.164l365.423 365.424c1.909 1.908 4.42 2.913 7.132 2.913s5.223-1.005 7.132-2.913l470.39-470.39c2.01-2.11 3.014-5.023 2.813-8.036zm-240.067-72.121c-35.458 0-64.286-28.828-64.286-64.286s28.828-64.285 64.286-64.285 64.286 28.828 64.286 64.285-28.829 64.286-64.286 64.286z"></path></svg>
<div style="max-width: 600px" class="tag-custom page-tag-item">
<a href="" class="red">
<el-tag type="warning" effect="light">Metrodvanie</el-tag>
</a></div></div> 

<progressdlc />

<!-- <div class="stavpr prog-custom" style="display: flex; align-items: center; column-gap: 12px">
  <div class="infopr">Překlad:</div>
  <div class="progpr" style="flex: 1"><el-progress :percentage="100" :stroke-width="18" :text-inside="true" status="success" striped /></div>
</div>
<div class="stavpr prog-custom" style="display: flex; align-items: center; column-gap: 12px">
  <div class="infopr">Korektura:</div>
  <div class="progpr" style="flex: 1"><el-progress :percentage="50" :stroke-width="18" :text-inside="true" status="warning" striped /></div>
</div>
<div class="stavpr prog-custom" style="display: flex; align-items: center; column-gap: 12px">
  <div class="infopr">Testovani:</div>
  <div class="progpr" style="flex: 1"><el-progress :percentage="50" :stroke-width="18" :text-inside="true" status="primary" striped /></div>
</div> -->
    
<div class="version-box">
  <div class="version-item">
    <span class="label">Verze překladu</span>
    <strong>0.2</strong>
  </div>

  <div class="version-item">
    <span class="label">Verze hry</span>
    <strong>1.0.30000</strong>
  </div>

  <div class="version-item">
    <span class="label">Herní klient</span>
    <strong>Steam</strong>
  </div>
</div>

------------
Vydej se na smrtící pouť skrz strašidelný svět plný krásy, tajemství a nebezpečí. V roli Hornet, princezny a ochránkyně Hallownestu, se ocitáš v neznámé zemi, kde tě čeká boj o přežití, hledání spojenců a odhalování dávných záhad. Ovládni nové akrobatické pohyby a schopnosti. Vyráběj smrtící nástroje, abys překonala více než 150 zcela nových nepřátel – od králů po monstra. Prozkoumej ručně kreslený 2D svět plný zlatých měst, ohnivých jezer a mlhavých močálů, doprovázený emotivním orchestrálním soundtrackem od oceněného skladatele Christophera Larkina. Hollow Knight: Silksong je epické dobrodružství, které tě zavede až na vrchol tajemného království.

## Známé chyby
- ❗Na Xbox GamePassu nejede❗
- Skloňování může být trochu nesmyslné <br />

## Členové týmu

Na překladu se podílejí následující lidé:

<PTeamMembers :members="people.lead" />

<PTeamMembers :members="people.l10n" />

<PTeamMembers :members="people.support" />

<PTeamMembers :members="people.partners" />

## Galerie

<Gallery 
  :images="['https://raw.githubusercontent.com/MikeCZ23/mikecz23.github.io/refs/heads/main/public/01.png', 'https://raw.githubusercontent.com/MikeCZ23/mikecz23.github.io/refs/heads/main/public/02.png', 'https://raw.githubusercontent.com/MikeCZ23/mikecz23.github.io/refs/heads/main/public/03.png']"
  :captions="['Main Menu', 'Map', 'Pavo']" 
/>

## Instalace
Nahrazuje Angličtinou <br>
Spusť instalator a on udělá vše za tebe

## Ke stažení
<div class="download-block">
   <a href="#" target="_self" download id="download-link" class="download-button disabled">Stáhnout</a>
   <div class="download-divider"></div>
<!--   <div class="download-count" v-text="downloadCount"></div> -->
</div>
<!--https://www.dropbox.com/scl/fi/vpujjnn1jw623gyiiiuy2/silksong-e-tina.zip?rlkey=l74gdlslkmcqg1pomwybmywnl&st=itlt25ap&dl=1"-->
<el-divider />

<style>
.disabled{
  cursor: not-allowed;
  opacity: 0.5;
}
.download-block {
  height: 45px;
  display: inline-flex; /* Flexbox pro zarovnání vedle sebe */
  align-items: center; /* Vertikální zarovnání */
  border: 2px solid #000; /* Černý rámeček kolem bloku */
  border-radius: 8px; /* Zaoblené rohy */
  overflow: hidden; /* Skrýt přesahující obsah */
}

.download-button {
  background-color: rgb(202, 73, 73); /* Světle červené pozadí tlačítka */
  color: white; /* Bílý text */
  border: none; /* Bez rámečku */
  padding: 10px 20px; /* Vnitřní odsazení */
  font-size: 1rem; /* Velikost textu */
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s ease; /* Přechod barvy */
  text-shadow: 1px 1px 5px #111, 1px 1px 1px #111;
}

.download-button:hover {
  background-color: rgb(158 50 50); /* Tmavší červená při hoveru */
}

.download-divider {
  width: 1px; /* Tloušťka čáry */
  height: 45px; /* Pevná výška */
  background-color: #666; /* Jasně zelená barva */
  border: none; /* Žádný rámeček */
  display: inline-block; /* Ujistí viditelnost */
}

.download-count {
  background-color: #333; /* Tmavě šedé pozadí */
  color: #ccc; /* Bílý text */
  padding: 10px 10px; /* Vnitřní odsazení */
  text-align: center; /* Zarovnání na střed */
  font-size: 0.8rem; /* Velikost textu */
  font-weight: bold;
  pointer-events: none; /* Zákaz klikání */
  user-select: none; /* Zákaz označení textu */
}

#download-link {
  color: rgba(255, 255, 245, 0.86);
  text-decoration: none;
}

svg.svgicons {
    display: inline;
    position: relative;
    bottom: 5px;
}
</style>
