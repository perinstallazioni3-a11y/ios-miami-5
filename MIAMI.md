# Adattamento a Motorola Edge 30 Neo (miami, SM6375)

Stato: **solo preparato, mai provato sul telefono**. Lo shim compila e produce un boot image v3 valido
(controllato con `unpack_bootimg`); il kernel XNU non è stato ricompilato e nulla è stato avviato.

## Guida rapida (automatica)
Hai gia' il root iOS flashato su `userdata`, quindi non serve rifarlo. Servono solo kernel nuovo + immagine di boot nuova.
```sh
unzip IOS-miami.zip && cd IOS-miami
gh auth login                      # una volta sola, scegli GitHub.com e il browser
./tools/miami-auto.sh              # controlla strumenti, compila su GitHub (~15 min), crea l'immagine, fa fastboot boot
```
Su Ubuntu: `sudo apt install git gh python3 fastboot gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu gawk cpio`
(non serve mkbootimg: l'immagine v3 la crea `tools/mkbootv3.py`).
**File iOS:** metti in `~/veux/` (o `~/Downloads`) l'IPSW dell'iPhone X, `iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw`
(da ipsw.me), oppure i due file `DeviceTree.d22ap.im4p` e `applelogo@3x~iphone.im4p`. Lo script li cerca da solo
(`./tools/miami-auto.sh assets` per provare) e non serve il programma `ipsw`. I DMG del root non servono: hai gia' il root.
Il comando e' ripetibile: salta quello che e' gia' fatto. Fasi singole: `check`, `kernel`, `image`, `boot`.
`FORCE_KERNEL=1` ricompila il kernel, `KERNEL=/percorso` usa un kernel tuo. Tutto finisce in `logs/miami-auto.log`:
se un passo fallisce, quel file (o le ultime 60 righe) e' tutto quello che serve per capire dove.
Per il primo avvio resta il logo Apple per 20-25 minuti. Senza touch (driver mancante) si vede ma non si tocca.

## Cosa è stato cambiato
- `tools/mkadt.py`: banco RAM alto del miami, `0x1_00000000` + `0xf8400000` (3,88 GiB), da `miami_iomem.txt`
  (primo carve-out del bootloader a `0x1_f8400000`). Gli altri 2 GiB a `0x2_00000000` non sono usati
  (l'ADT descrive un solo banco).
- `shim/build.sh`: header v3 di default (quello che l'ABL del miami ha eseguito nei test diagnostici),
  senza DTB nell'immagine. `BOOT_HDR=2 ./build.sh` torna al formato veux.
  Nota: il pacchetto Debian/Ubuntu di mkbootimg è rotto (manca il modulo `gki`); su Fedora, `android-tools` va bene.

## Shim: cambiamenti dopo il primo test sul telefono
Il primo test (foto dello schermo) ha mostrato lo shim funzionante e `LOADER no VEUXXNU payload` con un initrd di circa 22 MiB.
- `shim/payload_find.h` + `loader.c`: con header v3 l'ABL mette il ramdisk di `vendor_boot` davanti al nostro, quindi il payload
  non è all'inizio dell'initrd. Il loader ora lo cerca in tutto l'initrd, a qualsiasi offset, e stampa `PAYLOAD at= off=`.
  Provato sul PC con `host_find_test.c` (parte da `build.sh`); sul telefono è ancora da provare.
- `shim/ufs.c`: il probe in sola lettura ora scorre le LUN 0-7 e stampa per ognuna dimensione e numero di voci GPT, più le
  partizioni da almeno 64 MiB. LUN0 del miami è solo 16 MiB, quindi `userdata` sta altrove e il driver/`rd=ufsroot0` vanno
  adattati alla LUN giusta prima di scrivere il root.

## Secondo test: XNU parte
XNU si avvia sul miami con tutti e 8 i core e va in panic con `IOFindBSDRoot: VEUX UFS root ufsroot0 unavailable`.
È atteso: non c'è ancora un root iOS e il driver UFS cercava `userdata` solo sulla LUN 0 (16 MiB sul miami).
- `xnu/patches/0009-veux-ufs-storage.patch`: ora cerca la partizione su LUN 0-7, oppure solo sulla LUN data da `ufslun=N`.
  Richiede di ricompilare il kernel.
- Misura prima la partizione, da Android con root: `adb shell su -c "blockdev --getsize64 /dev/block/by-name/userdata"`
  e usa `SIZE=` al massimo uguale a quella in MiB meno 16 (il kernel tiene il log negli ultimi 4 MiB).
- Si può evitare di scrivere `boot_b`: basta `fastboot boot shim/out/shim-boot.img` a ogni avvio (non tocca nessuna
  partizione di boot). Il `boot_b` di slot b userebbe un `vendor_boot_b` che non abbiamo verificato.
- Senza driver per il touch GT9916S (SPI) iOS si vede ma non si tocca; i tasti Power/Volume funzionano.

## Uguale al veux (stesso SoC, confermato dal DTB vivo del miami)
GIC `0f200000/0f240000`, UFS `04804000`, SPMI `01c40000`, TLMM `00400000`, DSI0, framebuffer `85200000`
(splash_region, 1080x2400), MPIDR dei core `0x000..0x700`, tasto volume su su PMR735A gpio1, coordinate
touch raw 8640x19200, CPU kryo con cpufreq-hw `0fd91000`.

## Diverso dal veux: hardware di scheda
| Parte | veux | miami (dal DTB vivo) | Effetto ora |
| --- | --- | --- | --- |
| Touch | Goodix GT9896, I2C software | Goodix **GT9916S su SPI** (QUP SE0, gpio0-3), reset gpio21, irq gpio22, avdd gpio136, iovdd gpio135 | driver da riscrivere: usare `veuxtouch=0` |
| Gauge batteria | bq27z561 @0x55, gpio0/1 | **MM8013C10** @0x55 su QUP SE8 (gpio19 SDA, gpio20 SCL) | driver da riscrivere; `veuxbattery=0` |
| Caricatore | bq25890 @0x6a, gpio4/5 | bq25890 @0x6a, bq25960 @0x66/0x67, sgm41542 @0x3b, tutti su SE8 (gpio19/20) | pin diversi |
| Vibrazione | AW8624 @0x5a, gpio0/1 | Awinic AW862xx (`haptic_nv`) @0x5a/0x58 su SE10 (gpio4/5), reset gpio102, irq gpio87 | niente `veuxvib` |
| Pannello | n/d | CSOT **NT37701** 1080x2400 DSC command mode | niente `veuxbl` finché non verificato |

Attenzione: sul miami gpio0/1 sono i pin SPI del touch, quindi i driver del veux che li pilotano come I2C
(gauge, haptic) li disturberebbero. Per questo il primo avvio li lascia spenti.

## Touch (patch 0061)
`xnu/patches/0061-miami-touch-spi.patch` aggiunge a `veux_touch.c` il driver del Goodix GT9916S (Berlin D) su SPI,
pilotato a bit sui GPIO 0-3 (modo 0): alimentazione gpio135/136, reset gpio21, protocollo letto da `goodix_berlin_mmi`
di Motorola (lettura `0xF1`+indirizzo+3 byte vuoti, scrittura `0xF0`+indirizzo; l'indirizzo degli eventi si legge
dal blocco IC info a `0x10070`). Boot-args: `veuxtouchspi=1` (attiva), `veuxtouchdelay=30` (secondi di attesa dopo
l'avvio), `veuxtouchspius=N` (ritardo per mezzo ciclo di clock se il chip non risponde).
Provato solo contro un chip finto sul PC (`tools/host_spi_test.c`): sul telefono e' ancora da vedere.
Per leggere le righe `VEUX TOUCH: spi ...` usa `CONSOLE=1 ./tools/miami-auto.sh image` (spegne anche i campionamenti SMP). Il driver prova da solo 4 varianti (ritardo di clock 0/3 us, 3 o 4 byte vuoti in lettura) e ogni 20 s stampa `alive: frames=… touch events=…`.

## Boot-args per il primo avvio (solo bring-up)
```
debug=0xc serial=3 cpus=8 keepsyms=1 -enable_kprintf_spam -noprogress rd=ufsroot0 unentitled_ios_sim_launch=1 ignition_level=1 wdt_test=no_user_checkin ufsrw=1 rootrw=1 launchd_unsecure_cache=1 wdt=-1 veuxfb_noconsole=1 veuxfb_hz=30 veuxtouchspi=1 veuxtouchdelay=30 veuxtouchrawx=8640 veuxtouchrawy=19200 veuxbattery=0 veuxbl=0 veuxbt=0
```
Con `veuxconsole=1` il log del kernel riempie lo schermo e copre l'interfaccia di iOS (diagnosi, non uso).

## Passi (come README.md, con queste differenze)
1. Kernel: `gh workflow run xnu.yml` come nel README (le patch sono a livello SoC, per ora invariate).
2. Passo 4: usare `miami.dtb` solo per riferimento; con header v3 il DTB lo passa l'ABL. `mkadt.py ... --highmem`.
3. `cd shim && ./build.sh ../shim/out/payload.bin` -> `shim/out/shim-boot.img`, poi `fastboot boot`.
4. Root iOS: invariato (`tools/build-ios-root.sh`), scrive su `userdata`.

## Privacy
Il file `miami.dtb` preso dal telefono contiene nei bootargs numero di serie e indirizzi MAC: non metterlo in git.

## Touch: correzione eGPIO (da provare sul telefono)
Il driver 0061 non prendeva possesso dei pin eGPIO (bit 12 della cfg TLMM). Sullo stesso SoC il gpio134 si muove solo
dopo averlo impostato (patch 0020, notes.md); le alimentazioni del touch sono i vicini gpio135/136. Ipotesi: restavano
spente. Ora il driver imposta il bit dove serve e stampa la cfg prima e dopo (`spi gpio135 cfg ... -> ...`).
Controllato solo sul PC (`tools/host_spi_test.c`, con un eGPIO simulato); kernel non ancora compilato.
Prova: `CONSOLE=1 ./tools/miami-auto.sh`. Se va: `./tools/miami-auto.sh image && ./tools/miami-auto.sh boot`.
Se non va: foto delle righe `VEUX TOUCH` (oppure raccogli il log con miami-info.sh dalla recovery).

La sequenza di accensione ora segue `brl_power_on` di Motorola. Protocollo SPI (mode 0, 3 byte vuoti) confermato dal sorgente.
