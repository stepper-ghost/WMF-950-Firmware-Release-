# Kabine – Releases für die WMF 950 S

Dieses Repository enthält **nur signierte App-Versionen** (APK) der Kabine-Bedienoberfläche, keinen Quellcode.

- Das Panel prüft täglich die Releases hier und bietet neue Versionen an – am Panel oder über Home Assistant (Update-Entität „Kabine-Firmware“).
- Jede Version trägt `kabine-release.json` + `kabine-release.json.sig` (ECDSA P-256). Die App installiert nur, wenn die Signatur zum eingebauten Schlüssel passt, Prüfsumme, Paketname, Zertifikat und Version stimmen.
- Installation nur bei ausgeschalteter oder ruhender Maschine (kein Bezug, keine Pflege).
