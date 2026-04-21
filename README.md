# L'influenza delle variabili macroeconomiche sui redditi delle famiglie: un confronto Italia-Stati Uniti

Questo repository contiene la tesi di laurea triennale in **Statistica, Economia e Finanza** presso la **Sapienza Università di Roma**.

## Autore
* **Emidio Grillo** (Matricola 1996918)
* **Relatore:** Prof. Roberto Zelli
* **Correlatore:** Prof.ssa Maria Grazia Pittau
* **Anno Accademico:** 2023/2024

## Descrizione del Progetto
L'obiettivo della tesi è analizzare come le principali variabili macroeconomiche (disoccupazione, inflazione e crescita del PIL) influenzino i redditi delle famiglie in Italia e negli Stati Uniti, confrontando i due contesti economici.

Lo studio si distingue per l'analisi dettagliata di diversi segmenti della distribuzione del reddito (quantili), permettendo di osservare come gli shock macroeconomici colpiscano in modo differente le fasce più povere rispetto a quelle più abbienti.

## Metodologia
A differenza della tradizionale regressione quantilica, il lavoro utilizza una serie di **modelli di regressione non lineari segmentati** per specifici livelli di reddito.

Il modello econometrico stimato è un **modello log-lineare** con variabili ritardate e trend temporale:

$$ln \, y_{t}(p)=\delta_{0}(p)+\delta_{1}(p)ln \, y_{t-1}(p)+\delta_{2}(p)\Delta \, ln \, CPI_{t}+\delta_{3}(p)UNEMP_{t}+\delta_{4}(p)\Delta \, ln \, GDP_{t}+Year_{t}+\epsilon_{t}(p)$$

### Software utilizzato
* **SAS:** Per la stima dei parametri tramite il metodo dei minimi quadrati ordinari (OLS).

## Risultati Principali
* **Disoccupazione:** Ha un impatto fortemente negativo in entrambi i paesi, colpendo in modo sproporzionato le fasce di reddito più basse (primo decile).
* **Inflazione:** Mostra comportamenti divergenti; negli USA ha un impatto regressivo (colpisce di più i poveri), mentre in Italia i dati mostrano una forma a "U" con coefficienti positivi agli estremi della distribuzione.
* **Crescita PIL:** In Italia, i benefici della crescita mostrano una distribuzione più evidente verso i segmenti più poveri rispetto agli Stati Uniti, dove la correlazione tra crescita aggregata e redditi familiari medi/bassi è risultata meno significativa nel periodo analizzato.

## Fonti Dati
I dati sono stati raccolti da: ISTAT, Eurostat, World Bank, Bureau of Labor Statistics (BLS) e US Census Bureau.
