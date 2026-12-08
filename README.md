# armplay-runtime

The Linux base that ArmPlay's runtime programs share (PS4 now, PC games next). ArmPlay downloads it once, the first time
any of them starts, and each program then adds only its own part: `armplay-shadps4` (the PS4 emulator), `armplay-pc`
(Wine/Proton and store sign-in).

The base is glibc and its loader, the Vulkan loader, the Vortek graphics relay (client side), X11 pieces and certificates.
It is built by armplay-shadps4's workflow, which holds the build scripts, and published here as `runtime-base.zip`
(+ manifest, + `jnilibs.zip`: the loader that has to sit in the app's lib folder).

Licences: glibc LGPL-2.1+, Vortek LGPL-2.1, bachata-xserver LGPL-2.1, Mesa/Vulkan loader MIT-family. See the upstream
manifests for exact versions and sources.
