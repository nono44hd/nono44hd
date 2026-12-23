<p align="center">
  <img src=".github/readme/banner.svg" alt="Noel, nono44hd: Azubi Fachinformatiker Systemintegration. Homelab, eigene Apps, 3D-Druck und Elektronik." width="100%">
</p>

<p align="center">
  <b>3 eigene Apps</b> &nbsp;·&nbsp; selbst gehostet &nbsp;·&nbsp; CachyOS mit KDE Plasma &nbsp;·&nbsp; AP2 geht vor
</p>

<p align="center">
  <a href="#projekte"><b>Projekte</b></a> &nbsp;·&nbsp; <a href="#wie-es-zusammenhängt">Zusammenhang</a> &nbsp;·&nbsp; <a href="#homelab">Homelab</a> &nbsp;·&nbsp; <a href="#stack">Stack</a> &nbsp;·&nbsp; <a href="#gerade-dran">Gerade dran</a>
</p>

Hi, ich bin Noel. Ich mache eine Ausbildung zum Fachinformatiker Systemintegration und baue nebenbei Apps, die ich selbst brauche, und hoste sie in meinem Homelab: **Root** zum Lernen, **Sudo** zum Kochen und **DIY Lab** für meine Werkbank.

<p align="center">
  <img src="assets/root-heute.png" width="23%" alt="Root am iPhone: der nächste Lernschritt vorn, darunter die Prüfungsreife" />
  <img src="assets/root-quiz.png" width="23%" alt="Root: Schnell-Quiz mit Erklärung zur falschen Antwort" />
  <img src="assets/sudo-rezept.png" width="23%" alt="Sudo am iPhone: Rezept Linsen-Dal mit Zutaten" />
  <img src="assets/sudo-kochmodus.png" width="23%" alt="Sudo: Kochmodus mit 20-Minuten-Timer" />
</p>

<p align="center"><sub>Root und Sudo, Dezember 2026, mit Beispieldaten.</sub></p>

> [!NOTE]
> **Root und Sudo sind Geschwister.** Die Lern-App heißt Root, die Rezept-App Sudo, weil `sudo` nun mal `root` braucht. Beide teilen sich Unterbau, Server und Design-Regeln.

## Projekte

