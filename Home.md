# Spendify — Wiki

> Registro finanziario personale unificato con pipeline ibrida deterministica + LLM.
> **Offline-first · Privacy-safe · Open source**

🔗 [Repository GitHub](https://github.com/drake69/spendify) · [Landing page](https://drake69.github.io/spendify/)

---

## 📚 Indice

| Pagina | Descrizione |
|--------|-------------|
| [Progetto](Progetto) | Architettura, modello dati, stack tecnologico, decisioni di design |
| [Pipeline](Pipeline) | Flusso completo di importazione passo-passo |
| [Guida Utente](Guida-Utente) | Come usare l'app: import, review, regole, analisi |
| [Configurazione](Configurazione) | Impostazioni, backend LLM, provider API (Ollama, OpenAI, Claude…) |
| [Deployment](Deployment) | Installazione locale, Docker Compose, backup e ripristino |
| [Reference Guide](Reference-Guide) | Riferimento tecnico completo: normalizzatore, classificatore, categorizzatore |
| [Regole Deterministiche](Regole-Deterministiche) | Come funzionano le regole di categorizzazione |
| [Strumenti Deterministici](Strumenti-Deterministici) | Tool CLI e utilità di debug della pipeline |

---

## ⚡ Avvio rapido

```bash
git clone https://github.com/drake69/spendify.git && cd spendify
uv sync
ollama pull gemma3:12b
uv run streamlit run app.py
```

Apri **http://localhost:8501** → Impostazioni → aggiungi i tuoi conti → importa.

---

## 🗺️ Architettura in sintesi

```
File CSV/XLSX
  → Pre-processing       (strip righe sparse, drop colonne metadati)
  → Classificatore       (fingerprint SHA-256 → LLM se schema nuovo)
  → Normalizzatore       (encoding, parse_amount Decimal, SHA-256 tx_id)
  → Riconciliatore RF-03 (carta–conto corrente, 3 fasi)
  → Rilevatore RF-04     (giroconti interni)
  → Description cleaner  (LLM: rumore → testo canonico)
  → Categorizzatore      (regole → regex → LLM → fallback)
  → Database SQLite      (upsert idempotente)
```

---

*Wiki generata da [docs/](https://github.com/drake69/spendify/tree/main/docs) — aggiornata al 2026-03-16*
