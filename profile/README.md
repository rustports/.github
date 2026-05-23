<p align="center">
  <a href="https://rustports.org">
    <img src="rustports-logo.svg" alt="rustports" width="540">
  </a>
</p>

<p align="center">
  Faithful Rust ports of mature upstream projects.
</p>

A *faithful port* mirrors the upstream's structure — same function names, branch order, error messages — so the Rust code can be diffed against the original line by line. Behavior matches because structure matches; future upstream changes merge in at translation cost, not redesign cost.

→ Browse the catalog at **<https://rustports.org>**.

## Programs

End-user tools, each available as both a CLI binary and a library crate:

- **biber** — biblatex bibliography processor (port of Perl `biber`)
- **quickjs** — small JavaScript engine (port of QuickJS, C)
- **pandoc** — universal document converter (port of `pandoc`, Haskell)
- **ecj** — Eclipse JDT Java compiler frontend (port of `ecj`, Java)
- **llvm** — Clang frontend from the LLVM monorepo (port of `clang`, C++)

Plus the supporting Haskell library chain pandoc depends on (`hs-*`).

Status, conformance numbers, and `Cargo.toml` snippets: <https://rustports.org/packages.html>.
