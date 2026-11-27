<img src="assets/banner.svg" width="100%" alt="Noel, nono44hd. Azubi Fachinformatiker Systemintegration. Homelab, eigene Apps, 3D-Druck und Elektronik." />

Hi, ich bin Noel. Ich mache eine Ausbildung zum Fachinformatiker Systemintegration und baue nebenbei Apps, die ich selbst brauche, und hoste sie in meinem Homelab. Meine zwei Apps heißen **Root** und **Sudo**, weil `sudo` nun mal `root` braucht.

## Projekte

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/nono44hd/Root-Lernapp"><img src="assets/card-root.svg" width="100%" alt="Root: Lern-App für die FISI-Abschlussprüfung, Version 1.5.0" /></a>

Lernplan rückwärts vom Prüfungsdatum, 20 Level pro Thema, Karteikarten, Probe-AP1 und Probe-AP2, Rechner für Subnetze und RAID. Aus Unterlagen macht eine KI Lernpakete.

<sub>Svelte 5 · TypeScript · Fastify · SQLite · PWA</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/nono44hd/Sudo-Kochapp"><img src="assets/card-sudo.svg" width="100%" alt="Sudo: Aus Kochvideos werden Rezepte, Version 0.38.3" /></a>

Link von YouTube, TikTok oder Instagram rein, Rezept raus. Zeigt, was mit dem Vorrat geht, mit Kochmodus, Wochenplan und Einkaufsliste.

<sub>Svelte 5 · Fastify · Python · yt-dlp · Whisper</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/nono44hd/DIY-Lab"><img src="assets/card-diy-lab.svg" width="100%" alt="DIY-Lab: Elektronik, 3D-Druck und Drohnen, 8 Projekte" /></a>

Meine Werkbank: Neptune 4 mit Klipper, Spulen mit NFC-Tags, Eigenbau-Drohne mit ESP32, Roboter, KiCad und FreeCAD.

<sub>ESP32 · Arduino · Klipper · FreeCAD · KiCad</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/nono44hd/Design-Standard"><img src="assets/card-design-standard.svg" width="100%" alt="Design-Standard: Ein Befehl, jeder Rechner sieht gleich aus" /></a>

Ein Skript richtet KDE Plasma 6 auf CachyOS und Kali ein, samt Programmen, Themes und Wallpaper bis ins Boot-Menü. Für Windows 11 gibt es einen eigenen Installer.

<sub>CachyOS · Kali · KDE Plasma 6 · Bash · PowerShell</sub>

</td>
</tr>
</table>

<details>
<summary><b>Screenshots</b></summary>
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
flowchart LR
    DEV["iPhone · iPad · Laptop"]:::grau
    PCS["CachyOS · Kali · Windows"]:::grau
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

    classDef root fill:#0E1116,stroke:#B6F746,stroke-width:2px,color:#E6EDF3
    classDef sudo fill:#0E1116,stroke:#4C8DFF,stroke-width:2px,color:#E6EDF3
    classDef ds fill:#0E1116,stroke:#9D7BFF,stroke-width:2px,color:#E6EDF3
    classDef grau fill:#161B22,stroke:#30363D,color:#E6EDF3
    classDef box fill:#161B22,stroke:#2DD4BF,color:#E6EDF3
    classDef akzent fill:#2DD4BF,stroke:#2DD4BF,color:#0E1116
```

Für die schwere KI-Arbeit legen Root und Sudo einen Auftrag in ihr eigenes Quellen-Repo. Eine Claude-Routine schreibt das Ergebnis zurück, die App holt es ab und prüft es. Jede App darf nur ihr eigenes Postfach, Geheimnisse liegen nur auf der VM.

<details>
<summary><b>Homelab</b></summary>
<br/>

| Baustein | Aufgabe |
|---|---|
| **Proxmox** | VMs und LXC-Container |
| **OPNsense** + Kea DHCP | Firewall, Router, DHCP |
| **TrueNAS** | Storage |
| **Docker-VM** | Root und Sudo hinter Caddy |
| **Colibri & Kolibri** | Lokale LLMs |
| **Twingate** | Zugriff von unterwegs, die Apps sind nur so erreichbar |
| **Pi-hole** | Werbe- und Trackerfilter fürs Heimnetz |
| **Playit.gg** + **AMP** | Spieleserver |

</details>

## Stack

![CachyOS](https://img.shields.io/badge/CachyOS-161B22?style=flat-square&logo=archlinux&logoColor=1793D1)
![Kali](https://img.shields.io/badge/Kali-161B22?style=flat-square&logo=kalilinux&logoColor=557C94)
![Proxmox](https://img.shields.io/badge/Proxmox-161B22?style=flat-square&logo=proxmox&logoColor=E57000)
![OPNsense](https://img.shields.io/badge/OPNsense-161B22?style=flat-square&logo=opnsense&logoColor=D94F00)
![TrueNAS](https://img.shields.io/badge/TrueNAS-161B22?style=flat-square&logo=truenas&logoColor=0095D5)
![Docker](https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED)
![Caddy](https://img.shields.io/badge/Caddy-161B22?style=flat-square&logo=caddy&logoColor=1F88C0)
![TypeScript](https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6)
![Svelte](https://img.shields.io/badge/Svelte-161B22?style=flat-square&logo=svelte&logoColor=FF3E00)
![Node.js](https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs&logoColor=5FA04E)
![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=FFD43B)
![SQLite](https://img.shields.io/badge/SQLite-161B22?style=flat-square&logo=sqlite&logoColor=4FC3F7)
![ESP32](https://img.shields.io/badge/ESP32-161B22?style=flat-square&logo=espressif&logoColor=E7352C)
![Klipper](https://img.shields.io/badge/Klipper-161B22?style=flat-square&logo=klipper&logoColor=B12F36)
![Claude](https://img.shields.io/badge/Claude-161B22?style=flat-square&logo=claude&logoColor=D97757)

## Gerade dran

| | |
|---|---|
| **Ausbildung** | AP2 vorbereiten, die geht vor |
| **Sudo** | Prüfrunde und Freigabe für Version 1.0 |
| **Werkbank** | Neptune 4 auf OpenNept4une, danach die Eigenbau-Drohne |

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=nono44hd&show_icons=true&count_private=true&include_all_commits=true&locale=de&hide_border=true&bg_color=0E1116&title_color=2DD4BF&icon_color=2DD4BF&text_color=E6EDF3&ring_color=2DD4BF" alt="GitHub Stats" />
  <img height="160" src="https://streak-stats.demolab.com?user=nono44hd&locale=de&hide_border=true&background=0E1116&stroke=21262D&ring=2DD4BF&fire=2DD4BF&currStreakNum=E6EDF3&currStreakLabel=2DD4BF&sideNums=E6EDF3&sideLabels=9DA7B3&dates=6E7681" alt="Streak" />
</p>
