<p align="center">
  <img src=".github/readme/banner.svg" alt="Noel, nono44hd: Azubi Fachinformatiker Systemintegration. Homelab, eigene Apps, 3D-Druck und Elektronik." width="100%">
</p>

<p align="center">
  <b>2 eigene Apps</b> &nbsp;·&nbsp; selbst gehostet &nbsp;·&nbsp; CachyOS mit KDE Plasma &nbsp;·&nbsp; AP2 geht vor
</p>

<p align="center">
  <a href="#projekte"><b>Projekte</b></a> &nbsp;·&nbsp; <a href="#wie-es-zusammenhängt">Zusammenhang</a> &nbsp;·&nbsp; <a href="#homelab">Homelab</a> &nbsp;·&nbsp; <a href="#stack">Stack</a> &nbsp;·&nbsp; <a href="#gerade-dran">Gerade dran</a>
</p>

Hi, ich bin Noel. Ich mache eine Ausbildung zum Fachinformatiker Systemintegration und baue nebenbei Apps, die ich selbst brauche, und hoste sie in meinem Homelab.

> [!NOTE]
> **Root und Sudo sind Geschwister.** Die Lern-App heißt Root, die Rezept-App Sudo, weil `sudo` nun mal `root` braucht. Beide teilen sich Unterbau, Server und Design-Regeln.

## Projekte

