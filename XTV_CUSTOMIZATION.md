# XTV customization notes

This source tree is a branded derivative of AntiGem 2.0.9.

Changes made in this customization:
- Launcher/application display name changed to **XTV**.
- Launcher icon replaced with the XTV logo.
- Automatic startup app-update checks and startup mandatory-update prompts disabled. The app no longer blocks launch because a newer release is available.
- The existing manual update controls in Settings are retained; users can choose whether to update.

The original package namespace/application ID is intentionally retained (`ai.antigem`) to avoid breaking internal Termux integration, permissions, and shared-user components. Change it only as a separate, carefully tested migration.

This project retains its upstream GPLv3 license and notices. If you distribute this modified build, comply with GPLv3, including providing the corresponding source to recipients and preserving required notices.
