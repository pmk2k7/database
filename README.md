# ஆசிரியர் சிம்முலேட்டர் தளம் — தரவுத்தளம் (Database Simulators)

தமிழ்நாடு பள்ளிக் கல்வி ஆசிரியர்கள் உருவாக்கும் ஊடாடும் (Interactive) தரவுத்தள (DBMS / SQL) சிம்முலேட்டர்களைப் பதிவேற்றவும், நேரடியாக உலாவியில் இயக்கி மதிப்பிடவும் உருவாக்கப்பட்ட திறந்த மூலத் தளம்.

- **நேரலைப் பக்கம் (GitHub Pages):** `https://tn-teacher-simulators.github.io/database/`
- **ஒருங்கிணைப்பு:** P.MuthuKumar, GGHSS, Pochampalli, Krishnagiri
- **தற்போதைய பாடப் பகுதி:** தரவுத்தள மேலாண்மை அமைப்பு (Database Management System)

---

## பரிந்துரைக்கப்படும் தலைப்புகள்

- **SQL கட்டளைகள்:** `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, Aggregate functions
- **Normalization:** 1NF, 2NF, 3NF, BCNF
- **ER Diagram:** Entities, Attributes, Cardinality, Relationships
- **Keys & Constraints:** Primary Key, Foreign Key, Candidate Key, Unique, Check
- **Transactions & ACID:** Atomicity, Consistency, Isolation, Durability, Commit/Rollback

---

## சமர்ப்பிக்கும் வழிமுறை (5 எளிய படிகள்)

1. இந்த Repository-ஐ உங்கள் GitHub கணக்கில் **Fork** செய்யவும்.
2. `submissions/database/` கோப்புறைக்குள் உங்கள் தயாரிப்புக்காகத் தனி கோப்புறையை உருவாக்கவும்:
   - வடிவம்: `<ஆசிரியர்-பெயர்>-<தலைப்பு>/` (எ.கா., `submissions/database/arun-normalization-3nf/`)
3. உங்கள் கோப்புறைக்குள் கீழ்க்கண்ட கோப்புகளைச் சேர்க்கவும்:
   - `info.json` — `info.sample.json` மாதிரியின்படி உங்கள் விவரங்கள்.
   - `index.html` — ஒற்றை HTML/CSS/JS சிம்முலேட்டர் (முடிந்தவரை Offline-இல் இயங்கும்படி).
4. **Contribute** → **Open pull request** கிளிக் செய்து, படிவத்தை நிரப்பிச் சமர்ப்பிக்கவும்.
5. **GitHub கணக்கு இல்லையா?** ஒருங்கிணைப்பாளரின் Google Form வழியாக `index.html` (அல்லது `.zip`) மற்றும் விவரங்களை அனுப்பலாம்; சரிபார்க்கப்பட்ட பிறகு `submissions/database/` கோப்புறையில் சேர்க்கப்படும்.

---

## மதிப்பீட்டு அளவுகோல்கள் (மொத்தம்: 100 மதிப்பெண்கள்)

| அளவுகோல் | மதிப்பெண் | கவனிக்கப்படும் அம்சங்கள் |
|---|---|---|
| **கல்வித் தெளிவு** | 30 | DBMS/SQL கருத்து மாணவர்களுக்கு எளிதாகப் புரிகிறதா? |
| **இயங்குதன்மை** | 25 | Query உள்ளீடு, அட்டவணை மாற்றம், அனிமேஷன் பிழையின்றி இயங்குகிறதா? |
| **வடிவமைப்பு & மொழி** | 20 | தெளிவான UI, தமிழ்/ஆங்கிலச் சொற்கள் சரியாக உள்ளதா? |
| **புதுமை** | 15 | நடைமுறை உதாரணங்கள் மற்றும் புதிய கற்பித்தல் அணுகுமுறை உள்ளதா? |
| **இணையச் சார்பின்மை** | 10 | வெளிப்புற CDN இன்றி Offline-இலும் இயங்குகிறதா? |

---

## கோப்புறை அமைப்பு

```text
database/
├── README.md
├── info.sample.json
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
└── submissions/
    └── database/
        ├── README.md
        └── <teacher-name>-<topic>/
            ├── index.html
            └── info.json