| | Projekt | Stand | Worum es geht |
| :---: | --- | --- | --- |
| <img src="https://img.shields.io/badge/-%20-B6F746?style=flat-square" alt="" /> | [**Root**](https://github.com/nono44hd/Root-Lernapp) | ![v1.5.0](https://img.shields.io/badge/v1.5.0-B6F746?style=flat-square) | Lern-App für die FISI-Abschlussprüfung: Lernplan rückwärts vom Prüfungsdatum, 20 Level pro Thema, Probe-AP1 und Probe-AP2 |
| <img src="https://img.shields.io/badge/-%20-4C8DFF?style=flat-square" alt="" /> | [**Sudo**](https://github.com/nono44hd/Sudo-Kochapp) | ![v0.38.3](https://img.shields.io/badge/v0.38.3-4C8DFF?style=flat-square) | Aus Kochvideos werden Rezepte: Link rein, Rezept raus, mit Vorrat, Kochmodus und Wochenplan |
| <img src="https://img.shields.io/badge/-%20-FF9F43?style=flat-square" alt="" /> | [**DIY-Lab**](https://github.com/nono44hd/DIY-Lab) | ![8 Projekte](https://img.shields.io/badge/8_Projekte-FF9F43?style=flat-square) | Werkbank: Neptune 4 mit Klipper, Eigenbau-Drohne mit ESP32, Roboter, KiCad und FreeCAD |
| <img src="https://img.shields.io/badge/-%20-9D7BFF?style=flat-square" alt="" /> | [**Design-Standard**](https://github.com/nono44hd/Design-Standard) | ![Plasma 6](https://img.shields.io/badge/Plasma_6-9D7BFF?style=flat-square) | Ein Befehl, und jeder Rechner sieht aus wie meiner: KDE Plasma 6 auf CachyOS und Kali, Installer für Windows 11 |

<sub>Postfächer der Apps: [Root-Quellen](https://github.com/nono44hd/Root-Quellen) und [Sudo-Quellen](https://github.com/nono44hd/Sudo-Quellen).</sub>

<details>
<summary><b>Screenshots von Root und Sudo</b></summary>
<br/>

<p align="center">
  <img src="assets/root-heute.png" width="23%" alt="Root: Heute" />
  <img src="assets/root-lernen.png" width="23%" alt="Root: Lernen" />
  <img src="assets/root-thema.png" width="23%" alt="Root: Thema" />
  <img src="assets/root-quiz.png" width="23%" alt="Root: Quiz" />
</p>
<p align="center">
  <img src="assets/sudo-rezepte.png" width="23%" alt="Sudo: Rezepte" />
  <img src="assets/sudo-kochen.png" width="23%" alt="Sudo: Ideen" />
  <img src="assets/sudo-rezept.png" width="23%" alt="Sudo: Rezept" />
  <img src="assets/sudo-kochmodus.png" width="23%" alt="Sudo: Kochmodus" />
</p>

</details>

## Wie es zusammenhängt

```mermaid
%%{init: {'theme':'base','themeVariables':{'darkMode':true,'background':'#0C0A12','mainBkg':'#16121F','primaryColor':'#16121F','primaryTextColor':'#F5F1FB','primaryBorderColor':'#2E2643','secondaryColor':'#1F1A2B','tertiaryColor':'#120F1A','lineColor':'#8B80A8','textColor':'#F5F1FB','clusterBkg':'#120F1A','clusterBorder':'#2E2643','titleColor':'#ABA1C0','edgeLabelBackground':'#16121F','fontFamily':'Inter, Segoe UI, Helvetica, Arial, sans-serif','fontSize':'15px'}}}%%
flowchart LR
    DEV(["iPhone · iPad · Laptop"]):::geraet
    PCS(["CachyOS · Kali · Windows"]):::geraet
    DS["Design-Standard"]:::ds

    subgraph LAB["Homelab · Proxmox"]
        CADDY["Caddy"]:::grau
        ROOT["Root"]:::root
        SUDO["Sudo"]:::sudo
        KI["Lokale KI"]:::grau
    end

    subgraph GH["GitHub · Postfächer"]
        RQ["Root-Quellen"]:::box
        SQ["Sudo-Quellen"]:::box
    end

    AI(("Claude-Routine")):::akzent

    DEV -->|Twingate| CADDY
    CADDY --> ROOT
    CADDY --> SUDO
    ROOT -.-> KI
    SUDO -.-> KI
    ROOT <-->|"Unterlagen ⇄ Lernpakete"| RQ
    SUDO <-->|"Videotext ⇄ Rezepte"| SQ
    RQ <--> AI
    SQ <--> AI
    DS -->|install.sh| PCS

    classDef root fill:#16121F,stroke:#B6F746,stroke-width:2px,color:#F5F1FB
    classDef sudo fill:#16121F,stroke:#4C8DFF,stroke-width:2px,color:#F5F1FB
    classDef ds fill:#16121F,stroke:#9D7BFF,stroke-width:2px,color:#F5F1FB
    classDef grau fill:#16121F,stroke:#2E2643,color:#F5F1FB
    classDef box fill:#1F1A2B,stroke:#2DD4BF,color:#F5F1FB
    classDef akzent fill:#2DD4BF,stroke:#2DD4BF,color:#0C0A12
    classDef geraet fill:#0C0A12,stroke:#F5C451,color:#F5F1FB
    style LAB fill:#120F1A,stroke:#2E2643,color:#ABA1C0
    style GH fill:#120F1A,stroke:#2E2643,color:#ABA1C0
```

Für die schwere KI-Arbeit legen Root und Sudo einen Auftrag in ihr eigenes Quellen-Repo. Eine Claude-Routine schreibt das Ergebnis zurück, die App holt es ab und prüft es.

| Regel | Warum |
| --- | --- |
| **Ein Token pro App** | Jede App darf nur ihr eigenes Postfach-Repo, die Routine auch |
| **Ein Konto zur Zeit** | Eine Quelle kann so keine fremden Daten abgreifen |
| **Quellen sind Daten** | Übernommen wird nur, was das Format erfüllt |
| **Geheimnisse nur auf der VM** | In der `.env`, nie im Repo |

## Homelab

| Baustein | Aufgabe |
| --- | --- |
| **Proxmox** | VMs und LXC-Container |
| **OPNsense** + Kea DHCP | Firewall, Router, DHCP |
| **TrueNAS** | Storage |
| **Docker-VM** | Root und Sudo hinter Caddy, read-only und mit Healthcheck |
| **Colibri & Kolibri** | Lokale LLMs |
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
| **Sudo** | Prüfrunde und Freigabe für Version 1.0 |
| **Werkbank** | Neptune 4 auf OpenNept4une, danach die Eigenbau-Drohne |


<p align="center"><sub>nono44hd · Azubi FISI · gebaut auf CachyOS</sub></p>
