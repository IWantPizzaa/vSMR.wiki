# Installing and updating

The `vSMR.dll` file and the `vSMR_Data` folder belong together, so always install or update both at the same time.

> [!IMPORTANT]
> **Beta 5 must be updated manually.**
>
> Although you may see update options inside vSMR, this version cannot securely install future updates automatically.
>
> When a newer version is released, follow its installation instructions and replace Beta 5 manually. Do not try to bypass the update verification.

## Requirements

Before installing vSMR, make sure you have:

- **EuroScope 3.2.3.2 or 3.2.9**
- [Microsoft Visual C++ 2015–2022 Redistributable (x86)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
- [Microsoft Edge WebView2 Evergreen Runtime (x86)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section)
- The complete `vSMR-2.0.0-beta.5.zip` package

## Installing vSMR

1. **Close EuroScope completely.**


2. **Back up your current vSMR installation** if you already have one.

   At minimum, keep a copy of:
   - `vSMR.dll`
   - the complete `vSMR_Data` folder
   - any custom Profiles or AVISO files
   - important EuroScope ASR files
   - any custom alias file you use for PDC

3. **Download Beta 5** from the official [vSMR Beta 5 release](https://github.com/IWantPizzaa/vSMR/releases/tag/2.0.0-beta.5).

   Download **`vSMR-2.0.0-beta.5.zip`**.

   > [!WARNING]
   > Do not download GitHub's automatically generated **Source code** ZIP. It does not contain the complete ready-to-use vSMR package.

4. **Extract the ZIP into your EuroScope plug-in directory.**

   Keep `vSMR.dll` and the complete `vSMR_Data` folder together.

## Checking that everything works

1. Start EuroScope.

2. Open **Other Settings → Plug-ins** and load `vSMR.dll`.

3. Create or open an **SMR radar display**.


4. Enter `.smr` to open the **Control Center**.

That's it, vSMR is installed.
