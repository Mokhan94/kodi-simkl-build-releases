# Install Kodi Simkl Build

These steps are for a fresh **Kodi 21 (Omega)** installation and can be completed with a TV remote. If you already use Kodi, back up your profile first. The build applies its own skin and home-screen layout.

## 1. Add the installer source

1. Open Kodi and select the **Settings** gear.
2. Go to **File manager → Add source**.
3. Select **`<None>`** and enter [https://mokhan94.github.io/kodi-simkl/](https://mokhan94.github.io/kodi-simkl/).
4. Name the source **Kodi Simkl** and select **OK**.

## 2. Install Build Setup

1. Go to **Settings → System → Add-ons**, turn on **Unknown sources**, and confirm the prompt.
2. Return to **Settings → Add-ons → Install from zip file**.
3. Select **Kodi Simkl**, then choose the listed **`mokhan-build-installer-*.zip`**.
4. Wait for Kodi to confirm that **Build Setup** was installed.

## 3. Install the full build

1. From Kodi’s home screen, go to **Add-ons → Program add-ons → Build Setup**.
2. Select **Install Build** and confirm the download.
3. Wait for installation to finish and restart Kodi when prompted.
4. After Kodi reopens, give Build Setup time to enable the add-ons and apply the Arctic Horizon 2 skin.

## 4. Connect your accounts

- **Simkl** — Open **Setup → Connect Simkl → TMDb Helper** and follow the on-screen instructions. This powers your movie and TV progress lists.
- **Real-Debrid or Premiumize** — Open **Setup → Connect Debrid Account → Prism**, select your service, and follow the device authorization instructions. After upgrading from a Seren-based build, authorize your debrid account again in Prism.
- **Prism providers** — The build includes a4kScrapers. Prism discovers it on startup. Open **Prism → Tools → Provider Manager** to check its status.
- **Anime** — Install **Otaku Testing** from Build Setup if you want to use the Anime tab. Otaku has its own Simkl and debrid sign-in options in Build Setup.

For future releases, open **Build Setup → Check for updates**. Use the small installer ZIP with Kodi’s **Install from zip file** menu. Build Setup handles downloading and applying the full build. [Latest release notes](https://github.com/Mokhan94/kodi-simkl-build-releases/releases/latest)
