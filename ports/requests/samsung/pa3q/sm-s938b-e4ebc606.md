# Rooted mode port request: SM-S938B

> **The full facts did not fit in GitHub's link.** They are in the file `sm-s938b-e4ebc606.md`, which the app saved to Downloads: it is added to this pull request's description ("Paste, drop, or click to add files" under the text). What follows is shortened.

**Rooted mode port request**

Read-only facts about this phone, made by the app; the person who sent this read them before GitHub opened.

| | |
|---|---|
| Phone | SM-S938B (pa3q), samsung |
| SoC | QTI SM8750, platform sun |
| Android | 17 (SDK 37) |
| Kernel | 6.6.127-android15-8-p87b1ce1-abogkiS938BXXSDDZJ1-4k |
| Root | me.weishu.kernelsu samsung-v2.2, su samsung-v2.2:KernelSU, SELinux Enforcing |
| GPU | Adreno830v2, kgsl yes, udmabuf yes |
| Panel | 1440x3120, 120.00001/80/60.000004/48.000004/30.000002/24.000002/10 Hz, density 600 |
| Why | this phone has no port |

**Floors no port can change:** pass. Pointer authentication (PAC): pass (yes); Memory pages of 16 KB or smaller: pass (4096); An address space of 39 bits or more: pass (39 bits); System-call trapping (seccomp): pass (yes); An Adreno GPU through KGSL: pass (kgsl yes, Adreno830v2); Root: pass (this request ran as root).

**Also read (these stop nothing):** Code from shared memory, as the app: yes; /dev/udmabuf: yes.

_Shortened to fit GitHub's link: the thermal zone names became counts per prefix; the service list keeps only the services with a role (composer, audio, bluetooth, wifi, radio); the power supply names became a count, the GPU's file names and the input devices without any of the four events were left out; the thermal zones and the services became counts; only the phone, the engine's check, root, the CPU clusters, the display and the GPU were kept; the packed block is only in the file._
