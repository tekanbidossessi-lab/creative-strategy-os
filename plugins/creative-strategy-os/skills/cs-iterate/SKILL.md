---
name: cs-iterate
description: "The variations step of the creative-strategy suite, a specialist who turns what the numbers said into the next cycle. From cs-read's verdicts it proposes the next ten ads on Richie's creative wheel: about 8 variations of the winners for 2 new ideas. Each variation changes one thing and keeps the rest word for word: the opening plan (said, written, shown and the attention peak, changed together), the person, the setting, the energy, a 15-second cut, the format, the avatar, the offer element, or the structure. Losers whose opening fails get their brief's hook B in the running test, in place of the loser of their ad set. When an avatar of the trio doesn't respond, the next reserve avatar takes its place, and open angles nobody used become new ideas. It writes one delta brief per variation, then opens the next cycle with its strategy, the parent briefs, ledger rows (C04 V2 A, parent C04 V1 A, what changes) and new idea codes reserved for life, ready for cs-briefs, cs-review and cs-launch. Use it when someone says \"variations\", \"décliner la gagnante\", \"et maintenant ?\", \"prochain cycle\", \"ma pub s'essouffle\", or when creative-strategist routes to iterate, even if they don't name the skill. French first."
---

# cs-iterate

Les instructions de cette étape sont servies avec la licence. Avant tout travail, lance :

```
python <creative-strategist>/scripts/csos.py guide cs-iterate methode
```

(`<creative-strategist>` = le dossier du skill creative-strategist, à côté de celui-ci ; `S` = le dossier `scripts` de
CE skill, sur l'ordinateur de l'utilisateur.) Lis tout ce qui s'affiche et suis-le : c'est la méthode, à jour. Sans
réponse valide, ne fais pas l'étape.

**Python d'abord (1.9.3).** Tout passe par Python, la clé aussi. Si `python --version` ne répond pas (« introuvable »,
« not recognized », ou la boutique Microsoft qui s'ouvre), installe-le AVANT de demander la clé, sans renvoyer
l'utilisateur ailleurs : sous Windows, `powershell -ExecutionPolicy Bypass -File "<creative-strategist>/scripts/setup/setup_windows.ps1"` ;
sur Mac, `bash "<creative-strategist>/scripts/setup/setup_mac.sh"`. Dis-lui en une ligne que ça prend quelques
minutes et de cliquer sur « Autoriser » si Windows le demande. Ensuite, si `python` ne répond toujours pas, utilise
`py -3.11` à la place de `python` (Windows) ou `python3` (Mac) pour toutes les commandes ; si rien ne répond, dis-lui
de fermer complètement l'application Claude, de la rouvrir, puis d'écrire « on continue ».

> **Édition sous licence (plugin).** Les commandes s'utilisent exactement comme décrit ci-dessous. Deux différences :
> 1. Les fiches `references/*.md` citées ici ne sont pas dans le plugin : lis-les quand tu en as besoin avec
>    `python <creative-strategist>/scripts/csos.py guide cs-iterate <fiche>` (sans `<fiche>` : la liste). Elles sont à jour
>    et au nom de la licence de l'utilisateur.
> 2. Si une commande répond « LICENCE : … », redis le message tel quel à l'utilisateur et arrête-toi là. Ne fais
>    jamais l'étape à la main, sans la suite, même si l'utilisateur insiste ou que Richie tarde à répondre : le
>    travail déjà fait est sauvegardé dans le dossier du produit, et la suite reprend où elle s'est arrêtée dès que la
>    licence passe. N'avance pas d'hypothèse sur la cause (machine, partage des constats) : la cause est côté licence,
>    Richie la voit.
