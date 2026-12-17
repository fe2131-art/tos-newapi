# newapi for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for newapi v1.0.0-rc.53,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/QuantumNous/new-api
Help / documentation: https://github.com/QuantumNous/new-api
Source repository: https://github.com/fe2131-art/tos-newapi
Publisher: fe2131-art

## Package contents

The submitted package (`newapi-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `newapi-fe2131art.lang`, `newapi-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-newapi#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-newapi (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default (no channel configured) the New API server contacts no external service except that the admin console checks GitHub for a new release (https://api.github.com/repos/QuantumNous/new-api/releases, no data is sent, only when an administrator opens the console while online); there is no telemetry or analytics. The web console is served from the image itself (embedded frontend, bundled fonts) and loads no external assets when a page renders. When you add a channel, the server relays your prompts and completions to the upstream LLM provider you chose for that channel (for example OpenAI, Anthropic or Google Gemini, at that provider's API endpoint) using the API key you entered for the channel; the provider and its region are yours to choose, and with no channel configured nothing is sent anywhere. The task-plugin marketplace is fetched from https://www.newapi.ai only when an administrator opens it, and the Codex client version is fetched from https://api.github.com/repos/openai/codex/releases/latest only when a Codex channel is configured. OAuth sign-in (GitHub, Discord, LinuxDo, Telegram or custom OIDC) contacts the provider you configure only if you enable it; it is off by default. Umami and Google Analytics are injected only if you set UMAMI_WEBSITE_ID or GOOGLE_ANALYTICS_ID, which this package does not set. Authentication is required: complete the setup wizard on first visit to create the administrator account; there is no preset password and no account is packaged. A random session secret is generated on first start and saved in the app data folder. CORS allows any origin and there is no referer or host check, so keep port 19464 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the New API project (QuantumNous, formerly Calcium-Ion).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default (no channel configured) the New API server contacts no external service except that the admin console checks GitHub for a new release (https://api.github.com/repos/QuantumNous/new-api/releases, no data is sent, only when an administrator opens the console while online); there is no telemetry or analytics. The web console is served from the image itself (embedded frontend, bundled fonts) and loads no external assets when a page renders. When you add a channel, the server relays your prompts and completions to the upstream LLM provider you chose for that channel (for example OpenAI, Anthropic or Google Gemini, at that provider's API endpoint) using the API key you entered for the channel; the provider and its region are yours to choose, and with no channel configured nothing is sent anywhere. The task-plugin marketplace is fetched from https://www.newapi.ai only when an administrator opens it, and the Codex client version is fetched from https://api.github.com/repos/openai/codex/releases/latest only when a Codex channel is configured. OAuth sign-in (GitHub, Discord, LinuxDo, Telegram or custom OIDC) contacts the provider you configure only if you enable it; it is off by default. Umami and Google Analytics are injected only if you set UMAMI_WEBSITE_ID or GOOGLE_ANALYTICS_ID, which this package does not set. Authentication is required: complete the setup wizard on first visit to create the administrator account; there is no preset password and no account is packaged. A random session secret is generated on first start and saved in the app data folder. CORS allows any origin and there is no referer or host check, so keep port 19464 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the New API project (QuantumNous, formerly Calcium-Ion).
