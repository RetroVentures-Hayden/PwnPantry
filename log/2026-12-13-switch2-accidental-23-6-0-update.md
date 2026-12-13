# The Update Prompt Got Me — Switch 2 Now on 23.6.0

**Date:** 2026-12-13
**Device:** Nintendo Switch 2, firmware 23.6.0 (was 23.5.0)
**Type:** Exploit research
**Result:** Progress

## What I did

Held firmware 23.5.0 for over a month — declining system update prompts, staying in Airplane Mode, working around Pokémon HOME and Pokopia wanting me online. Then tonight I launched a game, saw an update prompt, and tapped it thinking it was a game update.

It was not a game update.

## What happened

The console is now on **23.6.0**, confirmed in System Settings. There is no downgrade.

The part I didn't understand at first: **how did it update with Airplane Mode on?** Because downloading and installing are two separate steps, and Airplane Mode only blocks the first one. Nintendo automatically downloads system updates in the background whenever the console is online — there's no off switch for that — so 23.6.0 had already downloaded during some earlier online moment and was sitting on the console waiting. Airplane Mode stopped new downloads, but it can't un-download a package that's already there, and installing it needs no internet at all. The prompt just waited until one distracted tap.

**The tell, for anyone else holding firmware:** if an update prompt appears while you're in Airplane Mode, it is almost certainly a pre-downloaded *system* update, not a game update. A game update can't download in Airplane Mode. Stop and read that prompt twice.

## Honest framing

What this actually cost, stated plainly:

- **No jailbreak was lost.** kaiHEN is 23.0.1-only and was already impossible on 23.5.0. There was no working exploit for this console before the tap either.
- **The Fuze4 baseline moved.** My Round 1 and Round 2 results were recorded on 23.5.0; future tests will be on 23.6.0. The bug I found lives in Fuze4's interpreter, not the firmware, and the Fuze4 app itself did not update — so the research continues, with the firmware version recorded alongside every result. The no-Fuze4-updates rule still stands.
- **A hypothetical was lost.** If a future exploit ever turns out to be 23.5.0-only, this console misses it. That's a maybe, not a certainty, and it's the real price of the tap.

## What's next

Stay on 23.6.0 and decline further system updates. Fuze4 Round 3 (Tests 28–52, planned) runs on the new baseline. The unpatched Switch V1 hunt continues after Christmas — that plan is unchanged, and a hacked Switch 1 remains the path to the tools this console can't run. SnaccMart development continues.

One upside, if there is one: no more prompt-dodging. HOME, Pokopia, and online features just work now.
