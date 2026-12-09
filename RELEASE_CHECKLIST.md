# WhatSells – Freigabecheckliste (Stand: 09.12.2026)

**Diese Dokumente sind Entwürfe und nicht bereit zur Eingabe in Shopify.**

## Fehlende rechtliche Stammdaten
- [ ] Rechtlich korrekte Betreiberbezeichnung (Einzelunternehmen/Firma, ggf. GRVKN)
- [ ] Vollständige ladungsfähige Geschäftsanschrift gemäß § 5 DDG
- [ ] Erreichbare Support-/Datenschutz-E-Mail (die bisherige Adresse support@whatsells.com ist nicht verifiziert)
- [ ] Ggf. USt-ID, Handelsregister, Aufsichts-/DPO-Daten
- [ ] B2B-/B2C-Status, maßgebliche Vertragsbedingungen und Sprache final bestätigen

## Technische Datenschutzprüfung
- [ ] Shopify Customer Privacy Consent: Vor Setzen/Lesen nicht-notwendiger Cookie-/LocalStorage-Trackingdaten beachten. Der geprüfte Storefront-Code enthält noch keinen bestätigten Consent-Gate.
- [ ] Tracking-Cookies, lokale Speicherwerte und Laufzeiten vollständig inventarisieren
- [ ] Rolle des Betreibers (eigener Verantwortlicher vs. Auftragsverarbeiter) und ggf. AVV klären
- [ ] Render / DB / Supabase Storage / optionale OpenAI-Dienste: tatsächliche Aktivierung, Auftragsverarbeiter, Verarbeitungsorte, Drittlandtransfers nachweisen
- [ ] Löschfristen für Kampagnenereignisse, Sessions, Logs, KI-Daten, Backups konkret definieren
- [ ] Shopify compliance webhooks (data_request, customer_redact, shop_redact) real testen
- [ ] Alte Privacy-Policy nicht unverändert weiterverwenden

## Shopify- und GitHub-Pages-Veröffentlichung
- [ ] Entwürfe fachlich und rechtlich überprüfen, alle Platzhalter entfernen, Draft-Warnhinweise entfernen
- [ ] Freigegebene Dateien über PR in **main** übernehmen
- [ ] GitHub → Repository Settings → Pages → Quelle **main** / **root** aktivieren
- [ ] Öffentliche Links im privaten Browser prüfen:
  - https://grvkn.github.io/-whatsells-privacy.html/privacy-policy.html
  - https://grvkn.github.io/-whatsells-privacy.html/terms-of-service.html
- [ ] Verifizierte URLs in Shopify Dev Dashboard / App Store Listing eintragen

## Codebasis
- App: GRVKN/whatsells
- Statische Legal-Seiten: GRVKN/-whatsells-privacy.html
- Erhobene Daten geprüft: prisma/schema.prisma, app/routes/api.track.jsx, app/routes/go.$id.jsx, extensions/what-sells-tracker/assets/whatsells-tracker.js
- Webhooks: app/routes/webhooks.compliance.jsx

**Hinweis:** Diese Vorlagen sind keine Rechtsberatung und behaupten keine DSGVO-Konformität ohne Umsetzung und Prüfung.
