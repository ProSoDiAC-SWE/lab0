# 👥 OOP Contributors

Benvenuto nel repository collaborativo del corso di **Programmazione ad Oggetti** @ UniME!

Questo repository raccoglie i profili degli studenti del corso. Il tuo obiettivo è aggiungere il tuo file di profilo tramite una **Pull Request**.

---

## 🎯 Obiettivo

Contribuire al repository usando il flusso di lavoro collaborativo:
**Fork → Clone → Branch → Commit → Push → Pull Request**

---

## 📋 Istruzioni

### 1. Fork del repository
Clicca sul pulsante **Fork** in alto a destra e seleziona il tuo account.

### 2. Clone del tuo fork
```bash
git clone https://github.com/TUO-USERNAME/oop-contributors.git
cd oop-contributors
```

### 3. Crea un branch
```bash
git checkout -b add-contributor-TUONOME
```

### 4. Crea il tuo file di profilo
- Vai nella cartella `contributors/`
- Copia il file `template.md` e rinominalo con il formato `nome-cognome.md`
- Compila le tue informazioni seguendo il template

### 5. Commit e push
```bash
git add contributors/nome-cognome.md
git commit -m "Add contributor: Nome Cognome"
git push origin add-contributor-TUONOME
```

### 6. Apri la Pull Request
- Vai sul **tuo** fork su GitHub
- Clicca su **"Compare & pull request"**
- Verifica che il `base repository` sia `ProSoDiAC-SWE/oop-contributors`
- Scrivi un titolo descrittivo: `Add student: Nome Cognome`
- Clicca **"Create pull request"**

---

## 📁 Struttura del repository

```
oop-contributors/
├── README.md
└── contributors/
    ├── template.md        ← Copia questo file
    └── mario-rossi.md     ← Esempio già compilato
```

---

## ❓ Problemi?

Apri una [Issue](../../issues) descrivendo il problema che stai riscontrando.
