# SecurityX Guard Plugin

Public **releases-only** mirror for **Guard SecurityX** anti-VPN plugin. Source repo remains private; this repo contains release JARs, release notes and documentation — no source code.

## Presentation

**Guard SecurityX** checks players at join and blocks VPN, proxy, Tor and known abusive IP connections on Minecraft networks. It protects **Spigot / Paper**, **Velocity**, and **BungeeCord** servers. It is an anti-VPN access gate, **not an anticheat**.

Releases contain one JAR per platform:
- `GuardSecurityX-plugin-X.Y.Z-spigot.jar`
- `GuardSecurityX-plugin-X.Y.Z-velocity.jar`
- `GuardSecurityX-plugin-X.Y.Z-bungee.jar`

## Requirements

- Supported Minecraft server/proxy platform.
- Java **8+** for Spigot/Paper and BungeeCord; Java **17+** for Velocity.
- **SecurityX Guard license key** `GX-XXXX-XXXX-XXXX`.

**License key:** obtain your license code at **[guard.securityx.sbs](https://guard.securityx.sbs)**. Keep it private; never commit a real key. Check your Guard account and license status on the website. One license binds one server according to your Guard plan.

## Basic setup

1. Download the JAR for your platform from **Releases**.
2. Place it in `plugins/`.
3. Restart once to generate `config.yml`.
4. Set:

```yaml
license: "GX-XXXX-XXXX-XXXX"
```

- `failOpen`: allow joins if Guard cannot be reached (`false` = fail closed).
- `checkIps`: VPN/proxy/Tor/abuse + optional categories and cache.
- `whitelistBypass`: permission `securityx.bypass`, user list, `whitelistIps`.
- `messages.language`: `en`, `es`, `fr`, `jp`, `zh`, `pt`, `de`, `ro`, custom.
- `messages/<code>.yml`: `prefix`, `kick-lines`, `kick`, commands.

Staff commands require `securityx.admin`; players bypassing checks require `securityx.bypass`.

## Links

- Guard SecurityX / license: **https://guard.securityx.sbs**
- Latest release: **https://github.com/ub01root/securityxguard-plugin-releases/releases/latest**