# Migrazione da Godot a Unreal Engine

Wolf of War nasce in Godot e ha una versione Unreal in sviluppo. La [galleria](https://gruppofocaccina-lupi.studio/#galleria) raccoglie immagini di ambienti in lavorazione. La presenza di una scena in galleria non indica che il relativo capitolo sia completo.

## Verifiche previste

1. Conservare una copia di riferimento del progetto Godot per confrontare livelli, interazioni e ritmo delle sequenze.
2. Per ogni area trasferita verificare scala, collisioni, illuminazione, materiali e animazioni.
3. Provare i percorsi in editor e in una build di test. Registrare la mappa, il punto di partenza e gli eventuali problemi riproducibili.

## File del progetto Unreal

In un repository di sviluppo con accesso riservato, i file da valutare per il versionamento comprendono il descrittore `.uproject`, la configurazione condivisa in `Config/`, il codice in `Source/`, mappe e risorse in `Content/` e gli eventuali plugin necessari. Per i plugin distribuiti solo come binari, verificare come fornire le dipendenze prima di applicare le esclusioni del [`.gitignore`](../.gitignore). [Struttura delle cartelle di Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-directory-structure)

Il repository pubblico ospita il sito e queste note. Qualsiasi futura pubblicazione di codice, asset o pacchetti del gioco richiede una decisione dello studio sul materiale e sulle relative condizioni d’uso.
