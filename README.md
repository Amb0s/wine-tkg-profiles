# wine-tkg-profiles

Profiles for the [wine-tkg build-system](https://github.com/Frogging-Family/wine-tkg-git/tree/master/wine-tkg-git).

## Profiles

### Mousseux

Based on [wine-tkg-mainline](https://github.com/Frogging-Family/wine-tkg-git/blob/master/wine-tkg-git/wine-tkg-profiles/wine-tkg-mainline.cfg), fullscreen, Esync, Fsync, large address, Josh theme patches and no 32-bit libraries support included.

### Bordeaux

Based on [wine-tkg-mainline](https://github.com/Frogging-Family/wine-tkg-git/blob/master/wine-tkg-git/wine-tkg-profiles/wine-tkg-mainline.cfg) and [the external config](https://github.com/Frogging-Family/wine-tkg-git/blob/master/wine-tkg-git/wine-tkg-profiles/sample-external-config.cfg), fullscreen, NTSync, large address, Josh theme patches and no 32-bit libraries support included.

### Vermouth

Based on [wine-tkg-valve](https://github.com/Frogging-Family/wine-tkg-git/blob/master/wine-tkg-git/wine-tkg-profiles/wine-tkg-valve.cfg), no 32-bit libraries support included.

## Considered patches

* [valve_proton_fullscreen_hack](https://github.com/Frogging-Family/wine-tkg-git/tree/master/wine-tkg-git/wine-tkg-patches/proton/valve_proton_fullscreen_hack)
* [proton-cpu-topology-overrides](https://github.com/Frogging-Family/wine-tkg-git/tree/master/wine-tkg-git/wine-tkg-patches/proton-tkg-specific/proton-cpu-topology-overrides)
* [LAA](https://github.com/Frogging-Family/wine-tkg-git/tree/master/wine-tkg-git/wine-tkg-patches/proton/LAA)
* [proton-opencl](https://github.com/Kron4ek/Wine-Builds/blob/master/proton-opencl.patch)
* [remove-some-winecfg-features](https://github.com/bottlesdevs/build-tools/blob/main/runners/vaniglia/patches/0001-remove-some-winecfg-features.mypatch)
* [d2d1-Implement-drawing-for-ID2D1GeometryGroup](https://github.com/wine-staging/wine-staging/blob/master/patches/d2d1_ID2D1GeometryGroup/0002-d2d1-Implement-drawing-for-ID2D1GeometryGroup.patch)
* [pso2_hack](https://github.com/GloriousEggroll/wine-ge-custom/blob/master/patches/game-patches/pso2_hack.patch)

