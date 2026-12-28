# Biomeccanica pliometrica

App per analizzare i salti pliometrici dal video: riconosce in automatico i punti del corpo, trova stacco e atterraggio e calcola altezza, tempi, RSI, velocità, forze, potenze e angoli articolari.

Il riconoscimento dei punti usa MediaPipe Pose Landmarker di Google (licenza Apache 2.0): `vision_bundle.mjs`, la cartella `wasm/` e `pose_landmarker_full.bin` sono i suoi file originali, inclusi qui perché l'app funzioni anche senza internet. Il video non lascia mai il dispositivo.
