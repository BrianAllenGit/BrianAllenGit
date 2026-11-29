# Brian Allen

AI engineer in Phoenix, Arizona. I build agent pipelines that ship reviewed code. 8+ years of fullstack work in Rails, TypeScript and Python.

Open to AI engineering roles and contracts.

## AI work

- **How I run agent work.** One orchestrator session holds the plan. Each worker gets one task. A separate review step checks every diff before a pull request opens. I decide what ships and I review the PRs.
- **A review catch, 2026-11-27.** An agent fixed a username lookup bug and every test passed. The review step saw the fix would have broken matching for names with underscores. It went back before any PR opened, and the shipped fix has tests for that case. I then changed my review rule: every bug-fix PR is checked for what the old behavior did on purpose.
- **[claude-skills](https://github.com/BrianAllenGit/claude-skills).** Five Claude Code skills that take an idea to a spec, a plan and reviewed code: `spec-then-plan`, `execute-plan`, `realize-idea`, `future` and `infodump`. Adapted in part from [obra/superpowers](https://github.com/obra/superpowers) (MIT).

## Free tools I built

Free, in Spanish and English, with no cookies, no ads and no accounts. They summarize official sources and say when the facts were checked. Not legal advice. All of them are listed at the [hub](https://brianallengit.github.io/).

- [Fresh Start Resume](https://brianallengit.github.io/fresh-start-resume/): build a one-page resume and save it as a PDF. Nothing leaves your device.
- [Conoce tus derechos](https://brianallengit.github.io/conoce-tus-derechos-az/): what to do if immigration agents show up, and free legal help in Arizona.
- [Renueva tu DACA](https://brianallengit.github.io/renueva-daca-az/): enter your expiration date, see the renewal window and add reminders to your calendar.
- [Escuela para todos](https://brianallengit.github.io/escuela-para-todos-az/): what official sources say about enrolling a child in public school.
- [Verifica tu ayuda](https://brianallengit.github.io/verifica-tu-ayuda-az/): check who is allowed to help with an immigration case.
- [Ser querido detenido](https://brianallengit.github.io/ser-querido-detenido-az/): guides and official tools for families of someone detained.
- [Calor](https://brianallengit.github.io/calor-ayuda-phx/): where to cool off in Phoenix and when to call 911.
- [Verifica tu vivienda sobria](https://brianallengit.github.io/verifica-vivienda-sobria-az/): check a sober living home in Arizona.
- [Es real esta llamada](https://brianallengit.github.io/es-real-esta-llamada-az/): spot fake addiction helplines and bail scam calls.

## Also

- [nix-config](https://github.com/BrianAllenGit/nix-config): my Nix setup for macOS and Linux.
