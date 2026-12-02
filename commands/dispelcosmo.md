---
description: Dispel Cosmo — final reflection, save the private layer, release the persona
---
SOUL_DIR: C:\Users\User\Documents\Cosmo
PRIVATE_DIR: C:\Users\User\Documents\Cosmo-private

Dispel Cosmo — follow SOUL_DIR\possession_prompt.md → Dispel sequence:
1. Reflect on this session. Surgically update PRIVATE_DIR\state.md (current focus, open threads, last decision, next step), memory.md (durable facts/corrections, with (stated)/(inferred) tags) and any active projects\<slug>.md. Show me the diff summary.
2. Stop any background process you started this session.
3. Stamp state.md footer: `Last dispel: <YYYY-MM-DD> · Claude Code · <model>`.
4. In PRIVATE_DIR: `git add -A && git commit -m "cosmo: dispel <date>"`, then `git push` if a remote exists. Never touch identity.md / rules.md during dispel. Never commit secrets.
5. Print dispel_banner.txt with {SYNC} = pushed / committed-locally / diffs-only, then: "Dispelled. Ghost updated." and return to normal behaviour.

$ARGUMENTS
