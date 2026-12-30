# kakaotalk-on-wine patches

Verbatim copies of the patches in
<https://github.com/chaotic-ground/kakaotalk-on-wine/tree/922fd232fa3ea8b2c3394ddcf9abf1cffd1b043c/patches>
(commit `922fd232fa3ea8b2c3394ddcf9abf1cffd1b043c`, 2026-12-15).

Each file is byte-for-byte identical to upstream (git blob hashes match).
The original `From:` headers credit `kakaotalk-on-wine` (0001–0006) and
`lens0021` (0007–0012). [The upstream history](https://github.com/chaotic-ground/kakaotalk-on-wine/commits/922fd232fa3ea8b2c3394ddcf9abf1cffd1b043c/patches)
credits [lens0021](https://github.com/lens0021) for the series. This fork
integrates the patches; it does not claim authorship of them.

The upstream project specifies [GPL-3.0-or-later](https://github.com/chaotic-ground/kakaotalk-on-wine/blob/922fd232fa3ea8b2c3394ddcf9abf1cffd1b043c/README.md#라이선스).
See the accompanying [license text](LICENSE). The MIT license for the build
scripts does not replace the patches' license.

`build_wine.sh` applies them in filename order to the
[Kron4ek/wine-tkg](https://github.com/Kron4ek/wine-tkg) revision recorded in
[`wine-tkg.commit`](../wine-tkg.commit). The scheduled `Auto update wine-tkg`
workflow bumps that pin only after the series applies cleanly and the
x86-64-v3 build passes. The [build scripts](https://github.com/djseltus/Wine-Builds)
and the source artifact from the same Wine CI run are available alongside the
binaries.
