# Manutenzione

Procedure periodiche e di ripristino della GGRasp. Gli interventi passati sono in [storico](storico/).

## Controllo settimanale della SD

Le SD non hanno SMART: si controllano i sintomi. Tutti i comandi devono restituire nulla, 0 o `0x0`.

```
systemctl --failed
sudo dmesg | grep -iE "i/o error|mmc0: timeout|ext4-fs error|remount.*read-only"
cat /sys/fs/ext4/mmcblk0p3/errors_count        # errori ext4 su /home
vcgencmd get_throttled                          # 0x0 = alimentazione regolare
docker inspect -f '{{.RestartCount}}' homeassistant
cat /sys/fs/ext4/mmcblk0p3/lifetime_write_kbytes   # annotare: la differenza settimanale = scritture di HA
df -h /home                                     # sotto l'80%
```

Se compare un errore: fare subito un backup (sotto), poi valutare la sostituzione della SD.

Con l'overlayfs `/var/log` e' in RAM: i log di un blocco si perdono al riavvio. All'avvio
l'orologio riparte dall'ultimo valore salvato con sistema scrivibile finche' NTP non lo corregge.

## Backup

Dal PC (i file di `.storage` sono di root, da qui `--rsync-path="sudo rsync"`), poi copia sul NAS:

```
D=~/backup-ggrasp-$(date +%F)
mkdir -p "$D"
rsync -av --rsync-path="sudo rsync" pi@ggrasp.station:/home/pi/hass/ "$D/hass/"
ssh pi@ggrasp.station "sudo tar czf - /etc 2>/dev/null" > "$D/etc-ggrasp.tgz"
```

Il repository `hass` contiene solo lo YAML: `.storage`, `custom_components`, `www`, `tts` e il
database si salvano solo con il backup.

## Trovare il file su un settore illeggibile

Dal settore indicato in `dmesg` (`I/O error, dev mmcblk0, sector N`) si ricava il blocco ext4
sottraendo l'inizio della partizione e dividendo per 8 (blocchi da 4 KB):

| Partizione | Inizio | Blocco |
| --- | --- | --- |
| 2 (sistema) | 532480 | `(N - 532480) / 8` |
| 3 (`/home`) | 16916480 | `(N - 16916480) / 8` |

```
sudo debugfs -R "icheck <blocco>" /dev/mmcblk0p3   # -> inode (o "<block not found>" se libero)
sudo debugfs -R "ncheck <inode>" /dev/mmcblk0p3    # -> percorso del file
```

