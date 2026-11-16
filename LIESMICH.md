# Himmelhüpfer

Hüpfspiel (Doodle-Jump-Art) mit eigenen Figuren, fünf Höhenzonen, Gegnern, Items und Neigungssteuerung.
Läuft als installierbare Web-App (PWA) auf dem iPhone.

- **Quelle:** `himmelhuepfer.html` (Artefakt-Form, ohne `<html>`/`<head>`; dieselbe Datei wird als Artefakt auf claude.ai veröffentlicht).
- **Build:** `bash build.sh` erzeugt `index.html` (mit Manifest, iOS-Metadaten, Service-Worker-Registrierung) und setzt einen neuen Cache-Namen in `sw.js`.
- **Icons:** `bash icons.sh` rendert `icon.html` mit Edge headless nach `icon-512.png`, `icon-192.png`, `apple-touch-icon.png`.
- **Veröffentlichung:** GitHub Pages aus `main` im Repo `BWieBenny/himmelhuepfer`: https://bwiebenny.github.io/himmelhuepfer/ . Nur Pushes auf `main` erreichen das iPhone.
- **Installation iPhone:** Adresse in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Die Neigungssteuerung fragt beim Einschalten einmal nach der Berechtigung; im claude.ai-Artefakt ist sie gesperrt (iOS erlaubt den Sensor nicht in eingebetteten Rahmen).
- **Test ohne Node:** `index.html` mit Edge headless rendern (`--virtual-time-budget`, `--screenshot`, `--dump-dom`), Fehler über `window.onerror` in den Titel schreiben.
