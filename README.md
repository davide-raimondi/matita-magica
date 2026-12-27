# ✏️ Matita Magica

*Interactive drawing lessons for children: 14 step-by-step animated tutorials, voice guidance and a personal gallery.*


<p align="center">
  <img src="https://image.thum.io/get/width/540/https://davide-raimondi.github.io/matita-magica/" alt="Schermata di matita-magica" width="320" />
</p>

> Web App educativa e interattiva per bambini per imparare a disegnare passo-passo, ottimizzata per browser desktop, smartphone e tablet.

[![Prova Ora](https://img.shields.io/badge/PROVA%20ORA-Live%20su%20GitHub%20Pages-success?style=for-the-badge&logo=github)](https://davide-raimondi.github.io/matita-magica/)

**Matita Magica** accompagna i bambini nell'apprendimento del disegno attraverso lezioni guidate e animate. La matita virtuale mostra in tempo reale la direzione e il movimento esatto di ogni tratto vettoriale, permettendo ai piccoli artisti di riprodurre facilmente il soggetto su carta e salvare le proprie creazioni in una galleria personale.

## ✨ Funzionalità Principali

- 🎨 **14 Lezioni Passo-Passo in Stile Kawaii (3 Categorie)**:
  - **🐾 Animali (6)**: 🐱 Gattino Dolce, 🐶 Cagnolino Allegro, 🐰 Coniglietto Birichino, 🐠 Pesciolino Tropicale, 🦋 Farfalla Magica, 🐧 Pinguino Birichino.
  - **🚗 Mezzi (4)**: 🚗 Macchinina Sprint, ✈️ Aereo nei Cieli, 🚀 Razzo Spaziale, ⛵ Barchetta a Vela.
  - **🌟 Natura & Oggetti (4)**: ⭐ Stella Sorridente, 🍦 Gelato Goloso, 🏠 Casetta nel Bosco, 🍄 Funghetto Magico.
- ✏️ **Tratto Vettoriale Animato & Velocità Regolabile**: Animazione progressiva del tratto con velocità *Normale* o *Lento* e rivelazione finale a colori.
- 🖌️ **Lavagna Magica & Ricalco Guidato (Ghost Tracing)**: Disegno libero con tratto fluido, 7 colori kawaii + **Penna Arcobaleno**, gomma, **Secchiello (Colora)**, **Timbri Kawaii**, **Undo / Redo** e sagome guida regolabili in opacità.
- 🔊 **Sintesi Vocale & Suoni Interattivi**: Lettura ad alta voce in italiano (manuale o automatica a ogni passaggio) ed effetti sonori sintetizzati con controllo volume.
- 🖼️ **Galleria Personale, Fotocamera & Condivisione**: Salvataggio su **IndexedDB** (senza il limite stretto di `localStorage`), acquisizione da **Fotocamera** o **Galleria**, visualizzatore a schermo intero e **Condivisione / Download** dei disegni.
- 📱 **Web App + App Android (APK)**: Interfaccia mobile-first touch-friendly disponibile sia su browser che come app Android nativa (`matita-magica.apk`).

## 📁 Struttura del Progetto

```text
matita-magica/
├── index.html                 # Web App principale
├── lessons_data.js            # Dataset completo delle 14 lezioni vettoriali (UTF-8)
├── preview_perfected.html     # Pagina di anteprima delle lezioni
├── logo.png                   # Icona dell'app
├── confetti.browser.min.js    # Libreria effetti di festeggiamento
└── GUIDA_ASSET_AI.md          # Guida ai prompt IA per generare video step-by-step
```

## 🛠 Tecnologie Utilizzate

- **HTML5 & SVG / Canvas** per l'interfaccia e l'animazione progressiva dei tracciati vettoriali.
- **CSS3** per il design responsive mobile-first, i temi colorati e le transizioni fluide.
- **Vanilla JavaScript (ES6+)** per il motore delle lezioni step-by-step, il sistema multilingua (IT/EN), la gestione della fotocamera/galleria e la **Web Audio API**.

## 🚀 Come Provare l'App

Puoi utilizzare l'applicazione direttamente dal browser, sia da smartphone/tablet che da PC:

👉 **[Prova ora Matita Magica su GitHub Pages](https://davide-raimondi.github.io/matita-magica/)**

### Esecuzione in Locale
1. Clona il repository:
```bash
git clone [https://github.com/davide-raimondi/matita-magica.git](https://github.com/davide-raimondi/matita-magica.git)
```
2. Apri il file `index.html` in qualsiasi browser moderno.

## 🤝 Crediti e Contatti

Progettata e sviluppata da **Davide Raimondi**.
- **GitHub**: [@davide-raimondi](https://github.com/davide-raimondi)
- **Instagram**: [@davide.raimondi94](https://www.instagram.com/davide.raimondi94)

---

© 2026 Davide Raimondi. Tutti i diritti riservati.
