# Tabsift

*[English](README.md) · Svenska*

Flikhantering för Edge/Chrome som gör fyra saker: en fuzzy **flikpalett**, en
**dubblettstädning** med förhandsvisning och ångra, **förslag på inaktiva flikar**
att stänga, och **semantisk gruppering** där regler går först och AI bara får det
reglerna missar.

Byggd för att gå att granska: **inget byggsteg, inga beroenden**. Koden som körs
är koden som ligger här.

---

## Adressfältet

Skriv **`t`** följt av mellanslag eller Tab i adressfältet, sedan din sökning:

```
t oauth        → Byt till fliken "OAuth redirect_uri mismatch"
t github       → matchar även på domän
t              → senast använda flikarna
```

Enter byter flik, oavsett vilket fönster den ligger i. Nyckelordet ändras i
`manifest.json` under `"omnibox"` — det går inte att ändra i körtid.

**Det som fortfarande inte går:** att påverka webbläsarens *egna* förslag när du
skriver utan nyckelord. `chrome.omnibox` ger tillägget tangenttryck först efter
nyckelordet, och den inbyggda "Byt till den här fliken"-rankningen har inget API.
Ett tillägg som påstår annat gör det via en overlay, inte via adressfältet.

`Ctrl+Shift+K` öppnar samma sökning som en palett med förhandsvisning, om du
hellre vill se hela listan.

**Stäng det en sökning hittar.** När en sökning i paletten har träffar visas en
knapp **Stäng N träffar** (eller `Ctrl+E`) som förhandsvisar att stänga alla:
varje träff är förbockad, bocka ur det du vill behålla och bekräfta. Bara flikar
som innehåller det du skrivit ordagrant tas med — den luddiga sökningen listar
också vagare träffar, och de utelämnas och räknas, precis som fästa flikar.
Stängningen går att ångra i tio minuter.

---

## Installera

1. Öppna `edge://extensions` (eller `chrome://extensions`).
2. Slå på **Utvecklarläge**.
3. **Läs in uppackat** → välj den här mappen, den som har `manifest.json` direkt i sig (inte `src`).
4. Inställningssidan öppnas automatiskt vid första installationen.

Ändra kortkommandon på `edge://extensions/shortcuts`.

---

## Behörigheter

```json
"permissions": ["tabs", "tabGroups", "storage", "alarms"],
"optional_host_permissions": [
  "http://localhost/*", "http://127.0.0.1/*",
  "https://api.anthropic.com/*", "https://api.openai.com/*"
]
```

| Behörighet | Varför |
|---|---|
| `tabs` | Läsa flikars titel och URL. Utan den är allt annat meningslöst. |
| `tabGroups` | Skapa, namnge och färgsätta grupper. |
| `storage` | Inställningar, ångra-listan och loggen över automatisk rensning, i `chrome.storage.local`. |
| `alarms` | Väcker bakgrundsprocessen var femte minut för automatisk rensning. Ingen installationsvarning. |
| `commands` | Kortkommandon. Implicit via `manifest.json`. |

Det finns **inga** content scripts, ingen `<all_urls>`, ingen `webRequest`, ingen
historik, inga bokmärken och ingen telemetri. Host-behörigheterna är *optional* —
de frågas först när du väljer en AI-backend, och bara för den endpoint du valt.

Sidinnehåll läses aldrig. Tillägget ser flikars titel och URL, inget mer.
Hela redogörelsen för vad som läses, sparas och skickas står i [PRIVACY.sv.md](PRIVACY.sv.md).

---

## AI-backends

Alla fyra implementerar samma gränssnitt i `src/lib/ai/`. Ingen är påslagen som
standard — regelmotorn räcker långt.

| Backend | Data lämnar maskinen | Kräver |
|---|---|---|
| **Ollama** | Nej | Lokal Ollama-server |
| **Edge inbyggd AI** | Nej | Edge Canary/Dev + flagga + ~5,5 GB VRAM |
| **OpenAI-kompatibel** | Ja (till din endpoint) | Bas-URL + ev. nyckel |
| **Anthropic** | Ja | API-nyckel |

Bara flikarnas **titel och domän** skickas — aldrig hela URL:er, aldrig
sidinnehåll — och bara för de flikar ingen regel kände igen.

### Ollama-fällan

Ollama blockerar `chrome-extension://`-origin via CORS. Starta servern så här
(tilläggets ID står på inställningssidan):

