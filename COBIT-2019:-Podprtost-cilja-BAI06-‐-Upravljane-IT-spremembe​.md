# COBIT 2019: Podprtost cilja BAI06 - Upravljane IT spremembe​

## 1. Podprtost praks cilja BAI06 v GitHub

### Legenda stopnje podprtosti
- 🟩 **Popolnoma podprto** – GitHub funkcionalnost neposredno pokriva prakso  
- 🟨 **Delno podprto** – GitHub omogoča del prakse, ostalo zahteva dodatne procese ali orodja  
- 🟥 **Nepodprto** – GitHub ne pokriva prakse  

### Pregled praks BAI06 in podprtost v GitHub

| COBIT praksa | Opis prakse | Podprtost | Razlaga |
|--------------|-------------|-----------|---------|
| **BAI06.01 – Ocenjevanje, prioritizacija in odobritev sprememb** | Formalni postopek za sprejemanje sprememb | 🟨 Delno | Issues + Projects omogočajo beleženje in prioritizacijo, odobritve pa je treba definirati procesno (npr. kdo odobri merge). |
| **BAI06.02 – Upravljanje sprememb** | Sledenje, dokumentiranje in nadzor sprememb | 🟩 Popolnoma | Pull Requesti, commit zgodovina, branch politika, review proces. |
| **BAI06.03 – Sledenje spremembam** | Zagotavljanje sledljivosti od zahteve do implementacije | 🟩 Popolnoma | Issues ↔ Commits ↔ Pull Requests ↔ Projects. |
| **BAI06.04 – Zapiranje in dokumentiranje sprememb** | Dokumentiranje rezultatov in zaključevanje sprememb | 🟩 Popolnoma | Zapiranje Issue, povezani PR, avtomatski logi, Release Notes. |
| **BAI06.05 – Upravljanje nujnih sprememb** | Hitri postopki za urgentne spremembe | 🟨 Delno | GitHub omogoča hotfix branche, hitre PR-je, vendar proces odobritve ni avtomatiziran. |
| **BAI06.06 – Spremljanje in poročanje o spremembah** | KPI-ji, statistike, nadzor nad spremembami | 🟨 Delno | GitHub Insights, PR statistike, Activity grafi; napredni KPI-ji zahtevajo dodatna orodja (npr. Jira, Azure DevOps). |

## 2. Katere metrike BAI06 GitHub podpira samodejno

COBIT 2019 za BAI06 predlaga več metrik, GitHub pa nekatere od njih podpira **avtomatsko**, brez dodatnih integracij.

### Samodejno podprte metrike

| COBIT metrika | Podprto | Kako GitHub zagotavlja metriko |
|---------------|---------|--------------------------------|
| **Število sprememb v določenem obdobju** | 🟩 Da | GitHub Insights → Code Frequency, PR count, commit count |
| **Čas obravnave spremembe (lead time)** | 🟩 Da | PR timeline, commit-to-merge čas |
| **Število zavrnjenih sprememb** | 🟨 Delno | PR closed without merge (ni formalno označeno kot “rejected”) |
| **Število neuspešnih sprememb** | 🟨 Delno | CI/CD statusi (failed checks), vendar ne meri poslovnega neuspeha |
| **Število urgentnih sprememb** | 🟥 Ne | Ni avtomatske klasifikacije urgentnosti |
| **Delež sprememb, ki povzročijo incidente** | 🟥 Ne | GitHub ne meri incidentov (zahteva ITSM orodje) |
| **Skladnost s postopki sprememb** | 🟨 Delno | Branch protection rules, required reviews, required checks |
