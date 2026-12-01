# TP MQTT — Mosquitto & Capture Wireshark sur le bouclage

Ce dépôt contient les éléments du TP sur **MQTT** : installation des outils, test de publication/souscription avec **Mosquitto** et capture du paquet `PUBLISH` sur l'interface de bouclage (`127.0.0.1`) avec **Wireshark / tshark** (filtre `mqtt`).

## 1. Outils installés et vérifiés

- **Python** : `Python 3.15.2` (via `py`)
- **Eclipse Mosquitto** : `2.1.4` (service Windows actif sur le port `1883`)
- **Wireshark / tshark** : `4.6.10` + **Npcap** (avec support du trafic de bouclage `\Device\NPF_Loopback`)
- **Git** & **GitHub CLI (`gh`)**

## 2. Test `mosquitto_sub` / `mosquitto_pub`

Dans un premier terminal (souscripteur) :

```powershell
& "C:\Program Files\mosquitto\mosquitto_sub.exe" -h 127.0.0.1 -p 1883 -t "tp/mqtt/test" -v
```

Dans un second terminal (éditeur) :

```powershell
& "C:\Program Files\mosquitto\mosquitto_pub.exe" -h 127.0.0.1 -p 1883 -t "tp/mqtt/test" -m "Bonjour MQTT - Capture Loopback"
```

Résultat reçu côté `mosquitto_sub` :

```text
tp/mqtt/test Bonjour MQTT - Capture Loopback
```

## 3. Capture du `PUBLISH` sur le bouclage (filtre `mqtt`)

Capture réalisée sur l'interface `\Device\NPF_Loopback` (*Adapter for loopback traffic capture*) et sauvegardée dans [`captures/mqtt_publish_loopback.pcapng`](captures/mqtt_publish_loopback.pcapng).

### Commande `tshark` utilisée

```powershell
& "C:\Program Files\Wireshark\tshark.exe" -i "\Device\NPF_Loopback" -f "tcp port 1883" -a duration:6 -w "captures\mqtt_publish_loopback.pcapng"
```

### Trames filtrées avec `-Y "mqtt"` (équivalent du filtre d'affichage `mqtt` dans Wireshark)

```text
    4 0.001306600    127.0.0.1 → 127.0.0.1    MQTT 58 Connect Command
    6 0.001364900    127.0.0.1 → 127.0.0.1    MQTT 48 Connect Ack
    8 0.001435900    127.0.0.1 → 127.0.0.1    MQTT 63 Subscribe Request (id=1) [tp/mqtt/test]
   10 0.001474800    127.0.0.1 → 127.0.0.1    MQTT 49 Subscribe Ack (id=1)
   15 1.014724200    127.0.0.1 → 127.0.0.1    MQTT 58 Connect Command
   17 1.014785100    127.0.0.1 → 127.0.0.1    MQTT 48 Connect Ack
   19 1.014858400    127.0.0.1 → 127.0.0.1    MQTT 91 Publish Message [tp/mqtt/test]
   21 1.014899600    127.0.0.1 → 127.0.0.1    MQTT 91 Publish Message [tp/mqtt/test]
   23 1.014943500    127.0.0.1 → 127.0.0.1    MQTT 46 Disconnect Req
   28 1.029005000    127.0.0.1 → 127.0.0.1    MQTT 46 Disconnect Req
```

### Détails des paquets `PUBLISH` (`mqtt.msgtype == 3`)

- **Trame 19** (`127.0.0.1:1536` → `127.0.0.1:1883`) : `mosquitto_pub` envoie le `PUBLISH` au broker sur le topic `tp/mqtt/test`.
- **Trame 21** (`127.0.0.1:1883` → `127.0.0.1:1533`) : le broker Mosquitto relaye le `PUBLISH` vers `mosquitto_sub`.
- **Payload** : `Bonjour MQTT - Capture Loopback` (`426f6e6a6f7572204d515454202d2043617074757265204c6f6f706261636b`).

## 4. Structure du dépôt

- [`README.md`](README.md) : documentation du TP et analyse de la capture.
- [`captures/mqtt_publish_loopback.pcapng`](captures/mqtt_publish_loopback.pcapng) : capture Wireshark du trafic MQTT sur le bouclage.
- [`.gitignore`](.gitignore) : fichiers temporaires ignorés par Git.
