# MarcheMerveille — build iOS

This repository is prepared to export the Unity project to an iOS/Xcode project using GitHub Actions.

## 1. Add the Unity source

Upload `MarcheMerveille-Android-Unity-Source.zip` to the root of this repository (use **Add file → Upload files**).

## 2. Add the Unity license

In GitHub, open **Settings → Secrets and variables → Actions → New repository secret**.

Create a secret named `UNITY_LICENSE` containing the contents of your Unity license file. The project uses Unity **2022.3.62f1**.

## 3. Run the build

Open **Actions → Build MarcheMerveille for iOS → Run workflow**. The first run may also start automatically after the ZIP is uploaded.

When successful, download the `MarcheMerveille-iOS-Xcode` artifact. This is an Xcode project export, not yet a signed IPA.

## 4. IPA signing

To produce an installable IPA, the Xcode project must be signed with an Apple distribution certificate and provisioning profile. Those signing credentials are not included in this repository. Do not commit certificates, private keys, provisioning profiles, or passwords to source control.
