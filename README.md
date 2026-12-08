# Glasy
Glas-Kalender als PWA. Sync über Supabase (anonyme Anmeldung + Gruppencode).
Dateien: index.html, manifest.webmanifest, sw.js, icons/, vercel.json
Der Supabase-Schlüssel in index.html ist der öffentliche "publishable key" und darf öffentlich sein.
Der Schutz liegt in den Row-Level-Security-Regeln der Datenbank. Niemals einen secret/service_role-Key einbauen.
