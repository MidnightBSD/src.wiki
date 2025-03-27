# LLVM Changes

This page is a place to document changes needed to get LLVM running.

Ideally, we'd get a correct upstream patchset to LLVM.  That was tried around the LLVM 6/7 era and rejected. (We should try again at some point)

## MidnightBSD src patches
MidnightBSD (current 4.0) LLVM 18?
 
[patch 1](https://github.com/MidnightBSD/src/commit/8ea22bf213d951cd8786f3cf7a24292006dea86e)
[patch 2](https://github.com/MidnightBSD/src/commit/920bb232cf32f53509f97d33fd5d5f3eb25291b6)
[patch 3](https://github.com/MidnightBSD/src/commit/6a49a2923d772ca7aefa5ed9e5756ebf6bcfa4b8)
[patch 4](https://github.com/MidnightBSD/src/commit/be654c96020d58c7c6215c983f0865028df5b62b)
[patch 5](https://github.com/MidnightBSD/src/commit/fa23ed7f1b328a05d5a521a244837c045566404b)
[patch 6](https://github.com/MidnightBSD/src/commit/01ff899a4946ab4d4d70d516bf04dba19c08aa8a)
[patch 7](https://github.com/MidnightBSD/src/commit/855862fc0dc044413c14f64cddffe29e44efd979)
[patch 8 (LLDB)](https://github.com/MidnightBSD/src/commit/9c0237527deedb9ade1fb0b29bcea9d073b1511c)
[patch 9](https://github.com/MidnightBSD/src/commit/1db8d069fc03989d74fee35cb7f019193216ab3f)
[patch 10](https://github.com/MidnightBSD/src/commit/ba9275eaf0db373512209a35f6c7bcf617227db7)
...

## mports

### clang

These are 'hacks' to get the FreeBSD target to work, not the proper way to do this.

clang/lib/Basic/Targets/OSTargets.h

In the FreeBSD target, we do a hack to get `__MidnightBSD__` and `__MidnightBSD_cc_version` defined

```c

#ifndef MIDNIGHTBSD_CC_VERSION
 #define MIDNIGHTBSD_CC_VERSION 0U
 #endif
 
               // FreeBSD Target
template <typename Target>
class LLVM_LIBRARY_VISIBILITY FreeBSDTargetInfo : public OSTargetInfo<Target> {
protected:
  void getOSDefines(const LangOptions &Opts, const llvm::Triple &Triple,
                    MacroBuilder &Builder) const override {
    // FreeBSD defines; list based off of gcc output

    unsigned Release = Triple.getOSMajorVersion();
    if (Release == 0U)
      Release = 8U;
    unsigned CCVersion = MIDNIGHTBSD_CC_VERSION;
    if (CCVersion == 0U)
      CCVersion = Release * 100000U + 1U;

    Builder.defineMacro("__MidnightBSD__", Twine(Release));
    Builder.defineMacro("__MidnightBSD_cc_version", Twine(CCVersion));
    // freebsd compatibility
    Builder.defineMacro("__FreeBSD__", Twine(13U));
    Builder.defineMacro("__FreeBSD_cc_version", Twine(CCVersion));
    Builder.defineMacro("__KPRINTF_ATTRIBUTE__");
    DefineStd(Builder, "unix", Opts);
    if (this->HasFloat128)
      Builder.defineMacro("__FLOAT128__");
```

### See Also

[LLVM Hacks for building things](LLVM-hacks-for-MidnightBSD-3.x)