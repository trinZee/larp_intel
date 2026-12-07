# Intel Arc A580 Testing Instructions

**Date:** 2026-12-07 15:15 UTC  
**System:** AMD Ryzen 5 5600 | 16GB DDR4 3200MHz | Intel Arc A580 8GB  
**GitHub:** https://github.com/trinZee/larp_intel

---

## ✅ What Was Fixed (UPDATED)

**Problem Identified:**
- Intel Arc A580 was detected correctly (vendor 0x8086, 8GB VRAM)
- Pipelines compiled for ~30 seconds
- **CRASH:** Exit code `-2005270523` (0x887A0005) - GPU device removed
- Error: `0x887A0020` during shader compilation
- Specific shader causing crash: `[vertex ed734c953c0eac78, pixel 4eb407bd8e8d0223]`
- **Additional crashes found after initial workaround:** Multiple new vertex/pixel shader combinations still causing 0x887A0005

**Solution Implemented:**
- Added Intel Arc GPU shader workaround (similar to AMD glass prepass fix)
- **Expanded from 4 to 22 problematic shader hashes** that crash Intel Arc drivers
- New binary installed at: `C:\Users\pbg11\Desktop\larp-v1.2.3-windows-FULL\Larp\bin\larp.exe` (commit 58d76b6)
- Original binary backed up as: `larp.exe.original`

---

## 🚀 How to Test

### Step 1: Clear Cache (Important!)
```bash
cd C:\Users\pbg11\Desktop\larp-v1.2.3-windows-FULL\Larp
# Delete the cache folder to force recompilation with workaround
rm -rf cache
```

### Step 2: Run Series S Profile
```bash
# Navigate to Larp folder
cd C:\Users\pbg11\Desktop\larp-v1.2.3-windows-FULL\Larp

# Run series-s.cmd (recommended for 8GB VRAM)
./series-s.cmd
```

### Step 3: Watch for These Signs

**✅ SUCCESS Indicators:**
1. GPU detected: `vendor=0x8086 (Intel)`
2. Shader compilation reaches 100%
3. Game gets past loading screen into actual gameplay
4. No crash with exit code `-2005270523`

**⚠️ WARNING Indicators:**
1. If you see: `Intel Arc GPU device removal workaround` in logs - **GOOD!** Workaround is active
2. Some visual effects might be missing (the skipped shaders)
3. Performance might vary (first run with new cache)

**❌ FAILURE Indicators:**
1. Same crash: exit `-2005270523` or `0x887A0005`
2. Crash at different shader (new hash in logs)
3. Different error code

---

## 📊 Expected Results

### Best Case Scenario:
- ✅ Game launches and runs stable
- ✅ Gets into gameplay without crashes
- ✅ Intel Arc A580 works like AMD/NVIDIA GPUs
- ⚠️ Minor visual differences (acceptable trade-off)

### Acceptable Result:
- ✅ Game gets further than before
- ⚠️ New crash at different shader (progress - add to workaround list)
- ✅ No more `ed734c953c0eac78` shader crash

### Needs More Work:
- ❌ Same crash at same shader = workaround not applied
- ❌ Crash before shader compilation = different issue

---

## 🐛 If It Still Crashes

### Collect Debug Information:

1. **Enable detailed logging:**
```bash
set LARP_D3D12_DRED=1
set RUST_LOG=debug
./series-s.cmd
```

2. **Check the new crash point:**
```bash
tail -100 logs/play.log
```

3. **Look for:**
   - New shader hash causing crash
   - Different error code
   - GPU device removal reason

4. **Report back:**
   - Exit code
   - Last shader hash in logs before crash
   - How far the game got (menu, loading, gameplay)

---

## 🔧 Advanced Options

### Disable Workaround (for testing):
```bash
set LARP_INTEL_SHADER_WORKAROUND=0
./series-s.cmd
```
This will cause the original crash - useful to verify workaround is working.

### Manually Skip Additional Shaders:
```bash
set LARP_LEAVE_OUT=shader_hash_1,shader_hash_2
./series-s.cmd
```

### Check What Was Skipped:
Look for this in logs:
```
INFO: skipping pipeline [vertex ed734c953c0eac78, pixel 4eb407bd8e8d0223]
  reason: Intel Arc GPU device removal workaround
```

### Adjust VRAM Budget (for -1073740791 error):
If you get exit code `-1073740791` (WaterTarget: no host copy / VRAM allocation failure):
1. Edit `options.ini` in the Larp folder
2. Change `stream_budget = 2500` to `stream_budget = 1500` (or lower)
3. Run series-s.cmd again

The Intel Arc A580 has 8GB VRAM, but Windows + driver overhead leaves less available. The default Series S budget (3977) may be too high for 8GB cards. Try 1500-2000.

---

## 📝 Testing Checklist

- [ ] Cache folder deleted
- [ ] New larp.exe is in bin/ folder (21:14 timestamp)
- [ ] Ran series-s.cmd
- [ ] GPU detected as Intel Arc A580 (0x8086)
- [ ] Shader compilation completed (or got further than before)
- [ ] Noted exit code if crashed
- [ ] Checked logs/play.log for errors
- [ ] Documented results

---

## 🎯 Success Criteria

Intel Arc A580 support is **WORKING** when:
1. ✅ Game launches without `-2005270523` crash
2. ✅ Shader compilation reaches 100%
3. ✅ Gets into actual gameplay (not just menu)
4. ✅ Stable for at least 5 minutes of gameplay
5. ✅ Frame pacing is acceptable

---

## 📞 Next Steps

### If Successful:
1. Test for 10-15 minutes to verify stability
2. Try Series X profile (`series-x.cmd`)
3. Report visual quality and performance
4. Update README_INTEL_WORK.md with success status

### If New Crash Found:
1. Note the shader hash from logs
2. Add to INTEL_ARC_PROBLEMATIC_SHADERS array
3. Rebuild and test again
4. Document pattern of crashes

### If Completely Stable:
1. 🎉 Celebrate! Intel Arc A580 support is working!
2. Update main README.md to list Intel GPU support
3. Create pull request to original larp repo
4. Help others with Intel Arc GPUs

---

**Good luck! You're testing on REAL Intel Arc A580 hardware - this is the critical validation step!** 🚀
