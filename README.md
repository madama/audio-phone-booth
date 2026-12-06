# Audio Cabina

## Hardware necessario
Ovviamente serve il telefono di Swisscom, ma oltre a quello servono i seguenti componenti, qui si fa riferimento a Distrelec come fornitore.

* 1 [Raspberry PI 3 Model B+](https://www.distrelec.ch/en/raspberry-pi-model-1gb-ram-raspberry-pi-raspberry-pi-3b/p/30109158?mainId=30037321)
* 1 [10 Jumper Wires, Male to Female](https://www.distrelec.ch/en/jumper-wire-male-to-female-pack-of-10-pieces-150-mm-multicoloured-rnd-components-rnd-255-00013/p/30115111)
* 1 [Mono Jack Connector 3.5mm](https://www.distrelec.ch/en/mono-jack-connector-black-mm-male-rnd-connect-rnd-205-00618/p/30090513)
* 1 [Modular Jack](https://www.distrelec.ch/en/modular-jack-bel-stewart-ss-6444-nf/p/14269430)
* 1 [alimentatore Micro-USB da 2.5/3A](https://www.distrelec.ch/en/usb-power-supply-for-raspberry-pi-5vdc-5a-raspberry-pi-t5989dv/p/30134465) o un power bank USB
* 1 [MicroSD](https://www.distrelec.ch/en/microsdhc-card-16gb-uhs-kingston-shop-sdcs-16gbsp/p/30117493)
* 1 [chiavetta USB](https://www.distrelec.ch/en/usb-stick-datatraveler-106-16gb-usb-gen-usb-kingston-shop-dt106-16gb/p/30146164) per i file audio
* 1 [Case](https://www.distrelec.ch/en/plastic-housing-black-raspberry-pi-rpi-case-blk-rb-case-04b/p/30037321)
* 1 [Adafruit 3W Class D Amplifier](https://www.distrelec.ch/en/3w-class-amplifier-adafruit-3006/p/30129201)
* 1 [10 Jumper Wire, Female to Female](https://www.distrelec.ch/en/jumper-wire-female-to-female-pack-of-10-pieces-150-mm-black-rnd-components-rnd-255-00010/p/30115108)


## Installazione
### Audio files
Nella chiavetta USB vanno create due directory:
* *Audio*: qui andranno i vari file audio in formato MP3, il nome del file deve essere un numero e l'estensione *'.mp3'*, quindi saranno accettati file come 3.mp3, 004.mp3, 090.mp3, 1123455442123.mp3, etc.
* *NOT_FOUND*: qui andranno dei file MP3 che saranno eseguiti nel caso di 'file audio non trovato'.

### Sistema Operativo
Partire con una installazione di [Raspbian](https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-32-bit) in versione Lite (dettagli per l'installazione [qui](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)).

### Configurare WiFi
Al primo boot è più facile connetterla ad un monitor e tastiera. Se non li avete potete configurare il WiFi direttamente dalla SD, create un file *wpa_supplicant.conf*
```
country=CH # Your 2-digit country code
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="YOUR_NETWORK_NAME"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```
e poi create un altro file (vuoto) chiamato *ssh*, questo abiliterà il servizio SSH sin dal primo avvio.
Entrambi i file vanno creati nella root directory della partizione FAT32 (nome "boot").

Inserite la SD nel RaspberryPI e dategli la corretta alimentazione.

### Setup software e dipendenze
Da una shell di Raspbian eseguite i seguenti comandi:
* aggiornare il sistema operativo
```
sudo apt-get update && sudo apt-get -y upgrade && sudo apt -y autoremove
```
* installare pacchetti aggiuntivi
```
sudo apt-get install -y vim usbmount git espeak python3-pip python3-pygame
pip3 install pad4pi
```

* mettere la chiavetta USB in auto mount al boot
editare il file */lib/systemd/system/systemd-udevd.service* e cambiare "PrivateMounts=yes" in "PrivateMounts=no"
```
ln -s /media/usb0 /home/pi/audio
sudo reboot
```

* clonare il progetto
```
git clone https://github.com/ated4kids/audio-phone-booth.git
chmod +x audio-phone-booth/launcher.sh
```

* avviare in automatico lo script al boot
aggiungere in cron al reboot l'esecuzione dello script
```
crontab -e
@reboot sleep 10 && /home/pi/audio-phone-booth/launcher.sh >> /home/pi/script.log 2>&1 &
```

* spengere il Raspberry e riaccenderlo collegato al telefono (procedere prima con i passi seguenti)
```
sudo halt
```

### Versione con amplificatore

Maggiori informazioni per l'assemblaggio e setup possono essere trovate [qui](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp/overview)

* installare il software di base
```
curl -sS https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/i2samp.sh | bash
```


## Preparazione telefono
<p align="center"><img src="images/telefono_1.jpg" alt="Telefono completa"/></p>

### Rimozione componenti non necessari
Rimuovere tutte le schede e cablaggi non necessari
<p align="center"><img src="images/telefono_2.jpg" alt="Telefono pulito"/></p>

Tenere solo il cavo che esce dalla tastiera (1), quello del display (2) e quello della cornetta (3)
<p align="center"><img src="images/telefono_3.jpg" alt="Componenti da tenere"/></p>

### Mappatura cavi e pin 
Guardando le due seguenti foto si nota la numerazione che viene data ai PIN del cavo della tastiera e del RaspberryPI (porte GPIO)
<p align="center"><img src="images/cable_1.jpg" alt="Cavo tastiera"/></p>
<p align="center"><img src="images/gpio.png" alt="RaspberryPI GPIO"/></p>

Quindi, seguendo lo schema successivo vediamo come andremo a collegare le due parti
<p align="center"><img src="images/mapping.png" alt="Mapping Table"/></p>

La tabella sopra rappresenta la matrice per i tasti del telefono
<p align="center"><img src="images/tastiera_1.jpg" alt="Tastiera Telefono"/></p>

### Connessione cavi
Prendere il mazzetto da 10 cavi  maschio-femmina e connetterli seguendo lo tabella vista sopra (per facilità seguite i colori riportati).
<p align="center"><img src="images/raspberry_cablato.jpg" alt="RaspberryPI Cablato"/></p>
<p align="center"><img src="images/cablaggio.jpg" alt="Cablaggio"/></p>
Se si sta assemblando la versione con amplificatore osservare la seguente tabella per la connessione dell'amplificatore con il RaspberryPI
<p align="center"><img src="images/mapping_amplifier.png" alt="Amplifier Mapping Table"/></p>
in questo caso il connettore RJ11 andrà saldato con il cavo che è collegato all'amplificatore (e quindi saltare il paragrafo "Connessione audio")
<p align="center"><img src="images/cablaggio_amplifier.jpg" alt="Cablaggio con amplificatore"/></p>
Una volta verificato il corretto funzionamento potete anche fissare il cablaggio con della colla a caldo per evitare che si possano muovere o per permettervi di staccarli e riattacarli facilmente.
<p align="center"><img src="images/cablaggio_colla.jpg" alt="Cablaggio"/></p>

### Connessione audio
Aprite il connettore audio svitandolo, saldare un cavo a due fili, saldare all'altra estremità il modulo RJ11 e connettere il tutto come da figura.
<p align="center"><img src="images/audio_jack.jpg" alt="Audio Jack"/></p>
<p align="center"><img src="images/audio_rj11.jpg" alt="Audio RJ11"/></p>
<p align="center"><img src="images/cablaggio_audio.jpg" alt="Audio Cablato"/></p>

### Assemblaggio finale
Trovate una posizione a voi comoda per posizionare il RaspberryPI (possibilmente in una sua cover)
<p align="center"><img src="images/assemblaggio_finale_2.jpg" alt="Assemblaggio Finale"/></p>
<p align="center"><img src="images/assemblaggio_finale.jpg" alt="Assemblaggio Finale"/></p>