```sh
OLLAMA_ORIGINS='chrome-extension://<ditt-extension-id>' ollama serve
```

### Edge Prompt API

`LanguageModel` är developer preview i augusti 2026: bara Canary/Dev, bakom
flaggan *Prompt API for on-device language model* i `edge://flags`. Phi-4-mini
kräver 5,5 GB VRAM och 20 GB disk; den mindre Aion-1.0-Instruct går på CPU bakom
en egen flagga. Inställningssidan visar vilket läge din maskin är i.

### Anthropic från webbläsaren

Anropet skickar `anthropic-dangerous-direct-browser-access: true` — utan den
headern blockerar CORS förfrågan. Nyckeln ligger i tilläggets lokala lagring, inte
på en server: **använd en separat, återkallningsbar nyckel.**

---

## Så fungerar grupperingen

```
alla flikar
  ├── fästa/tomma       → hoppas över (fästa flikar kan inte ligga i grupper)
  ├── redan grupperade  → grupperas om också (kan lämnas i fred i inställningarna)
  ├── domänregel träff  → grupp direkt, gratis och deterministiskt
  └── resten            → AI, max 80 flikar per anrop
```

Under Inställningar → Gruppering kan du lägga in egna instruktioner till AI:n,
till exempel vilka grupper som ska finnas eller vad som ska hållas isär. De
läggs till i den inbyggda prompten och påverkar bara de flikar som reglerna
inte tog hand om.

Grupper med färre än tre flikar kastas — små grupper är brus, och deras flikar
lämnas ogrupperade (gränsen är en inställning). Group gör om alla grupper: redan grupperade flikar placeras på nytt, och en
flik som inte hamnar i någon grupp lämnar sin gamla. Flikar som hamnar i en
redan befintlig grupp räknas ihop med dess medlemmar. Reglerna bor i
`src/lib/rules.js` och är en vanlig array; lägg till dina egna domäner där.
Gruppnamnen kommer från språkkatalogen och följer webbläsarens språk. Byter du
språk får grupperna nya namn: en grupp som skapats på svenska ("Kod")
återanvänds inte av engelsk gruppering ("Code"), utan en ny grupp hamnar bredvid.

## Så fungerar dubblettstädningen

Två flikar är dubbletter om deras *normaliserade* URL är identisk: `www.` bort,
`http`/`https` likställda, spårningsparametrar (`utm_*`, `fbclid`, `gclid`, …)
borttagna, query sorterad, `#fragment` och avslutande snedstreck ignorerade. Spårningsparametrar,
`#fragment` och avslutande snedstreck har var sin inställning, resten är alltid på.

För webbplatser där du aldrig vill ha mer än en flik (till exempel `facebook.com`)
listar du dem under Inställningar → Dubbletter → En flik per webbplats. Alla
adresser på en sådan webbplats räknas som samma sida, så bara en flik behålls.
Mönstren fungerar som i automatisk rensning (`*` är jokertecken, underdomäner ingår).

Vilken flik som behålls avgörs i tur och ordning av: fäst → aktiv → spelar ljud →
redan grupperad → senast använd. **Fästa flikar stängs aldrig.** Senaste
städningen sparas och kan ångras från paletten i tio minuter.

---

## Så fungerar inaktiva flikar

Varje flik har en tidsstämpel (`tab.lastAccessed`) för när den senast var aktiv
i sitt fönster. Den finns från Chrome/Edge 121, därav `minimum_chrome_version`.
`Ctrl+I` i paletten listar flikar som inte varit aktiva på fler dagar än gränsen
(7 som standard, ändras i inställningarna), äldst först. Bocka ur det du vill
behålla och verkställ. Stängningen kan ångras från paletten i tio minuter, på
samma sätt som en dubblettstädning.

Fästa, aktiva och ljudspelande flikar föreslås aldrig, och flikar i en grupp
bara om du slagit på det. En flik utan tidsstämpel föreslås inte heller. Det
finns inget kortkommando som stänger direkt, utan förhandsvisning.

**Ej verifierat:** om tidsstämpeln överlever en omstart med återställda flikar.
Gör den inte det ser alla flikar nyöppnade ut efter omstart, och då föreslås
färre flikar än väntat. Det blir aldrig fler.

## Så fungerar automatisk rensning

Av som standard. I inställningarna slår du på den och lägger till regler: en
domän eller ett mönster och ett antal timmar, till exempel `github.com` och 24.
Var femte minut, medan webbläsaren är öppen, stängs flikar som matchar en regel
och inte varit aktiva så länge (samma `lastAccessed` som ovan).

