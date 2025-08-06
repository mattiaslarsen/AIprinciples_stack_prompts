# 🎯 SYFTE
# maps.yaml är ett AI-läsbart systemregister.
# Den gör systemet promptbart, begripligt och situationsanpassat i realtid.

# AI ska kunna svara på frågor som:
# - Vad gör den här modulen?
# - Vilka inputs tar den emot?
# - Vad producerar den?
# - Vad kan jag byta ut?
# - Vad triggar vad?

# ✅ MANDATORY FÄLT per modul:
modulnamn:
  syfte: "Beskriv med naturligt språk vad denna modul gör i systemet."
  input: "Beskriv vilken data som kommer in (t.ex. request, fil, token)"
  output: "Beskriv vad som produceras eller returneras (t.ex. JSON, token, logg)"

# 🧩 OPTIONAL FÄLT per modul:
  beroenden: "Ange andra moduler som denna är beroende av (t.ex. services, clients)"
  trigger: "Vad som triggar modulen (t.ex. endpoint, make-kommandon)"
  anrop: "Exempel på hur modulen anropas eller används"
  format: "Vilken struktur, datamodell eller schema används"
  test: "Hur modulen testas eller valideras"

# 🔥 HELL NOs (anti-patterns):
- Upprepa inte exakt kod eller API
- För tekniska fält → AI kan inte tolka dem
- För mycket exempel → hallucinationsrisk
- Hoppa inte över syfte/input/output → då faller promptbarheten

# 🧠 Tips:
- Kortare är bättre – varje modul är en promptbar nod, inte en full dokumentation
- Lägg maps.yaml i roten
- Peka ut den i README.md + .cursor-rules.json
- Döp mappar efter syfte – så blir maps.yaml ännu tydligare
