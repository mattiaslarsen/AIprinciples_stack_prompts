🛡️ Principer för AI-vänlig Security & Katalogstruktur
🔐 SECURITY
1. Säkerhet ska vara promptbar
Allt skydd ska kunna förklaras, testas och granskas via prompts – inte bara via konfigfiler och dokumentation.

RLS, auth, tokens, rate limiting – allt bör kunna beskrivas i en prompt

Exempel: "Vilka säkerhetslager gäller för /api/invoices?"

2. Externa tjänster får inte äga våra nycklar
API-nycklar lever i Vault, anrop sker via våra wrappers, inte deras.

Supabase Vault + clients/

Inget i frontend – aldrig.

3. Auth är en modul – inte ett nervsystem
Autentisering är isolerad. Den blandas aldrig med affärslogik.

auth.py, auth_clients/, auth_routes/

All MFA, sessions och device handling där – aldrig i handlers

4. RLS-policies är kod – inte bara databasmagi
Regler skrivs, dokumenteras och promptas. Vi testar dem i kod, inte bara i SQL GUI.

rls/ med testdata

Beskriv varje policy med exempel-prompt: "Visa mig vad en admin får se"

5. Inputvalidering är backendens ansvar
Fronten hjälper till, men backend validerar alltid – med tydliga scheman.

Använd Zod eller Pydantic

Lägg dem i validation/, inte blandat i handlers

🗂️ STRUKTUR
6. Två nivåer är max
Djupa träd tappar både människor och AI. Två nivåer med tydliga namn räcker.

security/auth/, inte security/policies/oauth/fallback/google.py

Korta, semantiska namn i mapp och fil

7. README i varje mapp är en AI-kompass
Varje mapp förklarar sitt syfte, sin struktur och hur man promptar den.

📚 Huvud-README = index med länkar

📁 Undermappar = egen README som fungerar som AI-förstärkt doc

8. Systemet ska kunna mappas
Endpoint → validering → auth → RLS → loggning → begränsning = tydlig karta

map.yaml eller security_map.json

Promptbar: "Vad skyddar endpoint X?"

9. Security ska kunna bytas ut utan panik
MFA-leverantör, auth-flöde eller ratelimiter? Det är bara en modul.

Exempel: "Switch from Auth0 to Supabase, same structure"

10. Säkerhet får inte bromsa tempo – bara skydda det
Vi bygger så vi kan deploya utan ceremony – även med bra säkerhet.

Använd make audit, make security-checks

Automatisera tester av RLS, sessions, tokens