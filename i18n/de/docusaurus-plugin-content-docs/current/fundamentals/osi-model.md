---
title: "OSI-Modell"
description: "Das 7-Schichten-OSI-Referenzmodell: ein Überblick über die Aufgaben, Zuständigkeiten und gängigen Protokolle der einzelnen Schichten."
keywords:
    - OSI-Modell
    - OSI-Schicht
    - Bitübertragungsschicht
    - Sicherungsschicht
    - Vermittlungsschicht
    - Transportschicht
    - Sitzungsschicht
    - Darstellungsschicht
    - Anwendungsschicht
    - Netzwerktechnik
tags:
    - ap2
---

# OSI-Modell

## Überblick

Das OSI-Modell (Open Systems Interconnection) ist ein konzeptionelles Framework, das die Kommunikation zwischen verschiedenen Netzwerksystemen standardisiert. Es unterteilt die Kommunikation in **7 Schichten**, von denen jede eine bestimmte Funktion hat. Das Modell ist herstellerunabhängig und dient als Referenz, um zu verstehen, wie Protokolle miteinander interagieren.

## Die 7 Schichten

| #   | Name                   | Hauptverantwortlichkeit                                  | Protokolle und Standards                          |
| --- | ---------------------- | -------------------------------------------------------- | ------------------------------------------------- |
| 7   | Anwendungsschicht      | Benutzernahe Protokolle und Dienste                      | HTTP, HTTPS, DNS, DHCP, FTP, SMTP, SSH            |
| 6   | Darstellungsschicht    | Datenformatierung, Kodierung, Verschlüsselung            | TLS/SSL, JSON, XML, JPEG, MPEG                    |
| 5   | Sitzungsschicht        | Sitzungsverwaltung zwischen Anwendungen                  | NetBIOS, RPC                                      |
| 4   | Transportschicht       | Ende-zu-Ende-Übermittlung zwischen Prozessen             | TCP, UDP                                          |
| 3   | Vermittlungsschicht    | Logische Adressierung und Routing                        | IPv4, IPv6, ICMP, IPsec                           |
| 2   | Sicherungsschicht      | Übertragung von Frames innerhalb eines lokalen Netzwerks | Ethernet (802.3), WLAN (802.11), ARP              |
| 1   | Bitübertragungsschicht | Übertragung roher Bits über ein Medium                   | Ethernet (Kupfer, Glasfaser), DSL, Bluetooth-Funk |

## Die Schichten im Detail

### Schicht 1 – Bitübertragung

Überträgt rohe **Bits** über ein physisches Medium (Kabel, Funk, Glasfaser). Definiert Spannungspegel, Pinbelegungen und Bittaktung. Es gibt kein Adressierungskonzept.

**Geräte:** Hubs, Repeater

### Schicht 2 – Sicherung

Verpackt Bits in **Frames** und übernimmt die Zustellung innerhalb eines einzelnen Netzwerksegments über **MAC-Adressen** und erkennt Übertragungsfehler per CRC.

**Unterschichten:** LLC (Logical Link Control) und MAC (Media Access Control)

**Geräte:** Switches

### Schicht 3 – Vermittlung

Übernimmt die **logische Adressierung** (IP) und das Routing von **Paketen** über mehrere Netzwerke hinweg. Ermittelt den besten Pfad von der Quelle zum Ziel.

**Geräte:** Router

### Schicht 4 – Transport

Stellt **Ende-zu-Ende-Kommunikation** zwischen Prozessen bereit. Verwaltet Segmentierung, Reassemblierung, Flusskontrolle und Fehlerwiederherstellung.

- **TCP:** Verbindungsorientiert, zuverlässig, geordnete Übertragung, Dateneinheit **Segment**
- **UDP:** Verbindungslos, schneller, keine Zustellgarantie, Dateneinheit **Datagramm**

### Schicht 5 – Sitzung

Baut **Sitzungen** (logische Verbindungen) zwischen Anwendungen auf, verwaltet und beendet sie. Unterstützt Synchronisation und Checkpointing bei langen Datenübertragungen.

### Schicht 6 – Darstellung

Übersetzt Daten zwischen Anwendungs- und Netzwerkformat. Verarbeitet Kodierung, Serialisierung, Komprimierung und Verschlüsselung.

### Schicht 7 – Anwendung

Bildet die benutzernächste Schicht und stellt Netzwerkdienste direkt für Anwendungen bereit. Bezieht sich nicht auf die Anwendungen selbst, sondern auf die von ihnen verwendeten Protokolle.

## Eselsbrücke

Um sich die Schichten von oben (7) nach unten (1) zu merken:

> **A**lle **d**eutschen **S**tudenten **t**rinken **v**erschiedene **S**orten **B**ier

**A**nwendung, **D**arstellung, **S**itzung, **T**ransport, **V**ermittlung, **S**icherung, **B**itübertragung
