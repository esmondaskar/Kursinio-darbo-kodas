# Phishing URL aptikimas: eksperimentinė kursinio darbo dalis

Šiame archyve yra kursinio darbo praktinės dalies eksperimentas: 12 klasifikavimo modelių (3 algoritmai × 2 požymių rinkiniai × 2 klasių balansavimo strategijos), apmokytų aptikti phishing URL tik pagal pačią URL eilutę, be turinio ar išorinių užklausų. Modeliai mokomi ir vidiniu būdu testuojami su **PhreshPhish**, o atsparumas duomenų šaltinio pasikeitimui tikrinamas su visiškai nepriklausomu **Kaggle 706K** rinkiniu.

Visas eksperimentas yra viename Google Colab notebook'e: `KursinioEksperimentas.ipynb`.

## Turinys

```
.
├── KursinioEksperimentas.ipynb          # visas eksperimentas (skyriai 1–11)
├── README.md
├── requirements.txt
│
│
├── fr3\\\_split\\\_summary.csv                # aibių dydžiai ir klasių proporcijos
├── fr7\\\_model\\\_results.csv                # 12 modelių: CV, vidinis ir išorinis testas, mokymo trukmė
├── fr7\\\_external\\\_clean\\\_results.csv       # 12 modelių: išorinio rinkinio švari dalis (0–240 000) ir slenksčio analizė
├── fr8\\\_latency\\\_results.csv              # vieno URL apdorojimo trukmė (ms)
├── nfr2\\\_kaggle\\\_block\\\_audit.csv          # Kaggle etikečių nuoseklumo auditas 40 000 eilučių blokais
├── nfr2\\\_feature\\\_shift\\\_analysis.csv      # požymių pasiskirstymo poslinkis tarp rinkinių
├── nfr2\\\_threshold\\\_sensitivity.csv       # slenksčio jautrumas pilname išoriniame rinkinyje (geriausias modelis)
├── final\\\_master\\\_results\\\_table.csv       # visų rezultatų suvestinė
├── env\\\_info.json                        # aplinka, kurioje paruošti duomenys
├── nfr4\\\_reproducibility\\\_env.json        # aplinka, kurioje atlikti vertinimai ir spartos testas
│
└── figures/
    ├── fig1\\\_f1\\\_internal\\\_vs\\\_external.png
    ├── fig2\\\_fpr\\\_comparison.png
    ├── fig3\\\_confusion\\\_matrices\\\_best.png
    ├── fig4\\\_latency\\\_benchmark.png
    └── fig5\\\_kaggle\\\_label\\\_corruption\\\_audit.png
```

Paveikslų numeriai kursinio darbo tekste yra +1, nes 1 paveikslas ten yra sistemos architektūros schema: `fig1` = 2 paveikslas, `fig2` = 3, `fig3` = 4, `fig4` = 6 (spartos testas), `fig5` = 5 (etikečių auditas).

Archyve nėra `.parquet` ir `.joblib` failų. Juos galima atkurti paleidus notebook'o 2–5 skyrius (parquet) ir 8 skyrių (modeliai).

## Duomenų šaltiniai

