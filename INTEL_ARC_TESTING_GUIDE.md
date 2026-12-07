# Intel Arc GPU Testing Guide

**Branch:** `intel-arc-support`  
**Primary Target:** Intel Arc A580  
**Last Updated:** 2026-12-07 14:08 UTC

---

## 🎯 Purpose

This guide is for testing the Intel Arc GPU support implementation on **real Intel Arc hardware**. The core vendor detection is implemented, but hardware-specific workarounds can only be identified through actual testing.

---

## ✅ Prerequisites

### Required Hardware
- **Intel Arc A580** (primary target) - 8GB GDDR6
- OR other Intel Arc discrete GPUs:
  - Intel Arc A310 (4GB or 6GB)
  - Intel Arc A380 (6GB)
  - Intel Arc A750 (8GB)
  - Intel Arc A770 (8GB or 16GB)
  - Intel Arc B570 or B580 (Battlemage, if available)

### Required Software
- **Windows 10 or 11 (64-bit)** - Build 19041 or later
- **Latest Intel Arc Graphics Drivers** - Download from [Intel Download Center](https://www.intel.com/content/www/us/en/download-center/home.html)
  - Recommended: Version 31.0.101.5333 or newer (December 2024+)
- **DirectX 12** with feature level 12_0 minimum
- **Rust toolchain** (stable) for building from source
- **Visual Studio 2022 Build Tools** with C++ support
- **Windows 10/11 SDK** (includes dxc.exe)

### Verify Intel Arc GPU
```powershell
# Check GPU in Device Manager
Get-WmiObject Win32_VideoController | Select-Object Name, AdapterRAM, DriverVersion

# Should show something like:
# Name: Intel(R) Arc(TM) A580 Graphics
# AdapterRAM: 8589934592  (8GB)
# DriverVersion: 31.0.101.5333
```

---

## 🔧 Build Instructions

### 1. Clone the Intel Arc Support Branch
```bash
git clone <YOUR_FORK_URL>
cd larp
git checkout intel-arc-support
```

### 2. Build from Source
```powershell
# Set Rust to stable
$env:RUSTUP_TOOLCHAIN = 'stable'

# Run tests
cargo test --workspace

# Build release binary
cargo build --release -p larp

# Binary will be at: target\release\larp.exe
```

### 3. Set Up Testing Environment
```powershell
# Copy the built binary to your test Larp folder
Copy-Item target\release\larp.exe C:\path\to\Larp\bin\larp.exe

# Or create a fresh test installation with the FULL release structure
# (see main README.md for full setup instructions)
```

---

## 🧪 Test Plan

### Phase 1: Basic Detection ✅ **[AUTOMATED TESTS PASSING]**
These tests verify Intel GPU detection without requiring hardware:

```bash
# Run Intel Arc detection tests
cargo test --package larp-gpu intel_arc_tests

# Expected output:
# test host::intel_arc_tests::intel_arc_generation_detects_alchemist ... ok
# test host::intel_arc_tests::intel_arc_generation_detects_battlemage ... ok
# test host::intel_arc_tests::intel_arc_generation_returns_none_for_non_arc ... ok
```

✅ **Status:** Complete - All tests passing

---

### Phase 2: Hardware Detection 🧪 **[NEEDS INTEL ARC HARDWARE]**

#### Test 2.1: Adapter Recognition
Run the larp binary and check the logs for Intel GPU detection.

**Expected Log Output:**
```
INFO host device: selected high-performance adapter
  adapter="Intel(R) Arc(TM) A580 Graphics"
  vendor=0x8086 (Intel)
  vram_mb=8192
```

**How to Check:**
```powershell
# Enable verbose logging
$env:RUST_LOG = "info"

# Run larp with any command (e.g., show help)
.\bin\larp.exe --help

# Check for Intel GPU detection in output
# Look for "0x8086 (Intel)" in the logs
```

**✅ Pass Criteria:**
- Log shows vendor ID `0x8086` with "(Intel)" label
- Adapter name contains "Intel" and "Arc"
- VRAM amount matches your GPU (e.g., 8192 MB for A580)

**❌ Fail Criteria:**
- GPU not detected at all
- Wrong vendor ID shown
- Error: "skipping adapter without enhanced barriers"
- Error: "D3D12CreateDevice failed"

---

#### Test 2.2: D3D12 Enhanced Barriers Support
Intel Arc GPUs should support D3D12 Enhanced Barriers (required for this compatibility layer).

**How to Check:**
```powershell
# Run with debug logging
$env:RUST_LOG = "debug"
.\bin\larp.exe --help

# Look for enhanced barriers check in logs
# Should NOT see: "skipping adapter without enhanced barriers"
```

**✅ Pass Criteria:**
- No "enhanced barriers" error
- GPU successfully selected

**❌ Fail Criteria:**
- Log shows: "skipping adapter without enhanced barriers"
- This would indicate Intel Arc driver issue or missing D3D12 feature

**If Failed:**
1. Update Intel Arc drivers to latest version
2. Verify Windows is up to date
3. Check DirectX 12 installation: `dxdiag` → Display tab → Check "Feature Levels: 12_0+"

---

### Phase 3: Shader Compilation 🧪 **[NEEDS INTEL ARC HARDWARE + GAME FILES]**

#### Test 3.1: Cold Shader Compilation
Test if shaders compile correctly on Intel Arc GPU.

**Prerequisites:**
- Full game files set up (see main README.md)
- Configured via `configure.cmd`

**How to Test:**
```powershell
# Launch with Series S profile (recommended for 8GB VRAM)
.\series-s.cmd

# Watch the shader compilation counter at top of window
# Should show: "Compiling pipelines: X/Y (Z%)"
```

**✅ Pass Criteria:**
- Compilation counter reaches 100%
- No shader compiler crashes
- No DXC errors in logs
- Game proceeds past shader compilation stage

**❌ Fail Criteria:**
- Compilation stuck or crashes
- Error: "DXC compilation failed"
- Exit code: `-2005270523` (GPU device removed during compilation)
- Shader compiler hang

**If Failed - Potential Intel-Specific Issues:**
1. **Intel graphics compiler (IGC) crash** - Similar to AMD's `amdxc64.dll` issues
2. **Wave size incompatibility** - Intel Arc uses SIMD16/SIMD32, check if wave32/wave64 translation works
3. **Shader model support** - Verify Intel Arc supports required shader features

**Debug Steps:**
```powershell
# Enable shader compilation diagnostics
$env:LARP_PIPELINE_WORKERS = "1"  # Single-threaded compilation for easier debugging
$env:RUST_LOG = "debug"

# Try compilation again
.\series-s.cmd
```

---

#### Test 3.2: Pipeline State Object (PSO) Caching
Test if compiled shaders cache correctly for Intel vendor ID.

**How to Test:**
```powershell
# First run - cold compilation
.\series-s.cmd
# Wait for 100% compilation, then exit game

# Check cache directory
Get-ChildItem -Recurse cache\

# Second run - should use cached PSOs
.\series-s.cmd
# Should be much faster to reach 100%
```

**✅ Pass Criteria:**
- Cache directory contains `.blob` files after first run
- Second run loads cached PSOs (much faster)
- No recompilation of same shaders

**❌ Fail Criteria:**
- Cache directory empty after first run
- Second run recompiles everything (no caching)
- Errors loading cached blobs

**If Failed:**
Check `crates/larp-gpu/src/pipeline/blobs.rs` - blob identity includes vendor/device ID, should work for Intel automatically.

---

### Phase 4: Runtime Stability 🧪 **[NEEDS INTEL ARC HARDWARE + GAME FILES]**

#### Test 4.1: Basic Game Launch
Test if game runs on Intel Arc after shader compilation.

**How to Test:**
```powershell
.\series-s.cmd
# Wait for 100% shader compilation
# Wait for input to be enabled (compilation bar disappears)
# Try keyboard/mouse input
```

**✅ Pass Criteria:**
- Game reaches main menu
- Input works (keyboard, mouse, controller)
- No immediate crashes
- Frame rate stable (monitor with F10 overlay)

**❌ Fail Criteria:**
- Exit code: `-2005270523` (GPU device removed)
- Exit code: `-1073741819` (access violation)
- Exit code: `-1073740791` (out of VRAM)
- Black screen after compilation
- Immediate hang or freeze

---

#### Test 4.2: VRAM Management (Intel Arc A580 - 8GB)
Test if 8GB VRAM is managed correctly.

**Recommended Settings for A580:**
```ini
# In options.ini or settings.ini:
stream_budget = 2500  # For 8GB VRAM (Series S profile)
```

**How to Test:**
```powershell
# Launch Series S profile (optimized for 8GB VRAM)
.\series-s.cmd

# Play for 5-10 minutes
# Monitor memory in F10 overlay
```

**✅ Pass Criteria:**
- No VRAM exhaustion crashes
- Stable performance over time
- Memory usage stays within budget

**❌ Fail Criteria:**
- Exit code: `-1073740791` ("WaterTarget: no host copy" - out of VRAM)
- Crashes after 5-10 minutes (VRAM leak?)
- Severe hitching or texture streaming issues

**If Failed - Intel Arc A580 8GB Workaround:**
```powershell
# Try lower stream budget
# In options.ini:
stream_budget = 2000  # More conservative for 8GB
```

---

#### Test 4.3: Frame Pacing & Performance
Test for Intel Arc-specific performance issues.

**How to Test:**
```powershell
# Launch with performance monitoring
$env:LARP_TRACY = "1"  # If Tracy profiling enabled
.\series-s.cmd

# Play for 10+ minutes
# Watch for hitches or stutters
# Check F10 overlay for frame times
```

**✅ Pass Criteria:**
- Smooth frame pacing
- No major hitches (>100ms frame times)
- Consistent performance

**❌ Fail Criteria:**
- Regular hitches every few seconds
- Stuttering during gameplay
- Frame time spikes >500ms
- Progressive performance degradation

**If Failed - Potential Intel-Specific Issues:**
1. **Pipeline residency** - Check if `drawn-pipelines.txt` system works on Intel
2. **Memory leaks** - Intel Arc-specific memory management issues
3. **Barrier transitions** - Check D3D12 barrier handling on Intel GPUs

---

### Phase 5: Extended Testing 🧪 **[NEEDS INTEL ARC HARDWARE]**

#### Test 5.1: Ray Tracing (Intel Arc DXR Support)
Intel Arc A580 supports DXR 1.1 ray tracing.

**How to Test:**
```powershell
# Enable ray tracing in game settings (if supported)
.\series-x.cmd  # Or series-s.cmd

# Check if RT works without crashes
```

**✅ Pass Criteria:**
- Ray tracing effects render correctly
- No crashes with RT enabled
- Performance within expected range

**❌ Fail Criteria:**
- Crashes when RT enabled
- Visual corruption with RT
- Severe performance issues unique to Intel Arc

---

#### Test 5.2: Upscaling Support
Test if FSR/other upscaling works on Intel Arc.

**Future Work:**
- Intel XeSS integration (Intel's DLSS equivalent)
- Native Intel upscaling support

**Current Test:**
```powershell
# Try FSR upscaling
# Should work on any GPU including Intel Arc
```

---

## 📊 Expected Results Summary

### ✅ What Should Work NOW:
1. **Intel Arc GPU detection** - Logs show "0x8086 (Intel)"
2. **Adapter selection** - Intel Arc selected as high-performance GPU
3. **Basic D3D12 support** - Device creation succeeds
4. **Enhanced barriers** - Required D3D12 feature should work
5. **Shader compilation** - Standard DXC compilation should work
6. **Pipeline caching** - Blob caching includes vendor ID, should work automatically

### ⚠️ What MIGHT Need Work (Hardware Testing Required):
1. **Intel-specific shader workarounds** - Similar to AMD's glass prepass fix
2. **Wave size handling** - Intel SIMD16/SIMD32 vs AMD/NVIDIA wave32/wave64
3. **Graphics compiler crashes** - Intel IGC stability vs DXC
4. **VRAM management quirks** - Intel Arc memory management differences
5. **Performance optimizations** - Intel Arc-specific pipeline residency or barrier handling

### ❓ What's Unknown (Needs Hardware):
1. **Intel XeSS integration** - Native Intel upscaling (future feature)
2. **Intel Arc Control integration** - Game profiles/settings
3. **ReBAR optimization** - Resizable BAR benefits on Intel Arc
4. **Multi-GPU scenarios** - Intel integrated + Arc discrete

---

## 🐛 Reporting Issues

### If You Encounter Issues on Intel Arc Hardware:

1. **Generate sanitized logs:**
```powershell
.\bin\larp.exe zip-logs
# Creates: logs\larp-logs-*.zip
```

2. **Collect System Info:**
```powershell
# GPU details
Get-WmiObject Win32_VideoController | Format-List Name, AdapterRAM, DriverVersion

# Windows version
Get-ComputerInfo | Select-Object WindowsVersion, OsHardwareAbstractionLayer
```

3. **Report in GitHub Issue:**
- Title: `[Intel Arc] <Short description>`
- Label: `gpu:intel` (request this label to be added)
- Include:
  - Intel Arc model (A580, A750, A770, etc.)
  - Driver version
  - `larp-logs-*.zip` attachment
  - Exact error message or exit code
  - Which test phase failed

4. **Update This Guide:**
If you find Intel Arc-specific workarounds, document them here and in `README_INTEL_WORK.md`.

---

## 🔧 Developer Notes

### Adding Intel-Specific Workarounds

If testing reveals Intel Arc needs shader workarounds (similar to AMD's glass prepass):

**Pattern to follow (from `pipeline/make.rs`):**
```rust
// Add Intel-specific shader hash constant
const INTEL_PROBLEM_SHADER: &str = "deadbeefcafebabe";

fn intel_shader_left_out(shaders: &[Arc<Shader>]) -> bool {
    static KEEP: OnceLock<bool> = OnceLock::new();
    if *KEEP.get_or_init(|| std::env::var_os("LARP_INTEL_WORKAROUND").is_some_and(|v| v == "1")) {
        return false;
    }
    static IS_INTEL: OnceLock<bool> = OnceLock::new();
    let is_intel = *IS_INTEL.get_or_init(|| crate::host::host().is_some_and(|h| h.is_intel()));
    is_intel && shaders.iter().any(|s| s.hash.eq_ignore_ascii_case(INTEL_PROBLEM_SHADER))
}

// Then add to left_out() function:
fn left_out(shaders: &[Arc<Shader>]) -> Option<&'static str> {
    if !leave_out().is_empty() && shaders.iter().any(|s| leave_out().contains(&s.hash)) {
        return Some("named in LARP_LEAVE_OUT");
    }
    if amd_glass_left_out(shaders) {
        return Some("AMD amdxc64 breakable-glass prepass crash workaround (LARP_AMD_GLASS_PREPASS=1 keeps it)");
    }
    if intel_shader_left_out(shaders) {
        return Some("Intel Arc shader workaround (LARP_INTEL_WORKAROUND=1 keeps it)");
    }
    None
}
```

### Environment Variables for Intel Testing

Suggested Intel-specific environment variables (add as needed):

```powershell
# Skip problematic Intel shader (if identified)
$env:LARP_INTEL_WORKAROUND = "0"  # Default: apply workaround

# Force wave size for Intel testing
$env:LARP_INTEL_WAVE_SIZE = "32"  # Test wave32 path

# Intel Arc generation override (testing only)
$env:LARP_INTEL_ARC_GEN = "Alchemist"  # or "Battlemage"

# Disable Intel-specific optimizations (testing)
$env:LARP_INTEL_NATIVE = "0"  # Fallback to generic path
```

---

## ✅ Success Criteria

Intel Arc A580 support is **COMPLETE** when:

1. ✅ All automated tests pass
2. ✅ Intel Arc A580 detected correctly in logs
3. ✅ Shaders compile without errors
4. ✅ Game launches and runs stable for 30+ minutes
5. ✅ VRAM management works with 8GB (Series S profile)
6. ✅ Frame pacing is smooth (no major hitches)
7. ✅ Pipeline caching works across runs
8. ✅ No Intel Arc-specific crashes identified
9. ✅ Documentation updated with any Intel-specific requirements
10. ✅ PR merged following AGENTS.md rules

---

**Hardware Testers:** Please report your results! This is critical for validating the Intel Arc support implementation.
