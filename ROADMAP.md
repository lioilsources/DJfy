# ROADMAP — DJfy

Flutter DJ appka (deck s gramofonem, FX pad, chytré playlisty z Last.fm/GetSongBPM/SoundCloud) + party mód s Go relay a guest PWA.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: udržované (v1.4.1, poslední práce CI/Flutter 3.50)
- Poslední commit 2026-11-22
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Ověření na zařízení: checklist scratch decku (latence, paměť 4 PCM decků na iPhone 12 mini, party s FX), AirPlay/Sonos nikdy netestováno (`zdroj: Prompts/05-SCRATCH_DECK_AND_FX.md §7, Prompts/03-IPHONE_PARTY_HANDOFF.md`)
- [ ] FX: FLANGER, GATE a kvantizované zapnutí efektu nejsou hotové (`zdroj: Prompts/05-SCRATCH_DECK_AND_FX.md „Stav implementace“`)
- [ ] Party plán fáze 0–6: z fází 2–3 (relay, PWA, smart queue, Auto-DJ) je v kódu hotovo; Apple Music/MusicKit, Google Cast/Sonos UPnP (fáze 4), AI DJ hlas (fáze 5), venue mode + launch (fáze 6) v kódu nenalezeno (`zdroj: Prompts/01-PARTY_PLAN.md §7`, neověřeno)
- [ ] Otevřené otázky z původního plánu (FFT knihovna, offline mód, fallback „Poslechnout na SoundCloud“) mohly být vyřešeny (neověřeno) (`zdroj: Prompts/00-DJ_DECK_PLAN.md`)
- [ ] Obchody: privacy a store odpovědi jsou (#11); stav podání do App Store/Play neověřen (`zdroj: git log 2026-11-15`)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
