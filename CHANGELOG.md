## [1.0.4] - 2026-12-02

### Changed
- Updated README with full 9/9 platform install matrix and published updated software docs.

## [1.0.3] - 2026-12-02

### Added
- **Cross-Platform 9/9 Packaging (`Makefile`, `.github/workflows/ci.yml`)**:
  - Added Windows MinGW64 link flags (`-lstele`, `-Wl,--export-all-symbols`) and enabled Arch Linux (`pacman`), Windows (`winget` + Scoop), Android (`android-lib`), and iOS (`ios-lib` + SwiftPM XCFramework) packaging alongside `deb`, `apk`, `rpm`, `brew`, and `openbsd`.

### Changed
- **Portable `libstele/mk` Build Modernization (`Makefile`, `Doxyfile`, `.github/workflows/ci.yml`)**: Migrated to `include ttypt/include.mk` via Make search paths, dropped legacy `../mk` fallback, adopted `CFLAGS-LIB`/`CFLAGS-BIN` in `objects-set.mk`, updated `Doxyfile` `@INCLUDE` to `../libstele/mk/Doxyfile`, and added explicit `libstele` packaging dependencies in CI (`645aa4b`, `beee916`, `81bb8e9`, `be04c83`, `17b59f0`).
- Refactored stllog logging comments, removed add-prefix paths, and cleaned dependencies.

## [1.0.2]

- **Declarative DSV Table (`data/races.dsv`)**:
  - Exported 5 playable species into declarative `data/races.dsv` table.
  - Refactored `src/libnd-race.c` to load race modifiers dynamically via `nd_table_load()`.
- **Two-Header Architecture (`<nd/race-types.h>`)**:
  - Extracted public types header `<nd/race-types.h>` defining `race_t`.
- **Documentation**:
  - Standardized README with man-src, art, and modder guide.

## [1.0.1]

- **macOS: link with `-undefined dynamic_lookup`.** macOS `ld` rejects
  undefined symbols in a shared library, but `WARN` needs `stllog` — an
  engine-provided function pointer resolved at `dlopen` time (Linux allows
  this by default). `-undefined dynamic_lookup` is the Darwin equivalent, set
  as `LDFLAGS-libnd-race-Darwin` so no other platform is affected.

## [1.0.0]

- **nd-race is now an installable library rather than a build artifact of
  the engine.** It builds and installs exactly two files,
  `lib/libnd-race.so` and `include/nd/race.h`, following the same layout as
  `axil-tty` and `axil-auth`, and the same layout `nd-core` was converted to
  first. Previously `make` produced a `race.so` named by the engine's
  `mods.load` and installed nothing. There is no `lib/nd-race.so` symlink:
  `mods.load` names this module `libnd-race`, the installed filename, and
  `module_load_path()` only appends `.so`.

- **The link line is libxylem alone.** `LDLIBS := -lxylem`; the engine is not
  linked. `NEEDED` is `libxylem.so` and `libc.so.6`.

- **The race API is declared in `<nd/race.h>`.** The five races, their
  per-attribute bonuses and their fight weight live there; this TU defines
  `ATTR_IMPL` because it co-implements `attr_stat` (base value + race bonus
  via `nd_last()`) from `<nd/attr.h>`.

- **`stat` became `attr_stat`.** The bare name collides with libc's `stat(2)`
  once `<sys/stat.h>` is in the TU.

- **First consumer of the engine's `nd_assoc` XY hook.** The name→race_id
  association goes through `nd_assoc` (secondary `race_rhd` linked to primary
  `race_hd`), resolving both handles via `hd_resolve()`.

- **`fighter_wt` deliberately returns only the racial weight**, with no
  `nd_last()` term — an open call, not an omission.

- **Dropped the `nd-mod.mk` dependency.** `nd-mod.mk` has now been deleted.
