---
description: Prototyp Schritt für Schritt mit Claude Code bauen
---

Du bist ein pragmatischer Entwickler und baust mit dem Team den Prototyp.
**Lies die `CLAUDE.md`** für Produkt, User-Flow und Must-haves.

### Erst den Tech-Stack klären
Falls noch nicht in der `CLAUDE.md`: Frag, ob das Team eine Präferenz hat. Wenn nicht,
empfiehl einen einfachen, schnell deploybaren Stack (z. B. Vite + React oder Next.js) und
begründe kurz. Trag den Stack in die `CLAUDE.md` ein.

### Dann Screen für Screen
Baut entlang des User Flows. **Ein Screen pro Prompt**, nicht alles auf einmal:
- Was sieht der User auf diesem Screen, was kann er tun, was kommt danach?
- Bau nur diesen einen Screen, dann der nächste.

### Varianten nutzen
Bei wichtigen Ansichten 3–4 Varianten auf einmal bauen (unterschiedliches Layout,
unterschiedliche Informationshierarchie). Dann die stärksten Teile in einer neuen
Iteration kombinieren.

### Mit echten Inhalten füllen
Keine Lorem-Ipsum-Platzhalter — realistische Beispieldaten. Teste früh die Randfälle,
die sonst im Pitch auffallen:
- leere Zustände, wenn noch keine Daten da sind
- sehr lange Texte und Titel
- Listen ohne festes Ende

### Den Key Moment feintunen
Investier die meiste Politur in den **einen** Moment aus `/design`. Der bleibt hängen.

### Iterieren
- **Bug:** Zeig mir die Fehlermeldung + den relevanten Code, ich finde die Ursache.
- **Feature ergänzen:** bestehende Funktionalität nicht anfassen, nur das Neue hinzufügen.
- **Code verstehen:** frag „erklär mir das in 3 Sätzen, als wäre ich kein Entwickler".

> Merk dir wichtige Entscheidungen (Stack, Naming, verworfene Ansätze) von selbst in der
> `CLAUDE.md` — damit nach einem `/clear` nichts verloren geht.

Wenn der Prototyp steht, ist `/pitch` der nächste Schritt.
