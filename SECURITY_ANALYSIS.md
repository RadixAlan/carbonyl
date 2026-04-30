# Security Analysis Report (Carbonyl)

Date: 2026-04-30 (UTC)
Repository: `/workspace/carbonyl`

## Scope
- Rust code static analysis/linting
- Build/test validation in debug and release profiles
- Dependency vulnerability auditing (Rust + Node ecosystems where applicable)
- Secret scanning for committed credentials
- Manual review of FFI/unsafe hotspots and process spawning paths

## Commands Executed
- `cargo clippy --all-targets --all-features -- -D warnings`
- `cargo test --all --all-features`
- `cargo check --all-targets --all-features --release`
- `cargo tree -d`
- `cargo audit -q` (tool unavailable)
- `cargo install cargo-audit --locked` (failed: crates.io access blocked by proxy 403)
- `cargo install cargo-deny --locked` (failed: crates.io access blocked by proxy 403)
- `cargo install cargo-geiger --locked` (failed: crates.io access blocked by proxy 403)
- `gitleaks detect --no-banner --source .` (tool unavailable)
- `go install github.com/gitleaks/gitleaks/v8@latest` (failed: proxy.golang.org forbidden)
- `npm audit --json` (failed: missing `package-lock.json`, ENOLOCK)
- `rg -n "unsafe\\s*\\{|std::process::Command|Command::new|set_var\\(|remove_var\\(|/tmp|tempfile|openssl|md5|sha1|eval\\(|exec\\(" src tests build.rs Cargo.toml`
- `rg -n "(?i)(api[_-]?key|secret|token|password|private[_-]?key|BEGIN (RSA|EC|OPENSSH) PRIVATE KEY)" . --glob '!target/**' --glob '!.git/**'`

## Results

### 1) Build/Test/Lint posture
- `cargo clippy --all-targets --all-features -- -D warnings`: **passed**.
- `cargo test --all --all-features`: **passed**.
- `cargo check --all-targets --all-features --release`: **passed**.
- Build consistently warns that Chromium x86_64 Debian sysroot is missing; this is a portability/linking risk but not itself a confirmed vulnerability in Rust sources.

### 2) Dependency-audit coverage
- Rust dependency vulnerability scanning could **not** be completed with RustSec because tooling install was blocked by upstream proxy (`CONNECT tunnel failed, response 403` to crates.io).
- Duplicate dependency check via `cargo tree -d` returned “nothing to print” (no duplicate versions in current target set).
- Node dependency audit (`npm audit`) could not run because the repo does not include a lockfile (`ENOLOCK`).

### 3) Secret scanning status
- `gitleaks` was not preinstalled, and installing it via Go was blocked (`proxy.golang.org ... Forbidden`).
- Regex-based scan found no obvious committed private keys in repository content.
- Secret/token keywords were found primarily in documentation and operational scripts (expected for CI/process docs), without exposed literal secrets in scan output.

### 4) Manual security findings

#### High-priority hardening opportunities
1. **Panic-to-abort risk in FFI entrypoint**
   - `carbonyl_bridge_main` uses `main().unwrap()` inside an `extern "C"` function.
   - Panic paths across FFI boundaries can terminate the process (DoS stability risk).
   - File: `src/browser/bridge.rs`.

2. **Unchecked pointer/UTF-8 assumptions at native boundary**
   - Several C ABI entrypoints use `as_ref().unwrap()`, `CStr::from_ptr(...)`, and `.to_str().unwrap()`.
   - Null/invalid pointers or non-UTF8 input from native caller can crash process.
   - File: `src/browser/bridge.rs`.

3. **Unchecked arithmetic before `from_raw_parts`**
   - Bitmap length is computed as `(width * height * 4) as usize`.
   - Lacking checked math can overflow for unexpected dimensions and produce invalid slice bounds.
   - File: `src/browser/bridge.rs`.

#### Medium-priority observations
4. **`unsafe impl Send/Sync` for callback wrapper needs explicit safety contract**
   - `CallbackData(*const c_void)` is marked `Send` + `Sync`.
   - Recommendation: add precise `// SAFETY:` rationale and constrain usage invariants.
   - File: `src/browser/bridge.rs`.

5. **TTY unsafe usage appears conventional and wrapped**
   - `isatty`, `tcgetattr`, `cfmakeraw`, `tcsetattr` wrappers are straightforward.
   - Continue preserving fd validity assumptions and io error propagation.
   - File: `src/input/tty.rs`.

### 5) Process execution review
- Spawn path is `Command::new(env::current_exe()?)` (self-exec), not shell interpolation.
- No shell-eval injection surface was observed in this execution path.
- File: `src/browser/bridge.rs`.

## Recommended Remediations
1. Replace FFI `.unwrap()` with explicit error handling and safe failure returns across C ABI boundaries.
2. Validate all inbound pointers/lengths and use checked arithmetic (`checked_mul`) before creating slices.
3. Add `// SAFETY:` notes for every `unsafe` block and `unsafe impl`, documenting invariants.
4. Add CI jobs that run `cargo audit`, `cargo deny`, and `gitleaks` in an environment with registry egress allowed.
5. Add fuzz targets for FFI-facing functions handling pointer/string inputs.
6. If Node audit is desired, commit a lockfile and run `npm audit --production` in CI.

## Overall Assessment
- **Current status:** no confirmed critical vulnerability from available static checks and manual review.
- **Key risk class:** reliability/memory-safety hardening at the Rust↔native FFI boundary (crash/DoS vectors from malformed native inputs).
- **Confidence:** moderate; materially improved by additional build/test passes, but still limited by blocked dependency/secrets tooling installs.