- `github.com` matchar den värden och dess underdomäner. `github.com/pulls`
  matchar bara sökvägar som börjar med `/pulls`. `*` är jokertecken:
  `*.atlassian.net`.
- Matchar flera regler avgör den mest specifika (längsta) mönstret.
- Fästa, aktiva och ljudspelande flikar stängs aldrig. Flikar i en grupp lämnas
  ifred om du inte bockar i *Stäng även flikar som ligger i en grupp*. Flikar
  utan tidsstämpel, och allt som inte är en http(s)-sida, rörs aldrig.
- Varje automatiskt stängd flik hamnar i en lista i inställningarna (de senaste
  100: titel, adress, när) med en **Öppna igen**-knapp. Tio minuters ångra i
  paletten gäller bara städningar du startat själv.
- Första svepet körs fem minuter efter att webbläsaren startat, så att
  återställda flikar hinner sätta sig. Inget körs medan webbläsaren är stängd.

## Språk

Tillägget följer webbläsarens språk: svenska om Edge/Chrome körs på svenska,
annars engelska. Texterna ligger i `_locales/<språk>/messages.json`. Ett nytt
språk är en ny katalog med samma nycklar; testerna kontrollerar att alla
kataloger har samma nycklar och att varje nyckel koden använder finns.

## Filkarta

```
manifest.json
_locales/
  en/messages.json       engelska (standard)
  sv/messages.json       svenska
src/
  background.js          service worker — kortkommandon, larm för automatisk rensning
  lib/
    settings.js          storage.local, defaults
    urlkey.js            URL-normalisering för dubbletter
    fuzzy.js             delsekvensmatchning för paletten
    rules.js             domän → kategori
    tabs.js              query, dedupe-plan, inaktiva flikar, gruppapplicering, ångra
    autoclose.js         mönster, vad som är förfallet, stängning + logg
    grouping.js          regler först, sen AI
    omnibox.js           adressfältssökning bakom nyckelordet `t`
    i18n.js              uppslag i _locales, `kod` och [[tangent]] i texter
    ai/
      index.js           gränssnitt, prompt, JSON-schema
      ollama.js  openai.js  anthropic.js  edge.js
  palette/               popup: sök, förhandsvisa, verkställ
  options/               inställningar
icons/                   ikoner för verktygsfältet och manifestet (scripts/make-icons.py)
scripts/
  pack.py                zippen till butikerna
  make-icons.py          ritar icons/ och bilderna i store/
  screenshots/           butiksbilder från den riktiga paletten med påhittade flikar
store/                   butiksikon, Edge-logga, skärmbilder
docs/store-listing.md    butikstexter och formulärsvar (på engelska)
test/logic.test.mjs      test för URL-normalisering, regler, fuzzy, dedupe, inaktiva, automatisk rensning, omnibox, språk
```

Testerna körs utan beroenden och utan webbläsare:

```sh
node test/logic.test.mjs
```

De verifierar bland annat att fästa flikar aldrig hamnar i stängningslistan och
att `github.com.evil.se` inte matchar `github.com`-regeln.

Rubriker från webbsidor är opålitlig indata och sätts alltid som textnoder,
aldrig via `innerHTML`.

---

## Publicera

`python3 scripts/pack.py` bygger `dist/tabsift-<version>.zip` till Chrome Web
Store och Edge Add-ons. Texter, bilder och alla formulärsvar står i
[docs/store-listing.md](docs/store-listing.md).

## Licens

[MIT](LICENSE).

---

## Kortkommandon

| Tangent | Gör |
|---|---|
| `t` + mellanslag i adressfältet | Sök bland öppna flikar |
| `Ctrl+Shift+K` | Öppna paletten |
| `Ctrl+Shift+U` | Städa dubbletter direkt (utan förhandsvisning) |
| — | Gruppera direkt (ingen standardtangent) |
| `Ctrl+D` / `Ctrl+G` / `Ctrl+I` | I paletten: förhandsvisa dubbletter / gruppering / inaktiva flikar |
| `Ctrl+E` | I paletten, när en sökning har träffar: förhandsvisa att stänga alla |
| `Mellanslag` | I listan med inaktiva flikar: behåll eller stäng fliken |
| `↑` `↓` `Enter` | Navigera och hoppa till flik |
| `Esc` | Tillbaka, sen stäng |
