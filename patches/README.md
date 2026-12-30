# kakaotalk-on-wine patches

Verbatim copies of the patches in
<https://github.com/chaotic-ground/kakaotalk-on-wine/tree/922fd232fa3ea8b2c3394ddcf9abf1cffd1b043c/patches>
(commit `922fd232fa3ea8b2c3394ddcf9abf1cffd1b043c`, 2026-12-15).

Each file is byte-for-byte identical to upstream (git blob hashes match).
Authorship is recorded in each patch's `From:` header (`kakaotalk-on-wine`
for 0001-0006, `lens0021` for 0007-0012). Upstream repository license:
GPL-3.0.

`build_wine.sh` applies them in filename order to Kron4ek/wine-tkg at commit
`0fa3a09ebcaf53a9c2651e0a2da98be0e705ae62` (Wine 12.0-rc2).
