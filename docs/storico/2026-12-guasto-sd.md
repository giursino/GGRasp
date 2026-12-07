# 11-12/2026 - Guasto SD e clonazione su SD da 16 GB

La SD originale da 32 GB (2021) ha sviluppato settori illeggibili in due riprese.
Il sistema ora gira su una SD da 16 GB clonata, con tre file di sistema ripristinati.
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
* SD dichiarata guasta: conservata solo come riserva, non piu' usata.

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
