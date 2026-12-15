# Homelab dual-boot 🖥️

> Un PC Windows / Kali Linux que je peux allumer, démarrer sur l'OS de mon choix et utiliser à distance, depuis n'importe où.

## Pourquoi

Je voulais accéder à mon PC fixe (et à sa puissance) depuis mon portable ou mon téléphone, sans le laisser allumé en permanence, et pouvoir choisir à distance entre Windows et Kali Linux.

## Architecture

```
Appareil distant (ordi portable / iPhone)
   │
   ├─ 1. Paquet WoL (UDP 9) ──> IP publique de la box ── NAT/PAT ──> PC fixe
   │
   └─ 2. VPN Tailscale ──────────────────────────────────────────> PC fixe
                                                                     │
                                              GRUB : Kali (défaut) / Windows
                                                                     │
                                         Sunshine (hôte) → Moonlight (client)
```

## Ce que fait chaque brique

| Brique | Rôle |
|---|---|
| **Tailscale** | Réseau privé (VPN maillé WireGuard) pour joindre mes machines de l'extérieur sans exposer les services de bureau à distance sur Internet. |
| **Wake-on-LAN** | Allume le PC à distance en lui envoyant un « paquet magique » (UDP port 9) via une règle NAT/PAT sur la box. |
| **GRUB (`grub-reboot`)** | Gère le démarrage par défaut sur Kali Linux et permet de basculer ponctuellement sur Windows en une commande. |
| **systemd & LightDM** | Ouvre la session Linux automatiquement au boot et lance Sunshine en arrière-plan. |
| **Sunshine / Moonlight** | Bureau à distance à faible latence (streaming de l'écran, du clavier et de la souris sur PC et iOS). |

## Déroulé

1. Depuis mon appareil distant (PC portable ou iPhone), j'envoie un paquet magique **Wake-on-LAN** vers l'IP publique de ma box (redirigé en UDP sur le port 9 vers l'IP locale fixe du PC).
2. Je me connecte à mon réseau privé **Tailscale**.
3. Le PC démarre par défaut sur **Kali Linux** : LightDM ouvre la session automatiquement et `systemd` lance **Sunshine** en arrière-plan.
4. Je prends la main via **Moonlight**. Si j'ai besoin de **Windows**, j'exécute mon alias `winboot` (`sudo grub-reboot "Windows Boot Manager..." && sudo reboot`) : le PC redémarre directement sur Windows, où Sunshine prend le relais. Un simple redémarrage depuis Windows ramène automatiquement sur Kali.

## Configuration

Les fichiers utiles :

- `config/sunshine.service` : unité `systemd` utilisateur (`WantedBy=default.target`, `Environment=DISPLAY=:0`) qui lance Sunshine au démarrage.
- `config/sunshine.conf` : désactivation du system tray (`system_tray = disabled`) pour éviter le crash de l'AppImage sous XFCE.
- `config/50-autologin.conf` : drop-in LightDM (`/etc/lightdm/lightdm.conf.d/`) pour l'ouverture de session automatique.
- `config/60-sunshine.rules` : règle `udev` donnant accès à `/dev/uinput` (groupe `input`) pour le contrôle clavier/souris à distance.
- `config/grub` : extrait de `/etc/default/grub` (`GRUB_DEFAULT=saved`, `GRUB_DISABLE_OS_PROBER=false`).
- `config/zshrc-alias` : alias `winboot` pour basculer vers Windows en une commande.

## Sécurité
- **Exposition minimale** : seul le port UDP 9 (Wake-on-LAN) est redirigé sur la box ; un paquet magique permet uniquement de démarrer la machine, sans exposer aucun service.
- **Accès chiffré de bout en bout** : le bureau à distance passe exclusivement par le tunnel VPN **Tailscale (WireGuard)** et n'est jamais exposé directement sur Internet.
- **Authentification Sunshine / Moonlight** : chaque client Moonlight doit être explicitement autorisé via un **appairage par code PIN** (certificat), et l'interface d'administration Web UI (`https://localhost:47990`) est protégée par identifiant/mot de passe et limitée à l'accès local.

## Difficultés rencontrées

- **Wake-on-LAN désactivé à l'arrêt sous Linux** : même avec le BIOS (APM / PCI-E) et Windows bien configurés, éteindre le PC depuis Kali coupait le WoL sur la carte réseau. Résolu en rendant le WoL persistant via NetworkManager (`nmcli ... 802-3-ethernet.wake-on-lan magic`) et vérifié avec `ethtool`.
- **Lancement de Sunshine au démarrage (Kali / XFCE)** : `graphical-session.target` ne se déclenchait pas au boot et l'AppImage crashait (exit code 134) à l'initialisation du system tray. Résolu en passant l'unité `systemd` sur `default.target` avec `DISPLAY=:0`, en désactivant le tray dans `sunshine.conf`, et en ajoutant un drop-in LightDM pour l'auto-login.
- **Clavier/souris bloqués et trousseau de clés** : à la première connexion sans écran, Moonlight affichait le bureau mais bloquait les entrées (`Permission denied` sur `/dev/uinput`) et le trousseau de connexion demandait un mot de passe. Résolu via une règle `udev` dédiée + ajout au groupe `input`, et ajustement du trousseau de connexion.
- **Détection de Windows dans GRUB** : `os-prober` étant désactivé par défaut sur Kali, l'entrée Windows n'était pas générée. Résolu en activant `GRUB_DISABLE_OS_PROBER=false` et `GRUB_DEFAULT=saved`.

## Ce que j'ai appris

Réseau (VPN maillé, NAT/PAT, Wake-on-LAN), administration Linux (`systemd`, `udev`, `LightDM`, `NetworkManager`, `GRUB`), et automatisation d'une chaîne complète de bout en bout sur deux systèmes différents.

## Stack

Linux (Kali / XFCE) · Windows · Tailscale · Wake-on-LAN · systemd · udev · GRUB · Sunshine / Moonlight
