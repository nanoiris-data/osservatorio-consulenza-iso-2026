Pagina canonica dello studio: https://consulentiiso.it/osservatorio

# Osservatorio della consulenza ISO in Italia 2026 — dati aggregati

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24979986.svg)](https://doi.org/10.5281/zenodo.24979986)

Dati aggregati dell'«Osservatorio della consulenza ISO in Italia 2026», studio realizzato da NanoIris in esclusiva per consulentiiso.it. Contiene solo tabelle aggregate già pubblicate sulla pagina dell'osservatorio: nessuna ragione sociale, nessun dato di persone.

- **Autore:** NanoIris (https://nanoiris.com)
- **Data:** 2026-12-06 (dati), 2026-12-08 (pubblicazione)
- **Licenza:** CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Attribuzione richiesta: «Elaborazione NanoIris su dati ANAC, modificati (CC BY-SA 4.0); dati ISTAT (CC BY 4.0)» e link a https://consulentiiso.it/osservatorio. Le opere derivate vanno condivise con la stessa licenza.
- **DOI:** https://doi.org/10.5281/zenodo.24979986

## File

### `data/osservatorio-consulenza-iso-2026-regioni.csv`

Società di consulenza ISO in elenco per regione, in rapporto a imprese attive e abitanti (ISTAT) e ai contratti pubblici ISO 2023-2026 (ANAC). 20 righe: 16 regioni, «Altre regioni» (Trentino-Alto Adige, Basilicata, Molise, Valle d'Aosta) e il totale Italia.

| Colonne | |
|---|---|
| Regione | regione (o gruppo di regioni con meno di 8 società; ultima riga = Italia) |
| Società in elenco | società di consulenza ISO nell'elenco consulentiiso.it (562 verificate al 26/11/2026) |
| Quota % | quota sul totale nazionale |
| Imprese con 10+ addetti (ISTAT 2024) | imprese attive con almeno 10 addetti, ISTAT ASIA 2024 |
| Società ogni 1.000 imprese 10+ | densità dell'offerta |
| Imprese attive (ISTAT 2024) | tutte le imprese attive |
| Abitanti al 1/1/2025 | popolazione residente ISTAT |
| Società per milione di abitanti | densità per abitante |
| Contratti pubblici ISO 2023-2026 (ANAC) | contratti con CIG per consulenza, formazione o certificazione ISO, per regione dell'ente committente |
| fonte; licenza; aggiornato | ripetuti su ogni riga |

### `data/prezzi-consulenza-certificazione-iso-anac.csv`

Quanto pagano gli enti pubblici per consulenza, ente di certificazione e mantenimento, per norma ISO: 25° percentile, mediana e 75° percentile in euro, IVA esclusa, da contratti ANAC (CIG gen 2023 - ott 2026).

| Colonne | |
|---|---|
| servizio | consulenza per la prima certificazione, ente di certificazione, mantenimento… |
| norma | ISO 9001, ISO 14001, ISO 45001, ISO/IEC 27001, UNI/PdR 125… |
| importo | per progetto, all'anno o per contratto |
| contratti; enti_committenti | numero di contratti e di enti distinti (minimo 8 contratti per riga) |
| p25_eur; mediana_eur; p75_eur | quartili dell'importo in euro |
| iva | esclusa |
| periodo; fonte; licenza | ripetuti su ogni riga |

Formato: CSV con separatore «;», UTF-8 con BOM, virgola decimale; gli importi sono numeri interi.

## Metodo

- Elenco consulentiiso.it: 562 società di consulenza ISO, sito letto per ciascuna (26/11/2026); solo società, niente professionisti o ditte individuali.
- Contratti pubblici: open data ANAC, 6.532 contratti con CIG (quasi tutti da gennaio 2023 a ottobre 2026) per consulenza, formazione e certificazione ISO; 48 CIG fuori tema esclusi a mano.
- Prezzi: quartili per servizio e norma, solo con almeno 8 contratti; IVA esclusa.
- Rapporti con imprese e abitanti: ISTAT, Registro delle imprese attive (ASIA) 2024 e popolazione al 1° gennaio 2025.

## Limiti

- L'elenco non è un censimento: non comprende professionisti e ditte individuali.
- I prezzi sono quelli pagati da enti pubblici, non listini del mercato privato.
- Nessuna fascia, densità o prezzo con meno di 8 casi.
- I dati Accredia citati nella pagina dello studio NON sono in questi file (diritti riservati ad Accredia).

## Fonti

- consulentiiso.it (elenco)
- ANAC, Banca dati nazionale dei contratti pubblici, open data — https://dati.anticorruzione.it/opendata (CC BY-SA 4.0)
- ISTAT — https://esploradati.istat.it (CC BY 4.0)

## Come citare

```
NanoIris (2026). Osservatorio della consulenza ISO in Italia 2026 — dati aggregati (versione 2026.12) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24979986. Studio: https://consulentiiso.it/osservatorio
```

Il report completo (35 pagine, PDF) con tutti i capitoli, le classifiche e i dati in Excel si scarica gratis da https://consulentiiso.it/osservatorio.

Prossimo aggiornamento: edizione 2027. Domande e dati su misura: intelligence@nanoiris.com

## English

Aggregated tables from the 2026 Observatory of ISO consulting in Italy by NanoIris: ISO consulting firms per region compared with ISTAT business and population data, and the price ranges (quartiles, EUR, VAT excluded) paid by Italian public bodies for ISO consulting, certification and maintenance, from ANAC open data (Jan 2023 - Oct 2026). No company or personal names. Data in Italian; licence CC BY-SA 4.0 (contains information from ANAC open data, modified).

Canonical page: https://consulentiiso.it/osservatorio · DOI: https://doi.org/10.5281/zenodo.24979986 · Cite as: NanoIris (2026), Observatory of ISO consulting in Italy 2026 — aggregated data, Zenodo, https://doi.org/10.5281/zenodo.24979986
