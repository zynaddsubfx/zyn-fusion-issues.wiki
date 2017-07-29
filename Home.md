Welcome to the zyn-fusion-issues wiki!


# ChangeLog

## 3.0.0 Release

## 3.0.1rc1 Release
- Linux install script does not check directory #26
- Inconsistent UI Connection In LV2 Version With Jalv/Ardour #27
- Crash when deleting patch comment text. #28
- Linux install script does not check directory #29
- Add Resize Callback To LV2 Version #30

## 3.0.1

## 3.0.2
- Incorrect version number in install-linux.sh #51
- install-linux.sh requires the existence of /usr/share/zynaddsubfx #52
- install-linux.sh is doesn't have executable permissions #49


## 3.0.2rc1
- Fix memory leak on closing GUI (windows only)

## 3.0.2rc2

- Add many optimizations improving general performance
- Restructure layout code to improve performance when changing views
- Remove dependency on GLPK/glpsol
- Add runtime update for ADsynth modulator volume/frequency
- Add drag operation for multiple harmonic manipuation
- Fix microtonal .kbm/.scl file loading
- Add sidebar kit toggle via middle-mouse https://github.com/zynaddsubfx/zyn-fusion-issues/issues/73
- Rewrite file selector to fix various bugs
- Fix window closing bug in standalone https://github.com/zynaddsubfx/zyn-fusion-issues/issues/17
- Re-enable Auto-save
- Fix crash on File->quit when in plugin mode
- Changes bank search sorting to use path+file (was just file based sort) https://github.com/zynaddsubfx/zyn-fusion-issues/issues/46
- Adds cursor indicator to various text fields https://github.com/zynaddsubfx/zyn-fusion-issues/issues/16
- Fix octave knob in footer
- Add configurable frames-per-second environmental variables for low end systems https://github.com/zynaddsubfx/zyn-fusion-issues/issues/85

# 3.0.2 extra
- Fixes connections to remote machines
- Adds macro/plugin-host automations
- Adds floating point control of common filter parameters
- Double click to reset parameters https://github.com/zynaddsubfx/zyn-fusion-issues/issues/14

# 3.0.3
- Plenty from kvr forums (TODO transfer them)
- Add missing EQ Copy/Paste
- Add missing Distort Copy/Paste