Se il file e' in `/home/docker` (immagine di HA): `docker rm` + `docker rmi` e nuovo pull della
stessa versione (prima cancellare l'immagine, altrimenti Docker riusa lo strato danneggiato).

## Clonare la SD (con settori illeggibili)

Dal PC Linux, con GNU ddrescue e la SD vecchia `sdOLD` e la nuova `sdX` (verificare con `lsblk -b`):

```
sudo sfdisk -d /dev/sdOLD                              # tabella da riprodurre (label-id 0xab962e14)
sudo ddrescue -f -d -r3 /dev/sdOLD1 /dev/sdX1 p1.map
sudo ddrescue -f -d -r3 /dev/sdOLD2 /dev/sdX2 p2.map
```

Con una SD piu' grande, dopo aver clonato l'intera SD, estendere la partizione 3 e il filesystem:

```
echo ", +" | sudo sfdisk -N 3 /dev/sdX
sudo e2fsck -f /dev/sdX3 && sudo resize2fs /dev/sdX3
```

Prima di usare una SD nuova verificarne la capacita' reale con `sudo f3probe --destructive /dev/sdX` (cancella la SD).
Dopo ogni clonazione fare sempre la verifica dei pacchetti (sotto): una SD difettosa puo'
corrompere file senza dare errori di lettura (vedi [storico 26/12/2026](storico/2026-12-guasto-sd.md)).

Con una SD piu' piccola: ricreare la tabella con la partizione 3 ridotta, poi
`mkfs.ext4 -L data -O ^orphan_file,^metadata_csum_seed,^64bit` (con e2fsprogs >= 1.47; confrontare
le "Filesystem features" con `dumpe2fs -h`) e copiare `/home` con `rsync -aHAX --numeric-ids`.

File colpiti dai settori persi:

```
B=$(ddrescuelog -l- -b 512 p2.map | awk '{print int($1/8)}' | sort -nu | tr '\n' ' ')
sudo debugfs -R "icheck $B" /dev/sdX2     # poi ncheck sugli inode
```

## Verifica dei pacchetti e ripristino di un file

Controllo di integrita' di tutti i pacchetti su una SD montata in `/mnt/sd2`
(differenze attese: `knxd 60-knxd.rules`, `vim-tiny help.txt/tags`, `systemd libsystemd-shared-241.so`):

```
cd /mnt/sd2 && sudo sh -c 'for f in var/lib/dpkg/info/*.md5sums; do md5sum -c --quiet "$f" 2>/dev/null; done'
```

La libreria di systemd e' stata sostituita con la build Debian, quindi il controllo md5 la segnala
sempre: va verificata a parte con lo sha256 atteso.

```
sha256sum /mnt/sd2/usr/lib/systemd/libsystemd-shared-241.so
# d43f428972ff19b13ddd7ce1db79a0252c18b1d54b9ab0bee80233db4e464e56
```

Versione installata di un pacchetto e ripristino di un file dallo stesso `.deb`:

```
dpkg-query --admindir=/mnt/sd2/var/lib/dpkg -W -f='${Package} ${Version}\n' <pacchetto>
dpkg-deb -x <pacchetto>.deb /tmp/x
sudo cp --preserve=mode,timestamps /tmp/x/<percorso> /mnt/sd2/<percorso>
cd /mnt/sd2 && grep ' <percorso>$' var/lib/dpkg/info/<pacchetto>.md5sums | sudo md5sum -c
```

Per una versione non presente su legacy.raspbian.org, cercare il pacchetto sorgente e la versione su
https://snapshot.debian.org/ (architettura `armhf`), scaricare il `.deb` e verificarne lo sha1 con
quello indicato dalla pagina.

Dove trovare i `.deb` di buster: cache apt sulla SD (`var/cache/apt/archives`),
http://legacy.raspbian.org/raspbian/pool/, e per le versioni ritirate snapshot.debian.org
(build Debian ARMv7, adatte al Pi 3; verificare le funzioni esportate con `readelf --dyn-syms`).

## Avvio che non arriva in rete

Il Pi 3 non ha una seriale via USB: collegare l'HDMI a un monitor o una TV prima di accendere e,
se i messaggi scorrono troppo in fretta, filmare lo schermo. Un `Kernel panic` subito dopo
l'avvio di systemd indica di solito una libreria di sistema danneggiata: leggere la SD dal PC
e fare la verifica dei pacchetti.

## Modificare i file da VS Code (SSH FS)

VS Code Remote-SSH non funziona su buster (vedi [storico](storico/2025-09-vscode-e-chiave-upmpdcli.md)).
Si usa l'estensione **SSH FS** (`Kelvin.vscode-sshfs`), che accede ai file via SFTP senza
installare nulla sulla GGRasp:

* Estensioni -> **SSH FS** (autore Kelvin Schoofs) -> Installa.
* Icona SSH FS -> *Create a SSH FS configuration*: nome `ggrasp`, salvata in *Global settings*;
  Host `ggrasp.station`, porta `22`, Username `pi`, Root `/home/pi`, Password `<Prompt>`
  (nelle impostazioni compare come `"password": true`: non viene salvata).
* Clic destro su `ggrasp` -> *Add as Workspace folder*: `/home/pi` compare nell'Esplora risorse e i
  file si modificano e salvano direttamente sulla GGRasp.
* Clic destro -> *Open remote SSH terminal* per un terminale sulla GGRasp.

Limiti: il pannello Git di VS Code non funziona sulle cartelle SSH FS (commit e push dal
terminale); i file di root (es. `hass/.storage`) non sono leggibili.