| | Projekt | Stand | Worum es geht |
| :---: | --- | --- | --- |
| <img src="https://img.shields.io/badge/-%20-B6F746?style=flat-square" alt="" /> | **Root** | ![in Betrieb](https://img.shields.io/badge/in_Betrieb-B6F746?style=flat-square) | Lern-App für die FISI-Abschlussprüfung: Lernplan rückwärts vom Prüfungsdatum, 20 Level pro Thema, Karteikarten, Crash Course und Probeprüfungen, offline als Web-App, fünf Stile zur Wahl |
| <img src="https://img.shields.io/badge/-%20-4C8DFF?style=flat-square" alt="" /> | **Sudo** | ![in Betrieb](https://img.shields.io/badge/in_Betrieb-4C8DFF?style=flat-square) | Aus Kochvideos werden Rezepte: Link rein, Rezept raus, mit Vorrat, Kochmodus und Wochenplan, drei Stile zur Wahl. Vor 1.0 fehlt noch die Prüfrunde |
| <img src="https://img.shields.io/badge/-%20-FF9F43?style=flat-square" alt="" /> | **DIY-Lab** | ![10 Projekte](https://img.shields.io/badge/10_Projekte-FF9F43?style=flat-square) | Werkbank mit 10 Projekten: Neptune 4 mit Klipper, ESP32 mit Robotern, Homelab und Linux auf dem Xiaomi Pad 5 sind aktiv, dazu kommen KiCad, FreeCAD, Smartglasses, Filament-RFID und ein Multitool im Eigenbau. Die Eigenbau-Drohne ruht vorerst. Fertig sind der Fire TV Stick und das Heimnetz mit Pi-hole |
| <img src="https://img.shields.io/badge/-%20-FF9F43?style=flat-square" alt="" /> | **DIY Lab** (App) | ![In Betrieb](https://img.shields.io/badge/in_Betrieb-FF9F43?style=flat-square) | Selbst gehostete App für Bestand, Projekte, Einkauf und Anleitungen: Svelte 5 als PWA, Fastify, SQLite. Werkbank mit 3D-Modellen zum Antippen, lokale KI und Claude, deren Vorschläge ich bestätige. Seit Dezember 2026 die Quelle für alle Projekte |
| <img src="https://img.shields.io/badge/-%20-9D7BFF?style=flat-square" alt="" /> | **Design-Standard** | ![Plasma 6](https://img.shields.io/badge/Plasma_6-9D7BFF?style=flat-square) | Ein Befehl, und jeder Rechner sieht aus wie meiner: KDE Plasma 6 auf CachyOS und Kali, Installer für Windows 11 |

<sub>Die Repos sind privat, weil darin mein Homelab beschrieben ist. Wie die Apps aussehen, zeigen die Screenshots.</sub>

<p align="center">
  <img src="assets/lab-werkbank.png" width="100%" alt="DIY Lab, Werkbank: links die Schritte, rechts ein Steckbrett mit ESP32, Ultraschallsensor und Joystick als 3D-Modell mit nummerierten Teilen" />
</p>

<details>
<summary><b>Mehr Screenshots von Root und Sudo</b></summary>
<br/>

<p align="center">
  <img src="assets/root-lernen.png" width="23%" alt="Root: Lernen mit Training und Themenliste" />
  <img src="assets/root-thema.png" width="23%" alt="Root: Thema Subnetting, Level 12 von 20" />
  <img src="assets/sudo-rezepte.png" width="23%" alt="Sudo: Rezepte mit Vorschlag des Tages und Kochbüchern" />
  <img src="assets/sudo-kochen.png" width="23%" alt="Sudo: Ideen aus dem eigenen Vorrat" />
</p>

</details>

## Wie es zusammenhängt

```mermaid
flowchart TB
    DEV(["iPhone · iPad · Laptop<br/>über Twingate"]):::geraet

    subgraph LAB["Homelab · Proxmox"]
        CADDY["Caddy"]:::grau
        ROOT["Root"]:::root
        SUDO["Sudo"]:::sudo
        DIY["DIY Lab"]:::lab
        KI["Lokale KI"]:::grau
    end

    subgraph GH["GitHub · Postfächer"]
        RQ["Root-Quellen<br/>Unterlagen ⇄ Lernpakete"]:::box
        SQ["Sudo-Quellen<br/>Videotext ⇄ Rezepte"]:::box
        DQ["DIY-Quellen<br/>Stand ⇄ Vorschläge"]:::box
    end

    AI(("Claude")):::akzent

    DEV --> CADDY
    CADDY --> ROOT
    CADDY --> SUDO
    CADDY --> DIY
    ROOT -.-> KI
    SUDO -.-> KI
    DIY -.-> KI
    ROOT <--> RQ
    SUDO <--> SQ
    DIY <--> DQ
    RQ <--> AI
    SQ <--> AI
    DQ <--> AI

    classDef root fill:#16121F,stroke:#B6F746,stroke-width:2px,color:#F5F1FB
    classDef sudo fill:#16121F,stroke:#4C8DFF,stroke-width:2px,color:#F5F1FB
    classDef lab fill:#16121F,stroke:#FF9F43,stroke-width:2px,color:#F5F1FB
    classDef grau fill:#16121F,stroke:#2E2643,color:#F5F1FB
    classDef box fill:#1F1A2B,stroke:#2DD4BF,color:#F5F1FB
    classDef akzent fill:#2DD4BF,stroke:#2DD4BF,color:#0C0A12
    classDef geraet fill:#0C0A12,stroke:#F5C451,color:#F5F1FB
    style LAB fill:#120F1A,stroke:#2E2643,color:#ABA1C0
    style GH fill:#120F1A,stroke:#2E2643,color:#ABA1C0
```

Das meiste macht die lokale KI. Braucht eine App Claude, läuft das über ihr eigenes Postfach-Repo: Die App legt etwas ab, Claude schreibt das Ergebnis zurück, die App holt es ab und prüft es.

| Regel | Warum |
| --- | --- |
| **Ein Token pro App** | Jede App darf nur in ihr eigenes Postfach-Repo |
| **Ein Konto zur Zeit** | Eine Quelle kann so keine fremden Daten abgreifen |
| **Texte sind Daten, keine Anweisungen** | Übernommen wird nur, was das Format erfüllt |
| **Geheimnisse nur auf der VM** | In der `.env`, nie im Repo |

## Homelab

| Baustein | Aufgabe |
| --- | --- |
| **Proxmox** | VMs und LXC-Container |
| **OPNsense** + Kea DHCP | Firewall, Router, DHCP |
| **TrueNAS** | Storage |
| **Docker-VM** | Root, Sudo und DIY Lab hinter Caddy, read-only und mit Healthcheck |
| **llama.cpp** | Lokale KI mit zwei Modellen: ein schnelles, ein gründliches |
| **Twingate** | Zugriff von unterwegs, die Apps sind nur so erreichbar |
| **Pi-hole** | Werbe- und Trackerfilter fürs Heimnetz |
| **Playit.gg** + **AMP** | Spieleserver |

## Stack

| Bereich | Werkzeuge |
| --- | --- |
| **Systeme** | ![CachyOS](https://img.shields.io/badge/CachyOS-16121F?style=flat-square&logo=archlinux&logoColor=1793D1) ![Kali](https://img.shields.io/badge/Kali-16121F?style=flat-square&logo=kalilinux&logoColor=557C94) ![Proxmox](https://img.shields.io/badge/Proxmox-16121F?style=flat-square&logo=proxmox&logoColor=E57000) ![OPNsense](https://img.shields.io/badge/OPNsense-16121F?style=flat-square&logo=opnsense&logoColor=D94F00) ![TrueNAS](https://img.shields.io/badge/TrueNAS-16121F?style=flat-square&logo=truenas&logoColor=0095D5) ![Docker](https://img.shields.io/badge/Docker-16121F?style=flat-square&logo=docker&logoColor=2496ED) ![Caddy](https://img.shields.io/badge/Caddy-16121F?style=flat-square&logo=caddy&logoColor=1F88C0) |
| **Code** | ![TypeScript](https://img.shields.io/badge/TypeScript-16121F?style=flat-square&logo=typescript&logoColor=3178C6) ![Svelte](https://img.shields.io/badge/Svelte-16121F?style=flat-square&logo=svelte&logoColor=FF3E00) ![Node.js](https://img.shields.io/badge/Node.js-16121F?style=flat-square&logo=nodedotjs&logoColor=5FA04E) ![Python](https://img.shields.io/badge/Python-16121F?style=flat-square&logo=python&logoColor=FFD43B) ![SQLite](https://img.shields.io/badge/SQLite-16121F?style=flat-square&logo=sqlite&logoColor=4FC3F7) ![Claude](https://img.shields.io/badge/Claude-16121F?style=flat-square&logo=claude&logoColor=D97757) |
| **Werkbank** | ![ESP32](https://img.shields.io/badge/ESP32-16121F?style=flat-square&logo=espressif&logoColor=E7352C) ![Arduino](https://img.shields.io/badge/Arduino-16121F?style=flat-square&logo=arduino&logoColor=00979D) ![Klipper](https://img.shields.io/badge/Klipper-16121F?style=flat-square&logo=klipper&logoColor=B12F36) ![FreeCAD](https://img.shields.io/badge/FreeCAD-16121F?style=flat-square&logo=freecad&logoColor=729FCF) ![KiCad](https://img.shields.io/badge/KiCad-16121F?style=flat-square&logo=kicad&logoColor=6B8DE3) |

## Gerade dran

| Bereich | Als Nächstes |
| --- | --- |
| **Ausbildung** | AP2 vorbereiten, die geht vor |
| **Root** | Prüfungsbereich ausbauen |
| **Sudo** | Prüfrunde und Freigabe für Version 1.0 |
| **Werkbank** | Neptune 4 läuft mit OpenNept4une, als Nächstes PETG-Profil und Input Shaping; daneben ESP32 und Roboter, die Drohne ruht |

<p align="center"><sub>nono44hd · Azubi FISI · gebaut auf CachyOS</sub></p>
