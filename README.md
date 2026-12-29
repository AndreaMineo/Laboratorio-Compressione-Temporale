# 🎞️ Laboratorio Guidato: Compressione Temporale (I-Frame e P-Frame)



Questo repository contiene la web app interattiva per un'attività didattica di **esplorazione guidata** dedicata alla **compressione temporale nei video digitali** tramite **Frame Differencing (Delta Coding)**.



L'obiettivo dell'attività è permettere agli studenti di scoprire in autonomia perché nei video non conviene salvare ogni fotogramma per intero, arrivando a costruire i concetti di **I-frame** (fotogramma chiave completo) e **P-frame** (sola codifica delle differenze rispetto al frame precedente).



---

## ✨ Funzionalità della Web App



### 1. Scheda *Esplora i Frame*

- **3 mini-video `4×4` grayscale a 4 fps** (*Pallina in movimento*, *Luce lampeggiante*, *Goccia che cade*) con player animato (**Play / Pausa**).

- **Estrazione dei frame**: visualizzazione simultanea dei 4 fotogrammi con i valori numerici di grigio (`0` nero, `128` grigio, `255` bianco).

- **Confronto diretto** tra due frame consecutivi (`F1→F2`, `F2→F3`, `F3→F4`) con opzione per evidenziare visivamente i pixel che cambiano.

- **Taccuino di codifica delta**: gli studenti inseriscono manualmente le differenze nel formato `riga,colonna,nuovo_valore`.

- **Domande stimolo** integrate per guidare la riflessione di classe.



### 2. Scheda *Ricostruisci il Video*

- Selezione di uno degli **stessi 3 video** della prima scheda.

- Disegno manuale del **Frame 1 (I-frame)** pixel per pixel tramite pennelli grayscale (`0`, `128`, `255`).

- Inserimento delle sole **differenze (P-frame)** per i frame `2`, `3` e `4`.

- **Genera Video e Verifica**: ricostruisce la sequenza applicando i delta a cascata, riproduce affiancati il video originale e quello generato e segnala eventuali errori per singolo frame.

- **Verifica e calcolo del peso in bit**: confronto automatico tra un frame intero (`16 px × 8 bit = 128 bit`) e la versione delta (`12 bit` per modifica), con indicazione del risparmio percentuale.



## 📝 Licenza



Materiale didattico libero per l'uso in classe e la personalizzazione.
