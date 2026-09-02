# 🚀 OrbitalStrike

Bring tactical, high-velocity sci-fi destruction to your Minecraft server! **OrbitalStrike** is a lightweight, high-performance administrative and sandbox utility weapon plugin built seamlessly for modern Paper and Spigot networks. 

Fire a pinpoint kinetic targeting laser from orbit that punches directly into your target before dropping a lethal, highly explosive payload!

---

## ⚡ Key Features

* **Instant Target Alignment:** Seamlessly tracks your crosshair orientation up to 100 blocks away.
* **The "Stab Shot" Sequence:** Generates a blinding, high-velocity orange particle pillar that punches straight down from the atmosphere to drill the target location.
* **Nuke Payload Deployment:** Spawns a tight cluster of primed TNT items that detonate near-instantaneously on point-of-impact.
* **Automated Config Delivery:** Generates a custom configuration directory automatically on your host environment upon initialization.
* **Live Configuration Updates:** Change your blast variables on the fly and update your active server profile with a hot-reload framework—no restarts required!

---

## 🛠️ Commands & Permissions

### Commands
* `/strike` - Calibrates and triggers a precision orbital strike directly at your crosshair target.
* `/strike reload` - Reinitializes and hot-reloads the active `config.yml` property variables.

### Permissions
* `orbitalstrike.use` - Grants authorization to lock targets and initialize orbital strikes (Defaults to Server OP).
* `orbitalstrike.reload` - Grants authorization to execute dynamic property updates live in-game (Defaults to Server OP).

---

## ⚙️ Configuration Properties (`config.yml`)

Fine-tune the plugin profile directly out of your generated data directory:

* `laser-color`: Customize the primary tracking beam (Options: RED, BLUE, AQUA, GREEN, ORANGE, YELLOW, PURPLE).
* `stab-shot-color`: Customize the high-velocity kinetic strike column color rendering.
* `tnt-amount`: Alter the explosive count dropped per salvo (Default: 6).
* `tnt-fuse-ticks`: Speed up or delay the impact pop to match your gameplay pacing.
