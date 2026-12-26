# 11-12/2026 - Guasti SD e clonazioni

La SD originale da 32 GB (2021) ha sviluppato settori illeggibili in due riprese ed e' stata
clonata su una SD da 16 GB usata. Il 26/12 anche questa si e' rivelata difettosa (corrompeva file
senza segnalare errori): il sistema ora gira su una **SanDisk da 32 GB nuova**.
Le procedure riutilizzabili sono in [manutenzione.md](../manutenzione.md).

## 1° episodio (dal 07/11/2026): crash continui di Home Assistant

* Sintomi: HA in crash ogni ~7 minuti (`Home Assistant Core finish process received signal 7`,
  cioe' SIGBUS), sistema lentissimo, log e database di HA fermi al 07/11.
* `dmesg`: `I/O error, dev mmcblk0, sector 46787000-46787007` (partizione 3, `/home`),
  cioe' il blocco ext4 3733815.
* File colpito: `libz.so.1.2.13` in uno strato dell'immagine Docker di HA
  (`/docker/overlay2/b4b9b435.../diff/lib/`).
* Soluzione: backup di `/home/pi/hass`, `docker rm` + `docker rmi` dell'immagine, nuovo pull
  della stessa versione con tag esplicito `2023.5.3`
  (digest `sha256:4b97298d05db7aba82dfa3470dcdc55cf888d192c2b5fa3286707fa684d4ebec`, identico all'immagine `:stable` installata nel 2023).

## 2° episodio (06/12/2026): GGRasp bloccata

* Sintomi: niente SSH, nessuna ripresa dopo togliere e ridare corrente.
* SD letta sul PC Linux: filesystem puliti (`e2fsck -fn`), ma `badblocks` e poi `ddrescue`
  hanno trovato nuove zone illeggibili nella partizione 2 (sistema).
* SD dichiarata guasta e poi buttata.

## Clonazione

Tabella partizioni della SD nuova da 16 GB: partizioni 1 e 2 e `label-id` identici all'originale
(cosi' `PARTUUID=ab962e14-0X` in `fstab` e `cmdline.txt` resta valido), partizione 3 ridotta a 6,4 GB
(`/home` occupava circa 3 GB).

| Partizione | Inizio (settori) | Dimensione | Contenuto |
| --- | --- | --- | --- |
| 1 | 8192 | 524288 settori (256 MB) | boot, FAT32 |
| 2 | 532480 | 16384000 settori (7,8 GB) | sistema, ext4 |
| 3 | 16916480 | resto della SD (6,4 GB) | `/home`, ext4, etichetta `data` |

* Partizioni 1 e 2 copiate con GNU ddrescue 1.27: p1 100%, p2 99,99%
  (133632 byte illeggibili in 14 zone). La fase "Retrying bad sectors" e' stata interrotta.
* Partizione 3 ricreata con `mkfs.ext4 -L data -O ^orphan_file,^metadata_csum_seed,^64bit`
  (caratteristiche identiche all'originale: buster non supporta quelle di e2fsprogs 1.47)
  e copiata con `rsync -aHAX --numeric-ids`: 152056 file, nessun errore.

## File danneggiati e ripristino

Blocchi illeggibili della partizione 2: 97494, 226523-226694 (32 blocchi), 596822, 596824, 596941, 596944.
La zona dei blocchi 97456-97470 segnalata da `badblocks` e' stata invece recuperata da ddrescue.

| File | Pacchetto installato | Ripristinato da | Verifica |
| --- | --- | --- | --- |
| `/usr/lib/systemd/libsystemd-shared-241.so` | `systemd 241-7~deb10u6+rpi1` | build Debian `systemd 241-7~deb10u6` armhf da snapshot.debian.org (file `9459383acb3dfce014de69d1db183a7ef6690dee`) | funzioni esportate identiche (`readelf --dyn-syms`) |
| `/usr/bin/containerd` | `containerd.io 1.4.4-1` | cache apt sulla SD (`/var/cache/apt/archives`) | checksum dpkg OK |
| `/usr/lib/arm-linux-gnueabihf/libsamplerate.so.0.1.8` | `libsamplerate0 0.1.9-2` | http://legacy.raspbian.org/raspbian/pool/main/libs/libsamplerate/ | checksum dpkg OK |

La libreria di systemd danneggiata e' quasi certamente la causa del blocco del 06/12.

Note:

* buster non e' piu' su `raspbian.raspberrypi.org`; alcune versioni sono su `legacy.raspbian.org`,
  quelle ritirate solo su snapshot.debian.org come build Debian ARMv7 (adatte al Pi 3).
* La libreria di systemd Debian e' piu' piccola (1,68 MB contro 2,16 MB, compilata Thumb-2): il
  controllo md5 di `systemd` la segnalera' sempre come modificata, ed e' atteso.
* Il controllo di integrita' di tutti i pacchetti ha segnalato solo i tre file sopra, piu' due
  differenze attese: `knxd 60-knxd.rules` (personalizzato) e `vim-tiny help.txt/tags`.

## Verifica dopo il primo avvio (07/12/2026)

Nessun servizio fallito, nessun errore SD, HA stabile senza riavvii, app da remoto e Google Home
funzionanti, KNX in lettura e scrittura, cartelle `music` e `video` del NAS montate nel container.
`nfs-server` falliva gia' dal 2021 (export di `/` incompatibile con overlayfs): export commentato.

## 3° episodio (26/12/2026): GGRasp di nuovo bloccata, SD da 16 GB difettosa

### Diagnosi sulla SD da 16 GB (letta sul PC Linux)

* `e2fsck -fn` pulito su tutte le partizioni, database di HA integro (`PRAGMA integrity_check` = ok).
* Errori di lettura intermittenti: `dd` ha dato I/O error sui settori 529664-530160 (partizione 1,
  spazio libero), un secondo passaggio di `badblocks` invece 0 errori.
* Log di HA: lentezza estrema dal 15/12 (un `history_stats` ha impiegato 2618 s), log fermo alle
  22:19, poi `home-assistant.log.fault` del 16/12 02:03 con `Segmentation fault` nel thread di
  discovery di pychromecast (`_poll_hosts`).
* `config.txt` senza overclock; alimentatore ufficiale 5,1 V / 2,5 A, `vcgencmd get_throttled` = `0x0`.

### Clonazione sulla SanDisk 32 GB

* SanDisk 32 GB nuova (2020), verificata con `f3probe` (capacita' reale, 31914983424 byte).
* Clonata l'intera SD da 16 GB con GNU ddrescue: 100%, nessun errore.
* Partizione 3 estesa a tutto lo spazio libero (21,7 GB):

  ```
  echo ", +" | sudo sfdisk -N 3 /dev/sdX
  sudo e2fsck -f /dev/sdX3
  sudo resize2fs /dev/sdX3
  ```

### Kernel panic all'avvio

Con entrambe le SD il Pi andava in **kernel panic dopo circa 7,8 s**, subito dopo l'initramfs, al
lancio di systemd (visto collegando l'HDMI a una TV e filmando lo schermo: il Pi 3 non ha una
seriale via USB). LED: rosso fisso, qualche lampeggio verde, poi spento; nessuna risposta in rete.

Il controllo di integrita' dei pacchetti (vedi [manutenzione.md](../manutenzione.md)) ha trovato file
**corrotti senza alcun errore di lettura**, oltre a quelli gia' ripristinati il 06/12:

| File | Stato | Ripristinato da |
| --- | --- | --- |
| `/usr/lib/systemd/libsystemd-shared-241.so` | sha256 `d3b702da...` invece di `d43f4289...` (la copia ripristinata il 06/12 si era di nuovo corrotta): **causa del panic** | stesso `.deb` Debian `systemd 241-7~deb10u6` del 06/12 |
| `/usr/lib/arm-linux-gnueabihf/libavahi-core.so.7.0.2` | checksum dpkg errato | snapshot.debian.org, `libavahi-core7 0.7-4+deb10u1` |
| `/usr/lib/python3.7/lib-dynload/_decimal.cpython-37m-arm-linux-gnueabihf.so` | checksum dpkg errato | snapshot.debian.org, `libpython3.7-stdlib 3.7.3-2+deb10u3` |

Verificato con `file` che le librerie fossero ELF ARM; `/etc` confrontato con il backup: nessuna
differenza (a parte `fake-hwclock.data`); `e2fsck` pulito.

**Conclusione:** la SD da 16 GB (gia' usata in passato) corrompe i dati senza segnalarlo. Buttata.

### Dopo il primo avvio dalla SanDisk

* Avvio regolare, `systemctl --failed` vuoto, nessun errore SD in `dmesg`, `throttled=0x0`,
  `/home` 22 GB al 16%.
* JSON di `/home/pi/hass/.storage` tutti validi; `git status` di `hass` invariato; cancellato un
  `core` dump di HA.
* Immagine di HA cancellata e riscaricata (`2023.5.3`, stesso digest), container ricreato.
* **knxd non partiva** (`knxusb.driver: setup knxusb.driver: failed`, riavvio continuo). Sono
  collegate due interfacce USB Vimar:

  | ID USB | Dispositivo |
  | --- | --- |
  | `28c2:001a` | KNX-USB Interface (01847), usata da knxd |
  | `c251:1101` | BY Me/USB Interface |

  `knxd.ini` indica l'interfaccia per numero (`bus = 1`, `device = 4`) e dopo il riavvio la KNX era
  diventata il device 5. Risolto **scambiando fisicamente le due USB** (a Pi spento): ora la KNX e'
  di nuovo `Bus 001 Device 004` (`lsusb`). Configurazione non modificata.
* Verificati app da fuori, "Ok Google" e KNX in entrambe le direzioni.
