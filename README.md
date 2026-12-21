# Sicurezza stradale – dataviz Radar QN

Dataviz interattive per l'articolo sulla sicurezza stradale a due anni dal nuovo Codice della strada.

- **La corsa verso il 2030: morti sulle strade e obiettivo europeo**: https://caterinamalanetto-star.github.io/sicurezza-stradale/corsa-2030/ (altezza iniziale 1115px)
- **Le 24 ore della strada: incidenti e morti per ora del giorno**: https://caterinamalanetto-star.github.io/sicurezza-stradale/ore/ (altezza iniziale 1010px)
- **Morti sulle strade provincia per provincia, 2025 contro 2019**: https://caterinamalanetto-star.github.io/sicurezza-stradale/province/ (altezza iniziale 1160px)
- **Cinture, seggiolini e telefono: Italia ed Europa a confronto**: https://caterinamalanetto-star.github.io/sicurezza-stradale/sedile-posteriore/ (altezza iniziale 1220px)
- **Chi ha investito chi: con quale veicolo si sono scontrati i morti sulle strade**: https://caterinamalanetto-star.github.io/sicurezza-stradale/scontri/ (altezza iniziale 1085px)
- **Dove finiscono le multe: Roma e Bologna a confronto**: https://caterinamalanetto-star.github.io/sicurezza-stradale/multe/ (altezza iniziale 1150px)
- **Guida dopo aver bevuto: cosa si rischia con il nuovo Codice**: https://caterinamalanetto-star.github.io/sicurezza-stradale/alcol/ (altezza iniziale 1070px)

Indice con anteprime e snippet: https://caterinamalanetto-star.github.io/sicurezza-stradale/

## Dati (`data/`, CSV con `;` e virgola decimale)

- `serie-morti-2010-2025.csv`: Istat-ACI, Incidenti stradali anno 2025, prospetto 1.
- `obiettivi-piano-nazionale.csv`: tappe 2024 e 2027 del Piano nazionale sicurezza stradale 2030 (Commissione europea, SWD(2026) 47); 2030 = metà dei morti del 2019 (Istat).
- `incidenti-per-ora-2025.csv`: Istat, tavola 2.10 (aggiornamento 15 ottobre 2026). La riga "imprecisata" serve per i totali.
- `morti-province-2019-2025.csv`: Istat, tavole 1.5 delle edizioni 2019 e 2025. Nomi uniformati ai confini (Bolzano/Bozen, Forlì-Cesena, Massa-Carrara, Reggio Calabria, Vibo Valentia, Barletta-Andria-Trani).
- `province.topo.json`: confini Openpolis su dati Istat, semplificati; le province della Sardegna sono unite in un'unica area perché i dati Istat 2025 usano le cinque province precedenti alla riforma.
- `comportamenti-italia-ue-2025.csv`: Commissione europea, SWD(2026) 47, tab. 16.7 (progetti Baseline e Trendline).

## Snippet per il CMS

Ogni dataviz si incorpora con l'iframe seguito dallo script inline di `assets/embed.min.js` (account `caterinamalanetto-star`): vedi `index.html`.

## Pubblicazione

GitHub Pages dalla root del branch `main`.
