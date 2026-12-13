# Familienassistent – Kopplungsseite für den Claude-Connector

Statische Seite, die Supabase Auth beim Verbinden mit Claude öffnet
(`consent.html?authorization_id=…`). Sie zeigt einen Kopplungscode, der in der
App Familienassistent bestätigt wird, und leitet danach zurück zu Claude.

Enthält keine Geheimnisse. Wird aus dem App-Repository erzeugt
(`scripts/build-connect-page.ts`) – hier nicht von Hand ändern.
