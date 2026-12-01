# 2965 / 2965A / 2966A / 2967 / 2968 Option Code Generator

A tiny, offline tool that turns a Marconi / IFR / Aeroflex radio test set's **ESN**
into the 10-digit passcodes that enable its software options — for the
**2965, 2965A, 2966A, 2967 and 2968** family.

## Use it

1. **Double-click [`2966A-CodeGen.html`](2966A-CodeGen.html).** It opens in whatever
   web browser you already have. Works on **macOS, Linux and Windows**. Nothing to
   install, no Python, no internet — one self-contained file.
2. Type the instrument **ESN** — the *“Serial no.”* shown on
   **SET-UP ▸ SOFTWARE OPTIONS ENABLE** (this is the electronically-generated ESN,
   **not** the rear-panel chassis serial). Example: `123456/001`.
3. Press **Generate**. Every option's passcode is listed; *Copy* / *Copy all* put
   them on the clipboard.
4. On the instrument's SOFTWARE OPTIONS ENABLE screen, key in the 10-digit code for
   the option you want.

Codes depend **only** on the ESN, not on the firmware version.

## Options it generates

SSB Testing, PMR, Multi-AMPS, Multi-TACS, NMT-450/900, MPT 1327, GSM, Warping,
DCS 1800, PCS 1900, TETRA (Mobile / Base / Direct / Phase 3.x), and the Main Code.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md) — free for personal, hobby, educational
and research use. Not for commercial use.