|Rinkinys|Paskirtis|Licencija|Kaip įkeliamas|
|-|-|-|-|
|[PhreshPhish v1.0.1](https://huggingface.co/datasets/phreshphish/phreshphish)|mokymas ir vidinis testas|CC BY 4.0|Hugging Face, `datasets/phreshphish/phreshphish` (per `HfFileSystem`, skaitomi tik `url` ir `label` stulpeliai)|
|[Malicious URL Classification (706K)](https://www.kaggle.com/datasets/zishnusarker/malicious-url-classification-706k/data)|nepriklausomas išorinis testas|CC BY-SA 4.0|Kaggle, `zishnusarker/malicious-url-classification-706k` (per `kagglehub`)|

Žaliavinių duomenų archyve nėra; notebook'as juos atsisiunčia pats. Kaggle atsisiuntimui gali prireikti Kaggle prisijungimo.

## Eksperimento eiga

Notebook'o skyriai:

|Skyrius|Turinys|
|-|-|
|1|Aplinka, bibliotekų versijų ir `RANDOM\\\_STATE = 42` fiksavimas|
|2|Duomenų įkėlimas, etikečių suvienodinimas (0 – teisėtas, 1 – phishing); Kaggle paliekamos tik `benign` ir `phishing` klasės|
|3|URL normalizavimas, `has\\\_scheme` / `has\\\_https` / `has\\\_www` išsaugojimas, dedublikavimas, kelio ilgio auditas|
|4|`GroupShuffleSplit` pagal domenus (80 / 20), Kaggle išvalymas nuo mokymo domenų|
|5|Paruoštų aibių išsaugojimas į `.parquet`|
|6|Lokalus požymių išgavimas: 22 leksiniai požymiai + 3 000 simbolių 3–5-gramų TF-IDF požymių (išplėstinis rinkinys)|
|7|Balansavimas tik mokymo aibėje (`undersampling`, `class\\\_weight`)|
|8|Hiperparametrų derinimas (`StratifiedGroupKFold`, 3 klostės), 12 modelių mokymas ir vertinimas|
|9, 9b, 9c|NFR2 diagnostika: požymių poslinkis, Kaggle etikečių blokų auditas, vertinimas švarioje išorinėje dalyje|
|10|Vieno URL apdorojimo sparta CPU aplinkoje (tinklo jungtys užblokuotos)|
|11|Grafikai ir suvestinių eksportas|

**Aibės:** mokymas 535 871 URL (236 205 phishing), vidinis testas 118 668 URL, išorinis testas 409 311 URL (131 717 phishing). Aibės nesidalija domenais (nutekėjimo tarp mokymo ir testų nėra).

**Modeliai:** Logistinė regresija (`LR`, su `StandardScaler`), Random Forest (`RF`) ir XGBoost (`XGB`). Požymių rinkiniai: `baseline` (22 leksiniai požymiai) ir `extended` (+ TF-IDF). Balansavimas: `undersampling` arba `class\\\_weight`.

## Pagrindiniai rezultatai

||Rezultatas|
|-|-|
|Geriausias vidinis modelis|`XGB\\\_extended\\\_undersampling`: F1 = 0,9474, FPR = 3,12 %|
|Tas pats modelis pilname Kaggle rinkinyje|F1 = 0,5061, FPR = 35,79 %, ΔF1 = 44,13 p. p.|
|ΔF1 visiems 12 modelių|42,66–47,85 p. p.; FPR išoriniame teste 34,03–56,98 %|
|Švari Kaggle dalis (0–240 000), geriausias FPR ≤ 5 %|`RF\\\_extended\\\_class\\\_weight`: slenkstis t = 0,86, F1 = 0,7081, FPR = 2,28 % (slenkstis parinktas toje pačioje aibėje)|
|Vieno URL trukmė (visi 12 modeliai)|vidurkis 4,24–19,02 ms, p95 5,46–24,75 ms, maksimumas ≤ 99,56 ms|

Esminė išvada: modeliai pasiekia aukštą kokybę vidiniame teste, bet perkeliami į kitą duomenų šaltinį smarkiai nukenčia. Dalis nuosmukio paaiškinama Kaggle etikečių kokybe (žr. toliau).

## Kaip paleisti

### Google Colab (rekomenduojama)

1. Įkelkite `KursinioEksperimentas.ipynb` į Google Colab ir pasirinkite CPU aplinką (eksperimentas atliktas su 2 vCPU).
2. Notebook'as naudoja Google Drive: pagal numatytuosius nustatymus rezultatai rašomi į `/content/drive/MyDrive/KursinioEksperimentineDalis` (`OUT\\\_DIR`). Jei norite kitos vietos, pakeiskite `OUT\\\_DIR` kiekvienoje ląstelėje, kur jis nurodytas.
3. Vykdykite skyrius paeiliui nuo 1 iki 11. Skyriuje 1 `tldextract` įdiegiamas automatiškai.

Pilnas 8 skyriaus mokymas užtrunka apie **2 valandas** (visų 12 modelių `train\\\_time\\\_s` suma ≈ 126 min, įskaitant kryžminę patikrą). Rezultatai išsaugomi po kiekvieno modelio, o pakartotinai paleidus jau apskaičiuoti modeliai praleidžiami (`\\\[PRALEISTA – jau apskaičiuota]`).

### Lokaliai

Notebook'as parašytas Colab aplinkai (`from google.colab import drive`, `drive.mount`). Paleidžiant lokaliai:

```bash
pip install -r requirements.txt
```

ir pašalinkite `drive.mount(...)` eilutes bei `OUT\\\_DIR` nukreipkite į vietinį katalogą. Likęs kodas nuo Colab nepriklauso.

## Modelių naudojimas

Kiekvienas `.joblib` failas yra pilnas `sklearn.Pipeline` (požymių apdorojimas + klasifikatorius), todėl atskirai mokyti TF-IDF ar skaleriu nereikia. URL požymius skaičiuoja funkcija `extract\\\_single\\\_url\\\_df`, aprašyta notebook'o 6 skyriuje, todėl pirmiausia reikia įvykdyti to skyriaus ląsteles.

```python
import joblib

pipe = joblib.load("models/XGB\\\_extended\\\_undersampling.joblib")
row = extract\\\_single\\\_url\\\_df("example.com/login/verify")   # notebook'o 6 skyrius
p\\\_phishing = pipe.predict\\\_proba(row)\\\[:, 1]\\\[0]
```

Pastabos:

* Numatytasis `predict` naudoja slenkstį 0,5. Pereinant į kitą duomenų šaltinį šis slenkstis nebėra tinkamas (žr. `fr7\\\_external\\\_clean\\\_results.csv`, kuriame pateikti optimalūs slenksčiai).
* Klasifikavimas vyksta visiškai lokaliai: `tldextract` naudoja vietinį viešųjų sufiksų sąrašą (`suffix\\\_list\\\_urls=()`), o 10 skyriuje tinklo jungtys matavimo metu užblokuotos ir užfiksuota 0 išorinių užklausų (NFR3).

## Atkuriamumas

* Fiksuotas `RANDOM\\\_STATE = 42` (padalijimas, derinimas, modeliai, spartos testo URL atranka).
* Tikslios bibliotekų versijos yra `env\\\_info.json` ir `nfr4\\\_reproducibility\\\_env.json` (Python 3.13.18, scikit-learn 1.6.1, xgboost 3.4.1, pandas 2.2.3, numpy 2.4.6, tldextract 5.4.0, joblib 1.6.0).
* Su kitomis bibliotekų versijomis ar gijų skaičiumi (ypač XGBoost) metrikos gali šiek tiek skirtis. Spartos rezultatai priklauso nuo aparatinės įrangos: jie gauti Colab CPU aplinkoje su 2 vCPU, `n\\\_jobs = 1`, 300 URL po 20 apšilimo.

## Žinomi apribojimai

* **Kaggle 706K etikečių kokybė.** Blokų auditas (`nfr2\\\_kaggle\\\_block\\\_audit.csv`, `fig5`) rodo, kad nuo maždaug 240 000-osios išvalytos išorinės aibės eilutės etikečių nuoseklumas smarkiai sumažėja (pvz., .edu / .gov domenai pažymėti kaip phishing). Todėl švariame vertinime naudojamos tik pirmosios 240 000 eilučių. Šis poaibis išrinktas pagal tų pačių modelių ROC-AUC ir .edu / .gov žymėjimo statistiką, o ne nepriklausomu rankiniu patikrinimu. Eilučių intervalai nurodomi **išvalytos** išorinės aibės (409 311), o ne originalaus Kaggle failo tvarka.
* **Tik URL eilutė.** Modeliai nenaudoja puslapio turinio, WHOIS, DNS ar kitų išorinių signalų.

