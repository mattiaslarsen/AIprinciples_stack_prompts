# Makefile Style Guide

## Kärnprincip
Makefiles är **experimentverkstäder** för att snabbt provtrycka moduler, komponenter och flöden. Fokus på VAD man uppnår, inte HUR.

## Format

### Help-sektion (alltid först)
```makefile
.PHONY: help
help:
	@echo "📚 [Projektnamn] – Vad vill du göra?"
	@echo ""
	@echo "[Emoji] [Kategori]:"
	@echo "  make [target]         – [Vad det uppnår]"
```

### Namngivning
- **Outcome-driven**: `auth`, `protected`, `payment`, `docs`, `components`
- **Varianter med suffix**: `protected`, `protected-last`, `protected-unauth`  
- **Flöden med prefix**: `audit-auth`, `flow-purchase`, `test-all`

### State-hantering
```makefile
token:
	@[kommando] > .token && echo "🔐 Token sparad"
protected-last:
	@[kommando] $$(cat .token)
logout:
	@rm -f .token && echo "🔓 Token raderad"
```

### Progressiva flöden
```makefile
audit-[namn]:
	@echo "🔍 1️⃣ [Beskrivning]:"
	@make [target1]
	@echo "\n🔐 2️⃣ [Beskrivning]:"
	@make [target2]
```

## Obligatoriska targets

### Utveckling
- `dev` - startar utvecklingsläge
- `sync`/`deps` - installerar dependencies

### Dokumentation & UI
- `docs` - öppnar/visar API-dokumentation (Swagger/ReDoc URLs)
- `components`/`storybook` - komponentbibliotek

### Provtryckning
- Modulära targets för varje funktionalitet
- Audit/flow-targets för hela användarresor

## Formatregler

1. **Använd @** för att dölja kommandon, visa endast output
2. **Ge feedback** med echo och emojis vid viktiga operationer
3. **Gruppera** relaterade targets i help-sektionen
4. **Visa URLs** för webbaserade verktyg (Swagger, Storybook)
5. **.PHONY** för alla targets som inte skapar filer

## Emojis (sparsamt)
- 📚 Dokumentation
- 🚀 Start/kör
- 🔍 Inspektera
- 🔐 Auth/säkerhet
- ✅ Framgång
- 🧪 Test
- 🎨 UI/komponenter

## Exempel-skelett
```makefile
.PHONY: help dev docs components auth protected audit-auth

help:
	@echo "📚 Projektnamn – Vad vill du göra?"
	@echo ""
	@echo "🚀 Utveckling:"
	@echo "  make dev              – Starta utveckling"
	@echo "  make components       – Öppna komponentbibliotek"
	@echo "  make docs            – Visa API-dokumentation"
	@echo ""
	@echo "🔍 Provtrycka:"
	@echo "  make auth            – Testa autentisering"
	@echo "  make audit-auth      – Kör hela auth-flödet"

docs:
	@echo "📚 API Documentation:"
	@echo "Swagger: http://localhost:8000/docs"
	@echo "ReDoc: http://localhost:8000/redoc"

components:
	@echo "🎨 Startar Storybook..."
	@npm run storybook
```

## Direktiv

- **Prioritera upptäckbarhet** - help ska ge snabb överblick
- **Outcome över implementation** - vad uppnås, inte hur
- **Modulärt** - små targets som kan kombineras
- **Visa URLs och endpoints** - gör det lätt att komma åt verktyg
- **Konsekvent format** - samma struktur genom hela filen