# Changelog

## [v1.5.0 — Smart Director V4](https://gamebanana.com/updates/486990)

- The optional Smart Director now uses V4 for attack and defense decisions. It skips certain actions, including Sparking Boost and transformation attempts, when either fighter is at zero HP.
- Core and Director are separate ZIPs. The three Core game files are unchanged from v1.4.5. Existing Core users can keep them.
- To upgrade the Director, replace both the `.asi` and `.ini`. The new default is `model=4`. [Installation and rollback](docs/INSTALL.md).

## v1.4.5
- **Smart Assist Upgrade:** The optional `UltimateAI_Director.asi` now checks live distance, equipped skill ranges, and active capsules to help the CPU pick smarter combos, blasts, throws, and defense on the fly.
- **Transformation Mod Compatibility:** Added `allow_transforms=1` to `UltimateAI_Director.ini`. Set `allow_transforms=0` to turn off the Director's help with transformations and fusions. This does not undo Core changes.
- **Clearer Setup & Docs:** Added Unverum + Manual Install instructions, CPU Strategy breakdown, and a full `UltimateAI_Director.ini` settings guide.

---

## v1.4.0
- Initial public release: full CPU combat overhaul (Sonic Sway, Super Counter, Z-Counter vanish battles, step-in rush extensions, Chase Change, Dragon Homing, natural transformations & fusions, all 15 CPU styles upgraded).
- Added optional `UltimateAI_Director.asi` with Better Combat NEO support, range checks to reduce whiffed Ultimates, vanish-loop limits, and cleaner combo finishes.
