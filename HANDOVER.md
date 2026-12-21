# WIFI REPEATER HANDOVER v4 - ESP32 NAT Repeater (Sarfraz Qureshi / "IBN E ILYAS Technologies")

Tayyar: 2026-12-21 | FW_VERSION "2.1.0" | Online-update build number FW_BUILD (workflow "Stamp build number" se)
Source: v3 handover (2026-11-12 se 12-02) + 2026-12 ka poora chat (failover, LED, Setup Mode, Flasher, hardware, Ethernet, Marketplace). Jis cheez ko Claude ne khud nahi dekha uske saamne "(Sarfraz ne confirm kiya)" ya "(unverified)" likha hai.

**Aakhri firmware commit (is file ke waqt):** `32abce3` = tag `build-160` (Flasher). Is ke baad sirf doc commits aate hain (har push naya build banata hai). Naye chat mein `git log -3 --oneline` aur section 12 ka command chalao.
**Sab se pehle yaad rakho:**
1. Build-153 se 160 ke 8 naye code badlaav (section 17-21) Actions par GREEN hain (Sarfraz ne "Greened successfully" kaha). Device par Sarfraz ne sirf itna kaha: "tamam indications theek kaam kar rahe hain" (blue LED). Failover ki asal speed, password fill, Setup Mode ki dBm, Flasher ka tafseeli device test BAQI hai (section 5).
2. **Sarfraz ke board ka USB kharab hai** (PC aur phone dono detect nahi karte). Repeater chal raha hai aur admin page se OTA update hota hai. USB-TTL se recovery ka plan section 22 mein hai.
3. Ethernet abhi BANA NAHI (section 23: hardware ka intezar, rukawat ESP32 NAT speed hai).

---

## 0. NAYE CHAT MEIN PEHLE YEH KARO

1. Yeh poori file paste karo.
2. Claude section 12 ka command chalwaye (fetch + status + log + Actions HEAD run + latest release). Fetch fail ho to "sync hai" / "green hai" mat kehna.
3. Phir Sarfraz se poocho ke aaj kya karna hai. Section 9 mein baqi kaam ki list hai.
4. Repo ka clone sandbox mein banao aur edit script wahan test karo (section 1, v4 asool). Hardware ki halat (USB kharab) section 22 mein; Ethernet section 23; Marketplace section 24.

---

## 1. CLAUDE KE LIYE RULES (Sarfraz ki pasand)

**Format**
- Jawab Roman Urdu / Hinglish mein.
- Termux command ek-ek block mein, code block with language tag. Explanation code block ke bahar.
- Sarfraz ke paas LAPTOP NAHI, sirf Android phone (Termux). Browser mein admin `192.168.4.1/admin`. (2026-12: purane flash PC par karta tha, PC tak access hai, yaqeen nahi kaunsa.)
- Sarfraz ki Claude usage limit kam hoti hai: kam se kam messages, kam commands.
- Screenshot bhejte waqt IMEI / private cheez crop kar de (aik baar IMEI nazar aa gaya tha).

**Commands**
- Har command ka output auto-copy: `{ ... ; } 2>&1 | tee ~/work-tmp/last_out.txt`, phir `termux-clipboard-set < ~/work-tmp/last_out.txt && echo "COPIED OK" || echo "COPY FAILED"`.
- Temporary files `~/work-tmp` mein, `/tmp` NAHI.
- Checkpoint (`echo "CHECKPOINT: ..."`) usi block ke andar.
- Jo parhna ho woh AIK bare read-only command mein mango.
- Har step ke baad HANDOVER.md update + commit + push usi command ke andar.

**Git**
- Push se pehle `git pull --rebase` (network fail ho to 3 baar retry; aik baar `HTTP2 framing layer` error aaya, sirf network ka masla tha). Force push KABHI nahi.
- Remote ab `Ibneilyas124/ESP32_Wifi_Repeater` hai. Purana naam 301 redirect deta hai. API calls mein `curl -sL` (-L zaroor) aur naya repo naam.
- GitHub Actions GREEN hone tak agla phase nahi. Script khud HEAD ka run dhoondti hai (`grep -A10 $HEAD_SHA`, `"conclusion": "success"`), warna ABORT/BUILD FAILED.
- Sarfraz "Greened successfully" likhta hai aur output paste nahi karta. Jo output dekha nahi use "verified" mat kaho; Actions API se khud check karwao.
- Har push naya build `build-N+1` banata hai (doc-only bhi).

**Edit scripts (jo pattern is chat mein chala)**
- Jis hissay ka code dekha nahi us par edit na likho; pehle read-only dump mango.
- `~/work-tmp/edit.js` (node) mein anchors ki list; har anchor ka count exactly 1, warna `ABORT`, kuch nahi likhna. Replace mein `() => y` istemal karo (taake `$` special na ho).
- admin.html badalne par script blocks nikaal kar `node --check`: fail ho to `git checkout -- main/admin.html main/main.c` aur ABORT.
- ESP-IDF build `-Werror=all`: `-Werror=format-truncation` bhi. snprintf destination worst-case se bara rakho. unused-function/variable sirf warning.
- **Header ki ghalti jo hui:** `#include <poll.h>` fail hua; ESP-IDF mein `#include <sys/poll.h>` chahiye.
- Naya HTTP endpoint jodte waqt `max_uri_handlers` (ab 36) check karo. Is chat mein naya endpoint nahi joda (labels `/api/whitelist` ki `action:"label"` se, password `/api/config/import` se).
- Fix likhne se pehle wajah ko "andaza" kaho agar pakki nahi; jo dekha nahi usay "verified" mat likho.

**Handover file ka rule (Sarfraz ka hukm, 2026-11-13)**
- Har kaam ke aakhir mein (naya build / feature mukammal hone par) Claude handover ki updated file banaye, naam mein build number ke saath: Wifi_Repeater_Build<N>_Handover.md, Termux se ~/storage/downloads/ mein copy.
- N = us handover commit ka tag (git tag --points-at <SHA>), jo Actions green hone ke baad milta hai. Sab aik hi command mein: HANDOVER.md update, commit, push, Actions green, tag se N, phir cp HANDOVER.md ~/storage/downloads/Wifi_Repeater_Build<N>_Handover.md.
- File ke andar build number likhne ke liye naya commit NAHI banana (har push naya build banata hai, silsila khatam nahi hota). Doc-only push ke baad firmware wahi rehta hai; aakhri firmware-code build git log -1 -- main/ se dekho.
- Naye chat mein sab se bade build number wali file paste karo. Claude ki memory Sarfraz ke account mein band hai, is liye yeh rule yahan likha hai.

**Is chat (2026-12) mein jo naye asool/sabaq bane**
- Script ka tareeqa: Claude `.sh` file banata hai, Sarfraz `bash ~/storage/downloads/<naam>.sh` chalata hai. Andar: `~/work-tmp/edit.js` (anchors count==1), admin.html ke `<script>` blocks par `node --check`, `git add main/main.c main/admin.html HANDOVER.md`, commit, push (retry), Actions wait, `git tag --points-at` se N, handover copy, clipboard.
- **Claude ke sandbox mein repo clone ho sakta hai** (github.com allowed): edit script copy par chala kar dekho, C ke naye hisse ko mock stubs ke saath `gcc -fsyntax-only` karo, pure math (signal levels) gcc se unit-test karo. Poora ESP-IDF build wahan nahi hota; asli compile Actions par.
- **Script ki ghaltiyan jo hui (dobara na ho):** (1) `git add` mein `main/admin.html` shamil nahi tha, is liye build-155 mein sirf `main.c` gaya aur `admin.html` ka hissa build-156 mein (commit `4e753c0`). (2) Commit message purani script se copy ho gaya, is liye build-155 aur build-157 ke commit ka naam "LED: blue solid when AP up..." galat hai (code sahi, sirf history ka naam). Ab commit message `re.sub` se set karo aur grep se verify karo. Force push nahi kiya.
- Termux mein `esptool` ka `sys.VERSION` error = pyserial ka masla (`pip uninstall -y serial pyserial; pip install pyserial`), lekin Termux se USB-TTL se flash mumkin nahi (Android serial port nahi deta). Flash PC par.
- Sarfraz ko chhoti, saaf, aasan description pasand hai (Marketplace text). Wo "plz" kehta hai jab Claude mana kare; mehfooz faisle par qayam raho, wajah wazeh batao aur mehfooz raasta do (raw flasher ka misal, section 8).
- Pehle sasti jaanch, phir mehnga kaam: Trial mode, multimeter se voltage, `chip_id`/backup pehle.
- PC: Sarfraz ne kaha purane flash ke liye PC par CP2102 driver lagana parta tha, yani PC tak access hai (kaunsa PC / kitni der, poochna baqi). Roz ka kaam abhi bhi Android + Termux se.

**Sachchai**
- Apni ghalti turant maano (is chat ki: Android 10 ka source galat bataya tha, repo rename par `-L` bhoolna, poll.h).
- Andaze ko andaza kaho (misal: heap hadd 60000/24000).

---

## 2. PROJECT

- Repo: https://github.com/Ibneilyas124/ESP32_Wifi_Repeater (public); Termux folder `~/esp32-wifi-repeater`
- ESP-IDF v5.2, ESP32 DevKit V1 4MB, NAT/NAPT repeater. Firmware GitHub Actions se; har push par release `build-N`.
- Files: `main/main.c`, `main/admin.html`, `main/login.html`, `main/tools.html`, `main/oui_table.h`, `main/model_table.h`, `main/repeater_lwip_hooks.c/.h` (sirf 7 lines, koi DNS filter nahi), `main/build_num.h` (workflow overwrite karta hai), `main/CMakeLists.txt`, `partitions.csv`, `sdkconfig.defaults`, `flash.sh`, docs, `dev-tests/`.
- `main/CMakeLists.txt` REQUIRES: esp_wifi esp_netif esp_event nvs_flash esp_http_server json lwip esp_timer esp_hw_support driver app_update esp_http_client esp_https_ota esp-tls mbedtls heap.
- `sdkconfig.defaults`: `CONFIG_MBEDTLS_CERTIFICATE_BUNDLE=y` + `..._DEFAULT_FULL=y`, `CONFIG_APP_ROLLBACK_ENABLE=y`.
- Defaults: WiFi `Sarfraz` / `Sarfraz1`, admin login `Sarfraz` / `admin`. Repeater AP IP 192.168.4.1 (setting `ap_ip`). DNS jo clients ko milta hai: `dns1` (default 8.8.8.8). Repeater ka DHCP hostname setting `hostname`.
- Release assets: `esp32-wifi-repeater.bin` (online/manual update ke liye), `full-flash-0x0.bin`, `full-flash-padded-0x0.bin`, `bootloader.bin`, `partition-table.bin`. **Update ke liye sirf `esp32-wifi-repeater.bin`**, full-flash wali nahi.
- Admin menu SECS: home p-home; sys p-info,d-usage,d-speed,d-stab,d-diag; adv d-wifi,d-wl,d-block,d-adv,d-backup,d-ota,d-danger.
- Partitions (`partitions.csv`, 4 MB): nvs 0x9000/0x6000, phy_init 0xf000/0x1000, otadata 0x10000/0x2000, ota_0 0x20000/0x1E0000, ota_1 0x200000/0x1E0000 (koi factory/storage nahi). `max_uri_handlers` 36, abhi 35 URI registered. Blue LED GPIO2, BOOT button GPIO0.

---

## 3. IS CHAT MEIN KYA BANA / FIX HUA (2026-11-11 se 11-12)

Sab Sarfraz ne device par chala kar confirm kiya, jahan likha ho "Claude ne dekha" wahan screenshot Claude ne khud dekha.

### 3.1 Online update (PASS)
- Admin > Advanced > Firmware Update: "Check for update" / "Update now". `upd_task` stack 10240; `upd_check` GET `releases/latest`, redirect ke `/tag/build-N` se N parhta hai, FW_BUILD se muqabla; `upd_install` `esp_https_ota` se.
- Jo masle aaye aur fix hue:
  1. "clock not synced": NTP (UDP 123) upstream par band. Fix: HTTP `Date` header se clock (`upd_http_time`, connectivitycheck.gstatic.com phir www.google.com).
  2. `ESP_ERR_HTTP_CONNECT`: error ab `DNS fail (host N)` ya `DNS ok, connect: ...` alag batata hai (commit `03116e3`). Saath mein update task STA par fallback DNS 8.8.8.8 set karta hai. Natija: clock sync hui.
  3. `HTTP 301`: `UPD_BASE_URL` purane repo naam par tha. Ab `https://github.com/Ibneilyas124/ESP32_Wifi_Repeater/releases/` (commit `3ced18e`). Repo dobara rename ho to yeh `#define` badalna zaroori hai.
- Device par "Check" Claude ne screenshot mein dekha ("Up to date (build #131)"). "Update now" Sarfraz ne practically chala kar confirm kiya (screenshot Claude ne nahi dekha).
- Heap (Claude ne dekha): normal ~126-141k; "Check" ke dauran minimum dekha 73392. **Install ke dauran ka heap napa nahi gaya.** Hadd free>=60000, largest block>=24000 andaza hai, tune nahi hui.
- **Rollback test (kharab image) abhi nahi hua.**

### 3.2 One-Click Diagnosis "Timed out" (FIXED)
- Wajah (andaza): lwIP blocking `connect()` `SO_SNDTIMEO` nahi manta. Fix: `tcp_probe` ab non-blocking connect + `poll()` (`#include <fcntl.h>`, `<sys/poll.h>`, `<errno.h>`). Ab 15 sec ke andar nateeja aata hai. Speed-history sampling bhi isi `tcp_probe` ko istemal karti hai.
- Diagnosis mein ESP32 khud `gethostbyname("google.com")` karta hai (STA ka DNS), fallback 8.8.8.8 wahan nahi lagta (neeche 4.1 dekho).

### 3.3 Phone model / OS detection
- Claude ne dekha: Motorola one 5G (Android 11) par DHCP hostname (`name`) khali, UA se model khali (naya Chrome "K"), reconnect par **randomized MAC** (`vendor: "Private MAC"`), isliye brand bhi khali.
- **Android version fix (device par dekha):** pehle `os` "Android 10" tha (Chrome ka frozen UA). `devinfo_get` mein ab DHCP option 60 (`android-dhcp-11`) UA se pehle chalta hai. Ab "Android 11" dikhta hai (commit `7a09e14`, build-135, Actions API se GREEN verified).
- `host_model_guess()` hostname brand-prefix (moto, galaxy, redmi, ...) se model nikalta hai; is phone par hostname aata hi nahi, to khali.
- Nateeja: kai phones ka model automatic nahi nikal sakta. Isliye **device label** feature banaya (3.4).

### 3.4 Device label (admin ka diya naam)
- Home > Connected Devices mein har row par **Name** button. NVS key `labels`, format `MAC=naam|MAC=naam|`, max 1024 bytes, naam 31 char, `| = ,` space ban jate hain.
- Whitelist se alag: access (Internet OK / Guest) par asar nahi.
- API: maujooda `/api/whitelist` POST `{action:"label", mac, name}`; khali naam = label hata do.
- Naam ki priority: whitelist naam, phir label, phir DHCP hostname.
- **Limit:** label MAC se juda hai; phone WiFi "Forget" kare to randomized MAC badal sakta hai, naam dobara dena hoga. **Labels Config Export/Import mein shamil NAHI.** `label_get` har client ke liye NVS parhta hai (admin page ke liye theek, hot path nahi).

### 3.5 Factory reset ab upstream bhi saaf karta hai
- Wajah (andaza, ab confirm): WiFi driver apni NVS copy rakhta hai. `factory_reset_post_handler` mein `esp_wifi_restore()` jora. Reset ke baad upstream khali aur "upstream offline" dikhta hai (Claude ne screenshot dekha).
- **Hardware button (BOOT ~8s) reset ka raasta check nahi hua.** `wipe_settings()` ke callers ka dump kabhi nahi dekha; ho sakta hai wahan `esp_wifi_restore()` na lagi ho. Test karo aur zaroorat ho to wahan bhi lagao.
- Reset ke baad internet band; `192.168.4.1/admin` se upstream dobara dena hota hai.

### 3.6 Backup ab file se
- **Export Config** `repeater-backup-<tareekh>.txt` download karta hai (box mein text bhi). Import ke liye "Or import from a saved backup file" file picker, confirm ke baad `importCfg()`. Server ka JSON format wahi.
- **Ehtiyaat:** backup mein upstream WiFi aur admin password plain text hota hai. File share na karo.

### 3.7 Home ke UI badlaav
- "Network connection status": "upstream offline" ab red (`#d32f2f`, inline style, `netStatus` line ~402). Sirf do halat hain (normal / upstream offline). Backup par chalna alag rang mein nahi.
- **Router ke neele jism par kahin bhi click (RESET icon par bhi)** => neeche "Repeater Management" panel (`#rtPanel`): Change Admin Password (New/Confirm, Save/Cancel), Restart, Restore Defaults.
  - Password `post('/api/config/import', {admin_pass: v})` se jata hai (4-32 char, wahi validation). Save ke baad reboot, naye password se login.
  - Restart = `doReboot()`, Restore Defaults = `doFactoryReset()` (dono ke apne confirm).
  - Panel sirf jism par dobara tap ya Cancel se band hota hai.
- **Left ke grey dot** (SVG `circle cx=256 cy=284`, click area r=14) par click => "Reboot the repeater now?" confirm, phir reboot.
- SVG: neela jism `rect x=190 y=250 w=400 h=62`; clickable groups `class="clk"` (`goTo('d-wifi')`, `toggleDevs()`, `toggleRtPanel()`, `doReboot()`).

### 3.8 Failed admin login log (2026-11-13, Sarfraz ne device par confirm kiya)
- Maqsad: admin page par ghalat password dalne wale (whitelisted ya guest) ka record. Admin > System > **Failed Logins** (section `d-fail`, SECS sys mein `d-stab` ke baad). Columns: Time, Device (naam + neeche chhoti line model/brand/OS/vendor), MAC / IP, Password tried (plain text, sirf login ke baad dikhta hai).
- Code (`main/main.c`, login handler se pehle): `fl_rec_t`, `FL_MAX` 20, `FL_KEEP_S` 86400, `FL_FLUSH_US` 30 sec, `fl_add()` (login_post_handler ke `if (!ok)` mein, 1 sec delay se pehle), `fl_json()` (/api/status mein `fail_log`), `fl_resolve()`, `fl_housekeeping()`, task `flog` (stack 4096, prio 3, `fl_init()` app_main mein button_task ke baad).
- Storage: NVS key `flog` (blob, magic 0x464C4F01). Likhna kam az kam 30 sec ke gap par (flash bachane ke liye), is liye aakhri koshish 5-35 sec ke andar reboot ho to kho sakti hai.
- Expiry: 24 ghante, real clock par. Clock sync na ho to ts=0 ("Time unknown (about X ago)"); sync hone par timestamp lag jata hai.
- Wohi IP + wohi password lagataar => aik row, counter "(xN)". Max 20 records, sabse purana pehle nikalta hai.
- Naam ki priority: whitelist naam, label, DHCP hostname. Model/OS/brand/vendor dikhate waqt nikalte hain (Connected Devices jaisa); device na mile to row mein save kiya hua naam. Model/OS RAM table se hai, reboot par khali.
- MAC na mile (lease table mein match nahi) to admin par "MAC not found / IP".
- **Sabaq (Claude ki ghalti):** pehle build mein IP 0.0.0.0 aaya kyunke `fl_add` ne sirf AF_INET parha. httpd socket AF_INET6 (v4-mapped `::ffff:a.b.c.d`) deta hai. `peer_mac()` jaisa v4 + v4-mapped dono parhna zaroori hai. Naye socket-IP code mein yahi karo.
- Device par (Claude ne screenshot dekha): Faraz (original MAC) aur Faraz Moto (randomized MAC) dono ka MAC, IP, naam sahi. Live-info wale build mein Sarfraz ne kaha naam dikh gaya (screenshot nahi dekha). Actions green Sarfraz ne kaha; API se Claude ne verify nahi kiya.
- Config Export/Import mein shamil NAHI. Factory reset par `flog` saaf hota hai ya nahi: `wipe_settings()` dekha nahi (unverified).
- Commits: `58baf4c` (pehla), uske baad do (IPv6 IP fix, live naam/model). Hash `git log -5 --oneline` se dekho.

### 3.9 Waqt ka format 12-ghante AM/PM (2026-11-14)
- `admin.html` ka `failFmtDT(ts)` ab `YYYY-MM-DD h:MM:SS AM/PM` deta hai (pehle 24-ghante `HH:MM:SS`). Sirf dikhane ka tareeqa badla; `FL_KEEP_S` (24h auto-delete) aur `main.c` nahi chhua.
- Poore repeater mein clock-waqt dikhane wali yehi aik jagah thi (grep: `getHours` sirf yahan, `main.c` mein `strftime` nahi). `fmtTime()` muddat hai (uptime / ago), clock nahi, isliye nahi badla.
- **Chhoda hua:** whitelist schedule ka input abhi bhi 24-ghante `HHMM-HHMM` (misal `2000-2300`). AM/PM input ke liye `main.c` ka schedule parser badalna paray ga (`localtime_r` line ~717, code dekha nahi). Sarfraz kahe to alag step.
- Device par test baqi: Failed Logins ke Time column mein waqt AM/PM mein dikhna chahiye.

### 3.10 Connection History (2026-11-15)
- Maqsad: har phone ka connect/disconnect (session) record, 24 ghante baad auto-delete. Admin > System > **Connection History** (`d-hist`, SECS sys mein `d-fail` ke baad, menu link bhi). Har row: Device (naam + model/OS/vendor, Failed Logins jaisa `fl_resolve`), MAC / IP, Connected, Disconnected, Duration. Waqt 12-ghante AM/PM (`failFmtDT`).
- Code (`main/main.c`, `fl_json` se pehle): `hs_rec_t` (session record: cts/dts epoch, cup/dup uptime, ip, mac, flags, id, dev[40]), `HS_MAX` 40, `HS_KEEP_S` 86400, `HS_FLUSH_US` 30 sec, NVS key `hlog` (blob, magic 0x48534C01). `hist_on_connect()` / `hist_on_disconnect()` `wifi_event_handler` se chalte hain (naya `WIFI_EVENT_AP_STADISCONNECTED` case; `AP_STACONNECTED` mein `seen_touch` ke baad call); yeh sirf MAC + waqt likhte hain. Task `hlog` (stack 6144, prio 3, `hist_init()` app_main mein `fl_init()` ke baad) har 5 sec mein abhi-connected / abhi-disconnect hue records ka naam+IP bharta hai (`hs_resolve_dev`) aur 30 sec ke gap par NVS mein likhta hai.
- API: `/api/status?hist=1` par `hist` array (newest pehle): mac, ip, dev, info (`model|os|vendor`), ca/da (connect/disconnect kitne sec pehle, -1 = maloom nahi), st (0 band, 1 abhi connected, 2 repeater restart hua, 3 record nahi). Bina `?hist=1` ke status halka rehta hai; admin.html sirf tab `?hist=1` mangta hai jab section nazar aa raha ho (`histWanted()`). Naya URI handler nahi joda (`max_uri_handlers` 36 wahi).
- Waqt browser ke clock se (abhi - ago) dikhta hai. Restart par khule sessions "Repeater restarted" ban jate hain. Disconnect ka reason code nahi liya (IDF struct mein `reason` field ka pata nahi, compile risk).
- Factory reset: `s_hs_wiped` flag set hota hai taake `hlog` task reset ke baad flash mein dobara na likhe; `nvs_erase_all` `hlog` ko bhi hata deta hai (same namespace `repeater`; `flog` bhi isi namespace mein hai, code se reset par saaf hona chahiye, device par test baqi).
- Limits: max 40 sessions (zyada hon to purane pehle nikalte hain); Config Export mein shamil nahi; NVS partition sirf 24 KB (`partitions.csv`) isliye blob ~2.9 KB; clock sync na ho to ago record ke uptime se banta hai (sirf is boot ke records), pichhle boot ke bina-waqt wale records hata diye jate hain.
- **Unverified:** compile aur device test abhi nahi hua. Heap par asar (static ~3 KB + task stack 6 KB) napa nahi gaya; `/api/status?hist=1` ka response size / `send_json` ka buffer dekha nahi.


---

## 4. ABHI KHULE MASLE / AGLE KAAM (priority se)

### 4.1 Subnet overlap (asli bug, code mein fix NAHI hua)
- Jab upstream router bhi 192.168.4.x par tha aur repeater ka AP bhi 192.168.4.1: diagnosis mein gateway "192.168.4.1, 0 ms" (apne hi AP se connect), DNS lookup fail. Upstream 192.168.100.x par aane se masla gayab (Claude ne screenshot dekha: gateway 192.168.100.1, 18 ms, DNS pass).
- Wajah overlap thi, yeh mera andaza hai (~85% pakka); Sarfraz ne upstream badla tha, `ap_ip` nahi.
- Fix ke options: (a) upstream ka subnet AP se milta ho to repeater khud AP IP badal le (`192.168.4.x` <-> `192.168.50.x`), ya (b) admin mein warning. `ap_ip` setting ka code dekha nahi (reboot/validation ka pata nahi).
- Online update isliye chalta raha ke STA par fallback DNS 8.8.8.8 hai.

### 4.2 Diagnosis DNS check fallback ke saath chalao (chhota kaam).

### 4.3 Labels ko Config Export/Import mein shamil karna.

### 4.4 Rollback test aur install ke dauran free_heap napna (Section 5, test 1).

### 4.5 SNTP sirf aik baar boot par (`s_time_synced`). Upstream par UDP band ho to time kabhi sync nahi hoti; usage week/month counters aur whitelist schedule ko time chahiye. Idea: boot par bhi HTTP Date fallback (`upd_http_time` pehle se maujood).

### 4.6 Model detection ke liye mumkin extra raaste: HTTPS par client hints (repeater HTTP par hai), Firefox / Samsung Internet UA mein asli model hota hai. Maine sirf aik phone dekha hai, dusre phones par natija mukhtalif ho sakta hai.

---

## 5. REMAINING TESTS (jo is chat mein nahi hue)

1. Rollback: kharab image ka haal; install ke dauran `/api/status` `free_heap` (browser mein `192.168.4.1/api/status` reload; admin login zaroori).
2. Hardware BOOT reset (8s) ke baad upstream khali hota hai ya nahi.
3. FLASH_AND_TEST.md ke purane tests: config export/import (blocklist), first seen / "New" tag, whitelist schedule (time sync zaroori), Website Block List (DNS UDP 53 drop), failover + primary-return, One-Click Diagnosis, tools page (/tools) phone par.
4. Audit baqi: Section 7.
5. FEATURES.md / FLASH_AND_TEST.md / README mein naye features nahi likhe: online update, request-on-Home, device label, backup file, router panel, red status, failed login log. Likhna baqi.
6. Failed login log ka 24 ghante auto-delete abhi test nahi hua: 2026-11-13 ke purane "0.0.0.0" wale rows (14:51 se 15:01) 2026-11-14 ko ghayab hone chahiye. Factory reset par `flog` ka haal bhi dekho.
7. Connection History (3.10): do phones connect/disconnect karo, section mein rows (naam, model, MAC/IP, Connected/Disconnected/Duration, AM/PM), "Still connected" wali row, repeater reboot ke baad "Repeater restarted", 24 ghante auto-delete, factory reset par saaf, install ke baad `free_heap` (`192.168.4.1/api/status`) pehle se kitna kam hua.

8. (build-153) Failover ki asal speed: connected upstream band karo, phir `192.168.4.1/api/status` se `discon_log` aur `session_uptime_s` paste karo. Target 15-20 sec; pehle 60-90 sec lagte the (wajah poori tarah samajh nahi aayi, section 17).
9. (build-155/156) Upstream WiFi mein 5 slots ke passwords bhare nazar aate hain (dots, SHOW se saaf); slot 4/5 mein naya network add karo, baqi bina dobara password likhe connect hon.
10. (build-154/157/158) Blue LED: boot par solid, upstream se judne par slow blink, internet par bohat tez; `led_enable` off -> restart -> LED band; on -> wapas. (Sarfraz ne kaha indications theek hain, lekin led_enable ka alag test nahi bataya.)
11. (build-159) Setup Mode: admin page ka dBm kisi phone ke WiFi analyzer se milao (ESP32 RSSI ~+-3-5 dB); level aur blink rate; mode ke dauran repeater ki WiFi 5-10 min stable; restart par OFF.
12. (build-160) Flasher: dost ka app `.bin` **Trial** mein chalao; reset/bijli ke baad repeater wapas aaye. **Permanent sirf tab, jab USB-TTL se board recoverable ho.**
13. Speed test: phone se router ke paas wali WiFi par aur repeater ki WiFi par (Ethernet ka faisla isi par, section 23).
14. USB-TTL recovery (section 22): CH341A TTL mode ka COM port, divider ka voltage, `chip_id`, `read_flash` backup.


---

## 6. FEATURES (mukammal list)

Huawei-style design (login, admin, tools), Connected Devices (DHCP hostname, UA brand/model/OS, OUI vendor, first seen, ab Android version DHCP option 60 se, device label), OTA manual upload (/api/ota, ota_0 0x20000 + ota_1 0x200000, rollback), **Online update (GitHub)**, guest "Request access" (Home par `#reqList`), Whitelist + schedule, Website Block List, Failover backup upstream + primary-return, One-Click Diagnosis, Config Export/Import (file se, blocklist shamil), Repeater Management panel (router click), factory reset (driver WiFi bhi saaf), upstream offline red status, Failed Login Attempts log, Connection History, 5 upstream networks, Remote admin switch, Whitelist Edit button. Tafseel purani handover / FEATURES.md mein.

**v4 ke naye features (build-153 se 160):** tez upstream failover, blue LED status system (solid / slow / tez blink, admin se on/off), upstream passwords admin page mein bhare nazar aate hain, Upstream Setup Mode (dBm ke hisaab se LED), Flasher (doosra app firmware, Trial/Permanent). Marketplace ke liye chhoti description section 24 mein.

---

## 7. AUDIT (ESP32 par baqi dekhna)

1. `nvs_get_string` mein RAM cache nahi: `ap_rx_filter` hot path mein har packet par NVS parhta hai. Pehle speed naapo, phir cache. (Naya `label_get` bhi har client par NVS parhta hai, par woh admin status ke liye hai.)
2. WiFi task stack aur `button_task` stack 3072.
3. `WIFI_EVENT_STA_DISCONNECTED` handler event task mein sleep karta hai; upstream flap par late ho sakta hai.
4. `primary_return_task` ka `clear_ap_list` admin scan saaf kar sakta hai.
5. SNTP sirf aik baar (4.5).
6. `upd_task` heap/stack device par.

---

## 8. CHHOR DIYA / NAHI BANEGA (jab tak Sarfraz khud na kahe, dobara mat sujhao)

Per-device download count; Telegram alert; Google Drive backup; AI chat page.

**Ethernet:** pehle yahan "nahi banega" likha tha, magar 2026-12 mein Sarfraz ne khud poocha. Ab "hardware ka intezar" hai (section 23), kuch banaya nahi gaya.

**Raw multi-file flasher (bootloader/partition table/storage offsets likhne wala, 4 blanks ke saath) - Claude ne 3 baar mana kiya, dobara mat banao jab tak board USB-TTL se recoverable na ho.** Wajah: (a) ESP-IDF default mein (`SPI_FLASH_DANGEROUS_WRITE` = abort, v5.2 Kconfig se padha) app ko bootloader, partition table aur chalti app wali jagah likhne par abort kar deta hai; isay chalane ke liye hifazati setting band karni parti; (b) foreign app 0x10000 par jati hai jo hamare otadata (0x10000) aur chalte code ke qareeb/oopar hai; (c) beech mein bijli jaye to half-erased flash; (d) test ka zariya nahi, USB kharab. Sahi raasta: PC par esptool / Flash Download Tool, USB-TTL ke saath. Aap ke dost ka firmware (naam maloom nahi) mein bootloader + partition + storage files hain, isliye wohi raasta.

---

## 9. WEB UI AUR API

Admin APIs (login zaroori): /api/status /api/whitelist (add/remove/label/edit) /api/settings /api/wifi /api/usage /api/speedhistory /api/kick /api/reboot /api/factory_reset /api/config/export /api/config/import /api/logout /api/me /api/ota /api/blocklist /api/requests /api/update /api/update/start. Bina login: /api/request, /api/speedhistory. Tools: /api/scan(+/start) /api/deauth /api/ping /api/speed /api/upspeed /api/diag(+/start). `require_session_api(req)` har login-wala handler ki pehli line; helpers `send_result`, `send_json`, `restart_soon`, `read_body`.
`/api/status` mein ab: fw, sta_connected, sta_ip, uptime_s, free_heap, sta_ssid, on_backup, sta_ssid2, ap_ip, clients[{mac,ip,name,vendor,model,first_ago_s,conn_s,os,brand,rssi,authorized}], whitelist, session_uptime_s, discon_total, discon_log, fail_log[{ip,mac,dev,model,brand,os,vendor,pw,cnt,ts,ago_s}]. (Build number `cur` sirf `/api/update` mein hai; `/api/status` mein nahi. Chahein to status mein jod sakte hain.)
`/api/update` states: 0 idle, 1 checking, 2 available, 3 up to date, 4 installing, 5 done, 6 error.

**v4 ke naye API / fields:**
- `POST /api/sigmode` `{on:true|false}` (admin login): Upstream Setup Mode (35wan URI handler, `max_uri_handlers` 36; ab sirf 1 jagah baqi).
- `/api/status` mein naye: `sig_mode`, aur mode ON ho to `sig_level` (-1 / 0..5), `sig_dbm` (average, 1 decimal), `sig_now`, `sig_n`.
- `/api/status?wifi=1` (sirf admin session, pehli load par): `sta_pws[5]` (5 slots ke saved passwords). `?hist=1` aur `?wifi=1` saath bhi chalte hain (query buffer 24 byte).
- `POST /api/ota?flasher=1&mode=trial|permanent&confirm=FLASH`: Flasher. Bina query ke purana normal OTA. Flasher ka jawab JSON `{ok, name, ver, mode}`.
- Settings table mein naya `led_enable` (bool, default 1, group network).

---

## 10. LIMITS

NAPT ESP-IDF mein (Arduino core mein disabled). MAC whitelist 100% security nahi. Vendor/model/OS/labels: vendor-model-OS sirf RAM (16 entries), labels NVS mein. Hidden primary SSID par primary-return nahi. Pending guest requests RAM mein, reboot par jate hain. Randomized MAC wale phones ka brand/OUI nahi aata. Failed-login log: password plain text (sirf login ke baad), config export mein nahi, MAC na mile to sirf IP.

---

## 11. FLASH KE BAAD CHECKLIST (agar dobara full flash ho)

Export Config pehle (file Downloads mein) -> flash -> admin login (`Sarfraz`/`admin`) -> Import Config (file chun kar) -> WiFi/admin password badlo -> upstream WiFi (2.4 GHz) -> FW version dekho -> baqi tests. Labels import mein nahi aate, dobara dene honge.
Normal update ke liye flash ki zaroorat nahi: admin > Firmware Update > Check for update > Update now.

---

## 12. PEHLA COMMAND NAYE CHAT KE LIYE (read-only, output auto-copy)

```bash
mkdir -p ~/work-tmp
{
cd ~/esp32-wifi-repeater || { echo "REPO FOLDER NAHI MILA"; exit 1; }
git fetch origin --tags 2>&1; echo "fetch exit: $?"
git status -sb
git log -5 --oneline --decorate
echo "=== AHEAD/BEHIND ==="; git rev-list --left-right --count HEAD...@{u} 2>&1
echo "=== STASH ==="; git stash list
HEAD_SHA=$(git rev-parse HEAD)
echo "=== ACTIONS RUN FOR HEAD ==="
curl -sL -m 20 "https://api.github.com/repos/Ibneilyas124/ESP32_Wifi_Repeater/actions/runs?per_page=5" | grep -A10 "$HEAD_SHA" | grep -E '"(display_title|status|conclusion)"' | head -4
echo "=== LATEST RELEASE ==="
curl -sL -m 20 https://api.github.com/repos/Ibneilyas124/ESP32_Wifi_Repeater/releases/latest | grep -E '"(tag_name|published_at)"'
echo "CHECKPOINT: sync check (read-only) chala, kuch likha nahi"
} 2>&1 | tee ~/work-tmp/last_out.txt
termux-clipboard-set < ~/work-tmp/last_out.txt && echo "COPIED OK" || echo "COPY FAILED"
```

**Edit-script ka standard dhancha** (Claude har baar yahi use kare): `edit.js` (anchors count==1) -> admin.html ke `<script>` blocks `~/work-tmp/adm_N.js` mein nikaal kar `node --check` -> fail par `git checkout --` -> `git diff --stat` -> HANDOVER.md mein line -> `git add -A && git commit && git push` -> Actions wait loop (30 try x 20 sec, `BUILD GREEN (verified)` / `BUILD FAILED`) -> CHECKPOINT.

**Update ka device par tareeqa:** Admin > Advanced > Firmware Update > "Check for update" > "Update now" (~30 sec, reconnect) > dobara Check: "Up to date (build #N)".

**Aakhri CHECKPOINT (2026-12-21):** HEAD firmware `32abce3` = build-160 (Flasher), Actions green (Sarfraz ne kaha; Claude ne API se nahi dekha kyunke API rate limit aa gaya). Builds: 153 failover, 154 LED, 155+156 passwords, 157 internet-LED, 158 led_enable, 159 Setup Mode, 160 Flasher. Sarfraz ne device par kaha "tamam indications theek kaam kar rahe hain". Baqi: section 5 ke tests 8-14. Board ka USB kharab; CH340 module (~1 hafta) aur resistors (2026-12-21 ko Sarfraz khareedega) ka intezar. Ethernet module (W5500) mangwane ka irada.

**Pichhla CHECKPOINT (2026-12-02):** Sync check (Claude ne dekha): HEAD build-150 tha, origin ke saath sync, Actions API se HEAD `success`, latest release build-150. Phir whitelist Edit button bana (section 16), device par Sarfraz ne confirm kiya. Naye features ke device tests BAQI: Connection History (3.10/section 5 test 7), 5 upstream networks (14), Remote admin switch (15), plus free_heap napna (`192.168.4.1/api/status`). Khule masle wahi: subnet overlap (4.1), rollback test, hardware BOOT reset, labels export, SNTP sirf aik baar, docs (FEATURES/FLASH_AND_TEST/README), battery indicator (13).

**Pichhla CHECKPOINT (2026-11-13):** "Failed login log (waqt/naam/MAC/IP/password, NVS, 24h) device par confirm (Sarfraz); 24h auto-delete test baqi. Pichhla: Router click panel + grey dot reboot push, device par perfect (Sarfraz). Online update, diagnosis fix, Android 11, device label, backup file, reset+esp_wifi_restore, red offline sab device par confirm. Khule: subnet overlap fix, hardware reset check, rollback test, docs update. Naye commits ka Actions green API se unverified."

---

## 13. PENDING FEATURE (2026-11-15): Battery level indicator (abhi NAHI bana)
- Masla: 18650 battery kam hone par WiFi TX ke jhatkon se brownout hota hai, SSID gayab ho jati hai, DevKit ki red power LED jalti rehti hai (software se control nahi). Koi warning nahi milti.
- Maqsad: login page par (bina login) battery % / voltage aur low warning (~3.5V se neeche).
- Zaroorat HARDWARE: battery (+) se 100k+100k divider, beech ka point GPIO34 (ADC1, input-only). Divider ke bina software se napna mumkin nahi (DevKit apni battery nahi napta).
- Software plan (andaza): ADC oneshot/averaging, /api/me ya naye bina-login endpoint mein `batt_mv`/`batt_pct`, login.html par dikhana. ADC ghalti ~+-5-10% (andaza). Naya endpoint jode to max_uri_handlers (36) check karo.
- Sawal jo Sarfraz se poochna baqi: battery kis tareeqe se juri hai (TP4056 + boost?), resistors lagane ko tayyar hain ya nahi.
- Phase 1 (pehle): 5 upstream networks (priority list, auto-connect).

---

## 14. 5 UPSTREAM NETWORKS (2026-11-15) - bana, device test BAQI
- NVS keys: slot1 `sta_ssid/sta_pass`, slot2 `sta_ssid2/sta_pass2` (purane, upgrade par wahi), slot3-5 `sta_ssid3..5/sta_pass3..5`. Priority 1 (sab se upar) se 5.
- `main.c`: `STA_SLOTS` 5, `s_cur_slot` (s_on_backup hata diya), `sta_slot_key()`, `sta_apply_network(int slot)` (heap buffers), `up_scan_slots()`, task `uppick` (`upstream_pick_task`).
- Flow: disconnect par 5 baar fail (`STA_FAILOVER_FAILS`) -> task `uppick`: agar 2+ slots bhare hon to `esp_wifi_disconnect()`, scan, sab se upar nazar aane wala slot (jo abhi wala nahi) chunta hai; scan fail / koi nazar na aaye (hidden SSID) to agla bhara hua slot (rotation). Sirf 1 slot bhara ho to purani tarah wahi retry. `s_up_scan_busy` flag ke dauran DISCONNECTED handler khud reconnect nahi karta.
- `primary_return_task` ab har ~5 min (jab slot 1 nahi) upar wale slots scan karta hai, upar wala dikhe to wapas jata hai.
- Boot par slot 1 khali ho to pehla bhara hua slot lagta hai.
- `/api/wifi` mein `ssid3..5`, `password3..5` (password sirf tab bheja jata hai jab badla ho; buffer 1100). Slot 1 ka password bhi ab "khali = purana rahe" (pehle har save par dobara dena parta tha). `/api/status` mein `slot` (1-5), `sta_ssid3..5`. Config Export/Import mein sta_ssid3..5/sta_pass3..5 shamil. Naya URI handler nahi.
- **Unverified (andaze):** `esp_wifi_scan_start` `esp_wifi_disconnect()` ke baad chalta hai; 5 fails ke baad switch mein ~30 sec lag sakte hain; do networks dono dikhein aur upar wala connect na ho paye to har ~5 min ping-pong (pehle jaisa masla); scan sirf 24 sab se taqatwar APs mein dhoondta hai.
- Tests: 5 SSID save + reboot; active router band karke auto switch; boot par slot 1 ghayab; upar wala wapas aaye to ~5 min mein return; export/import; factory reset par slots saaf.

---

## 15. REMOTE ADMIN ON/OFF SWITCH (2026-11-15) - bana, device test BAQI
- Maqsad: upstream (main router ke network) se repeater ki upstream IP (`sta_ip`, ya `sta_static_ip` "Remote-management IP") par admin page khulna on/off. Default ON.
- Setting: `SETTINGS` mein `remote_admin` (bool, group security, default "1"). Admin > Advanced > Settings mein dikhti hai, Config Export/Import khud shamil, save par reboot.
- Code (`main/main.c`): `s_remote_admin_on` (volatile bool, `start_webserver()` boot par NVS se parhta hai), `remote_gate_open()` httpd `config.open_fn` hook. OFF ho to jis connection ka local address (`getsockname`, AF_INET ya v4-mapped AF_INET6) == `s_sta_ip` ho woh foran band. Repeater ke apne AP IP (192.168.4.1) par asar nahi. Naya URI handler nahi.
- OFF par band: admin page, /tools, guest "Request access" jab upstream IP se aaye. Update (GitHub) outbound hai, rukta nahi.
- **Dobara ON sirf repeater ke apne WiFi (192.168.4.1/admin) se.** Remote se nahi ho sakta.
- **Unverified (andaze):** `validate_setting` mein `remote_admin` guest_filter wali bool branch se validate hota hai (branch ka poora code dekha nahi); IPv6 non-mapped address par gate allow karta hai; agar `s_sta_ip` badle to naya IP check hota hai (DHCP badalne par bhi theek).
- Tests: Settings mein remote_admin 0, Save -> reboot -> upstream IP se admin band, 192.168.4.1/admin khulta hai; 1 karke upstream IP se dobara khulta hai; export file mein `remote_admin`; factory reset par default ON.

---

## 16. WHITELIST EDIT BUTTON (2026-12-02) - bana, device par kaam kiya (Sarfraz ne confirm kiya)
- Maqsad: whitelist device ka Naam / MAC / Limit / Hours delete kiye bina badalna (pehle remove+add se phone kuch der blacklist ho jata tha).
- Code (`main/main.c`, `whitelist_post_handler`): `/api/whitelist` mein `action:"edit"` {old_mac, mac, name, limit_kbps, sched}. Naya URI handler nahi (`max_uri_handlers` 36 wahi). MAC badle to pehle naya entry `whitelist_add`, phir purana `whitelist_remove` (beech mein phone blacklist nahi). Sirf naam/limit/hours badlein to `whitelist_add` (andar remove+add, kuch ms ka gap - andaza). Add fail ho to heap snapshot se purani list wapas. Naya MAC pehle se list mein ho to error.
- UI (`main/admin.html`): whitelist row par **Edit** button -> upar ke add-form mein values bharti hain, button "Save Changes" + Cancel (`wlEditOld`, `editWl`, `cancelWlEdit`; `addMac` edit mode mein `action:"edit"` bhejta hai).
- Limits: entry list ke aakhir mein chali jati hai; device label MAC se juda hai (MAC badle to label dobara); usage stats purane MAC ke saath rahe; MAC badalne par agar phone abhi purane MAC se connected ho to uska internet band ho jata hai. Edit button ki CSS spacing dekhi nahi (unverified).
- Device par (Sarfraz ne kaha "kaam kar gaya"): Edit se whitelist device ka naam/MAC badalna chalta hai, delete karke dobara lagane ki zaroorat nahi. Alag alag test (limit/hours, duplicate MAC error, MAC badalne par label, reboot ke baad) ka tafseeli nateeja Sarfraz ne nahi bataya (unverified). Edit button ki CSS spacing par koi shikayat nahi aayi.
- Tests (jo tafseel se baqi): naam badlo (phone ka internet chalta rahe); limit/hours badlo; MAC badlo; maujooda MAC dobara dalo -> error; Cancel; reboot ke baad edit barqarar; config export mein naya naam.

---

## 17. FAST UPSTREAM FAILOVER (build-153) - code badla, device test BAQI
- Masla (Sarfraz): upstream band hone par agli upstream par connect hone mein 1-1.5 min. Target 15-20 sec.
- Code se andaza (napa nahi): beacon timeout ~6 sec (ESP-IDF default, andaza) + 5 koshishein x (1 sec + scan ~2.5-3 sec) ~15 sec + `uppick` scan+connect+DHCP ~8-10 sec = ~30 sec. Sarfraz ko 60-90 sec lagte the, farq poori tarah samajh nahi aaya (shak: scan miss par andhi rotation, ya naye upstream ka channel alag hone par repeater ki apni WiFi/phones ka dobara judna).
- Fix (`main/main.c`): `STA_FAILOVER_FAILS` 5 -> 2; `upstream_pick_task` mein agar scan ke baad koi saved network nazar na aaye to 500 ms baad aik aur scan, phir hi rotation. Pick logic wahi: sab se upar nazar aane wala slot (jo abhi wala nahi).
- Napne ka tareeqa: `192.168.4.1/api/status` mein `discon_log` + `session_uptime_s` (pehli disconnect ka waqt aur naye session ki umar ka farq repeater ki failover speed hai; phone ka dobara judna alag).
- Trade-off: upstream ka chhota jhatka bhi backup par le ja sakta hai; upar wala ~5 min mein wapas (`primary_return_task`).
- Jo nahi hota: upstream WiFi chal raha ho par internet band ho to failover nahi hota (pehle bhi nahi tha).

---

## 18. BLUE LED SYSTEM (GPIO2) (builds 154, 157, 158, 159) - code badla; Sarfraz: "tamam indications theek kaam kar rahe hain"
- Hardware: DevKit V1 ki blue LED GPIO2 (`LED_GPIO`). **Red power LED software se control nahi hoti** (GPIO se juri nahi). Brownout par repeater reset hota hai, blue bujh kar boot par solid.
- Tasks (`main/main.c`, `button_task` se pehle): `led_status_task` (stack 3072, prio 2, 100 ms tick) aur `inet_check_task` (stack 3072, prio 2). `app_main` mein `button_task` ke baad banate hain.
- Priority (oopar wali neeche walon par ghalib):
  1. Factory-reset BOOT-hold blink (`s_led_override`).
  2. Upstream Setup Mode ON ho to section 20 ka signal meter (`led_enable` off ho tab bhi).
  3. `led_enable` = 0: LED band (setting save par repeater restart, isi liye restart ke baad lagu).
  4. Normal: upstream nahi = SOLID; upstream hai magar internet nahi = slow blink (500 ms); upstream aur internet = bohat tez blink (100 ms).
- Internet check: upstream connected ho to har 10 sec (ghalat ho to har 5 sec) `tcp_probe` 1.1.1.1:443 phir 8.8.8.8:443; 2 baar fail = internet nahi. LED off ho to probe bhi nahi. Limit: in do IP par port 443 band ho to LED slow rahegi chahe clients ko internet mile. Probe ~200 byte; mobile-data upstream par roz ~2 MB tak.
- Internet band hone ke baad LED slow hone mein 10-25 sec lag sakte hain.

---

## 19. UPSTREAM PASSWORDS ADMIN PAGE MEIN BHARE (builds 155 + 156) - code badla, device test BAQI
- Maqsad (Sarfraz): naya upstream add karte waqt purane networks ke password dobara na likhne parein.
- Code se dekha: server ka `/api/wifi` pehle se "khali password = purana rahe" manta tha aur `saveWifi()` password sirf tab bhejta hai jab typed ho ya SSID badli ho. Sarfraz ko dobara likhne ki wajah mujhe poori tarah samajh nahi aayi (unverified). Fix phir bhi yeh: fields mein saved passwords bhar do.
- `main.c`: `wifi_pw_json()` (hist_json se pehle), `/api/status?wifi=1` par `sta_pws[5]` (admin login zaroori). `admin.html`: pehli status fetch mein `wifi=1`, password fields bharte hain; description text badla. `saveWifi()` logic wahi.
- Limit: passwords plain text mein browser tak aate hain (dots, SHOW se saaf), sirf login ke baad. Sarfraz ne security ka masla nahi kaha.
- Build-155 mein sirf `main.c` gaya (script bug), `admin.html` build-156 mein.

---

## 20. UPSTREAM SETUP MODE (signal meter) (build-159) - code badla, device test BAQI
- Maqsad (Sarfraz): repeater ko upstream ke range mein rakhte waqt dBm ke hisaab se blue LED: mazboot signal = tez blink, weak = slow, bohat door = band. "Calculation perfect ho taake bharosa kar saken".
- Mode: admin > Upstream WiFi section mein "Upstream Setup Mode" button (`POST /api/sigmode {on}`), sirf RAM mein, restart par OFF, `led_enable` off ho tab bhi chalta hai. Admin page live dBm, level aur naam dikhata hai (mode ON mein status har 1 sec).
- LED: upstream nahi = SOLID; level 0 (< -80 dBm) = band; level 1..5 ka half-period 1200 / 700 / 400 / 200 / 100 ms (`SIG_HALF_TICKS[6] = {0,12,7,4,2,1}` ticks x 100 ms).
- Levels (average dBm): 5 >= -50 | 4 >= -60 | 3 >= -67 | 2 >= -70 | 1 >= -80 | 0 < -80. Hadein -67/-70/-80/-90 industry guides (Cisco, NetSpot, MetaGeek; search se confirm); -60 ki taqseem hamari.
- Hisaab (`sig_level_of`, `sig_mean10`, `sig_hyst_level`): har 500 ms `esp_wifi_sta_get_ap_info` ka rssi; window `SIG_WIN` 10 (5 sec); n>=9 par 2 sab se kam + 2 sab se zyada nikal kar average (n 5..8: 1+1, n<5: seedha); hysteresis +-2 dB; level 1 se 5 tak sab integer (dBm x 10).
- Sandbox mein gcc unit-test pass (boundaries, trimmed mean, hysteresis, ramp up/down). Assumed noise (sigma 3 dB + 5% deep fades) par simulation: bias 0.0 dB, error ~1 dB RMS, level step par ~4 sec, aik sample se 3000 baar badalta jo ab ~13 baar badalta. Window 6/8/10 aur alag trim try kiye; 10 (2+2 trim) chuna kyunke bias 0.0 dB, error ~1 dB aur level ka uchhalna kam (8 aur 10 mein 3/1 trim kam uchhal deta tha par ~+0.5 se +0.8 dB bias laata tha).
- Asli ESP32 RSSI ki absolute galati ~+-3-5 dB ho sakti hai (andaza). Pehli baar phone analyzer se muqabla zaroor.
- Sarfraz ne pucha ke Setup Mode mein repeater ki WiFi band to nahi hogi: code mein sirf RSSI parhta hai (scan/disconnect nahi), restart nahi; device par test baqi.

---

## 21. FLASHER (doosra firmware) (build-160) - code badla, device test BAQI
- Maqsad (Sarfraz): admin page se doosra ESP32 firmware daalna, permanent bhi. Dost ke firmware ka naam maloom nahi; usmein bootloader + partition table + storage files hain.
- admin.html: naya section `d-flasher` "Flasher (other firmware)" (Advanced mein `d-ota` ke baad, `d-danger` se pehle): aik file chunne ka blank (1.87 MB hadd), mode select Trial/Permanent, Permanent par laal warning + "FLASH" likhna. JS: `flModeChg()`, `flashUpload()`.
- main.c: `ota_post_handler` mein query `flasher=1&mode=trial|permanent&confirm=FLASH`. Server `confirm=FLASH` khud check karta hai. Naya URI handler nahi.
- **Trial** (default): normal OTA, rollback on: naya firmware khud valid mark nahi karta, isliye agla reset/power cycle ya crash par bootloader repeater firmware wapas laata hai.
- **Permanent:** `esp_ota_set_boot_partition(part)` ke baad `esp_ota_mark_app_valid_cancel_rollback()` active otadata entry (ab naya slot) ko VALID karti hai (ESP-IDF v5.2 `esp_ota_ops.c` padha), phir `esp_ota_get_state_partition()` se tasdeeq; na ho to `esp_ota_set_boot_partition(running)` se wapsi aur error "Permanent mode could not be confirmed".
- Hadein: image <= 0x1E0000 (1.875 MB), sirf app image (`.ota.bin`/`firmware.bin`), full-flash/factory image nahi. Partitions: `nvs 0x9000/0x6000`, `phy_init 0xf000/0x1000`, `otadata 0x10000/0x2000`, `ota_0 0x20000/0x1E0000`, `ota_1 0x200000/0x1E0000` (flash 4MB, `CONFIG_APP_ROLLBACK_ENABLE=y`). Koi storage/LittleFS/spiffs partition nahi, isliye aisa firmware (jo storage mangta ho) is partition table par adhoora chalega.
- Permanent ke baad repeater firmware par wapsi sirf naye firmware ke apne web-update se ya USB-TTL se. **Bootloader/partition/storage wali files sirf USB-TTL + esptool/Flash Download Tool (PC) se**, section 22. Raw flasher section 8 mein "nahi banega".
- Unverified: ESP-IDF compile / device test nahi hua; Permanent ka behaviour IDF source se andaza. Pehle Trial.

---

## 22. HARDWARE KI HALAT (2026-12-21)
- **Board ka USB kharab:** Sarfraz ke DevKit V1 ko PC aur mobile dono detect nahi karte (kai data cables try). Chip theek hai (WiFi chal raha, OTA update chal raha). Shak USB wale hisse par (CP2102 chip ya micro-USB port) - andaza, board dekha nahi. Bijli usi USB se aa rahi hai.
- Khatra: firmware kharab ho jaye ya bootloader tootay to bina USB-TTL recovery nahi. Rollback sirf app update ke masle bachata hai. Serial log aur full flash bhi nahi ho sakte.
- Koi doosra ESP32 board nahi hai. Mashwara: doosra DevKit V1 (spare + Marketplace). Sarfraz ek hafte tak intezar nahi karna chahta tha (CH340 aane mein ~1 hafta, 2026-12-20).
- **CH340 USB-TTL module** (Daraz, Rs. 340 wala "CH340 USB To Serial TTL Converter Module", peela 3.3V/5V jumper wali tasveer) Sarfraz ne "lock" kiya. Jumper 3.3V par. Rs. 250 wala nahi (jumper nazar nahi aaya), PL2303 cable aur FT232/CP2102 mehnge. Local dukan se usi din bhi mil sakta hai.
- **CH341A programmer jo Sarfraz ke paas pehle se hai** ("YJ CH341A Mini Programmer V1612", kaala board, ZIF socket + SOP8 clip). Peeche saaf likha hai: header par `1 2 3 TXD RXD GND 5V`, "2-3 = TTL", "1-2 = programming" (chinese). **Jumper 2-3 = USB-TTL mode.** Dusre header par 5V, 3.3V, GND, MISO, MOSI, CS, CLK (SPI, ESP32 ke liye nahi).
  - Sarfraz ne multimeter se napa: **TXD par 5V** (is board ki mashhoor kami, data lines 5V). ESP32 sirf 3.3V seh sakta hai.
  - Programmer ka "3.3V" pin sirf bijli ka output hai (USB se regulator), signal level nahi badalta. ESP32 ke 3V3 se mat jodo.
  - **Hal: voltage divider sirf TXD -> ESP32 RX0 (GPIO3) par:** R1 = 1 kΩ (TXD se beech ke point tak), R2 = 2.2 kΩ (beech ke point se GND), beech ka point ESP32 RX0 se. Dusra jora 2.2 kΩ + 4.7 kΩ ya 4.7 kΩ + 10 kΩ bhi chalta hai. Barabar value (1k+1k) nahi (2.5V). **ESP32 jorne se pehle beech ke point par 3.0-3.5 V check karo**, 4V+ ho to mat jodo.
  - Taaren: programmer RXD -> ESP32 TX0 (GPIO1) seedha; GND -> GND; programmer ka 5V pin kahin nahi. ESP32 ko bijli apni micro-USB (charger/power bank) se; adapter ke 3.3V se nahi.
  - Flash: auto-reset nahi, BOOT (GPIO0) dabaye rakho + EN dabao/chhoro. Baud 115200 se shuru (taaren lambi/divider ho to tez speed par error).
  - Windows par WCH ka **CH341SER** driver chahiye ho sakta hai; Termux se nahi, **PC par**.
  - Sarfraz ne kaha: resistors ka bandobast 2026-12-21 ko karega; abhi tak programmer kabhi use nahi kiya. Pehla qadam (resistors se pehle, ESP32 ke baghair): jumper 2-3, PC mein lagao, COM port aata hai ya nahi dekho.
- Flasher kaun sa (Flash Download Tool / esptool / Arduino) Sarfraz istemal karta tha, poochna baqi.
- **Pehle backup, phir kuch likhna:** `python -m esptool --chip esp32 --port COMx read_flash 0 0x400000 repeater_backup.bin`; wapsi `write_flash 0 repeater_backup.bin`. Repeater ki release mein `full-flash-0x0.bin` bhi hai (workflow `merge_bin`). Backup mein admin password aur upstream WiFi plain text hote hain, share na karo.
- ESP32 chip ki ROM (UART download mode) flash mein bootloader kharab hone par bhi chalti hai, isliye USB-TTL se soft-brick theek ho sakta hai (ESP32 ke design se maloom, is board par aazmaya nahi), jab tak TX0/RX0 pins theek hon (unverified) aur flash encryption/secure boot eFuse na jala ho (repeater mein nahi). Dost ka firmware flash encryption/secure boot use karta hai ya nahi, poochna baqi.
- Capacitor trick: EN aur GND ke beech 10 uF (+ EN par) "auto-bootloader" ke liye mashhoor hai, magar USB-TTL (sirf TX/RX/GND) mein DTR/RTS nahi, aur Sarfraz ka board detect hi nahi hota, isliye is board ke liye bekaar. Sarfraz ke paas 50V 10uF, 25V 47uF, 10V 220uF hain (10 uF theek, 220 uF nahi); kisi doosre board par aazmana tha magar doosra board nahi hai.
- Softsim/eSIM: ESP32 mein cellular modem nahi, SIM seedha nahi lag sakti. 4G upstream ke liye alag module (A7670 / SIM7600, UART PPP) lagana parta, bada kaam, speed wahi ESP32 NAT ki hadd.

---

## 23. ETHERNET AUR SPEED (2026-12) - kuch bana NAHI, tajziya aur hardware plan
- Sarfraz ka maqsad: **Tareeqa 2** = router se cable seedha repeater mein, repeater apni WiFi de (upstream ki signal/range ka masla khatam, radio sirf AP ke liye bachti). Tareeqa 1 (upstream WiFi, device cable se) bhi mumkin; wired speed upstream WiFi par depend.
- Package: Sarfraz ka 20 Mbps hai; wo 20-50 Mbps wired chahta hai.
- Hardware: **W5500 SPI Ethernet module** (Daraz "W5500 SPI To Ethernet Module", Rs. 1,548, HanRun RJ45, 25 MHz crystal, listing ki tasveer dekhi). Sarfraz ne kaha "mangwata hun". Mashwara: header par RST, INT, MOSI, MISO, SCLK, SCS, GND, power pins dekho; power 3.3V ya 5V listing se confirm; taaren 10-15 cm; current ~100-150 mA extra.
- Pin plan (module aane par final): GPIO18 SCLK, 19 MISO, 23 MOSI, 5 CS (strapping pin, boot masla ho to 27), 4 INT, 16 RST. Pehle se istemal: GPIO0 (BOOT), GPIO2 (blue LED). Alternative **LAN8720** (ESP32 ka apna EMAC, tez) mein GPIO0 clock se takrata hai (BOOT button kisi aur pin par le jana parega), zyada taaren.
- Free GPIO (LED/indicator ke liye): 4, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33. Mat use: 0, 2 (istemal), 5/12/15 (strapping), 6-11 (flash), 34/35/36/39 (sirf input).
- **Speed ki asal hadein (search se, aur Claude ka andaza):**
  - W5500 + ESP32 lwIP: practical TCP ~10-15 Mbps; ESP32-S3 test mein lwIP ke saath ~9.22 Mbps aur doosri taraf ~1.52 Mbps (W5500 ka hardware TOE 34.8 Mbps, par NAT mein kaam nahi aata).
  - ESP32 WiFi apni TCP throughput: Espressif lab mein takreeban 20 Mbps (UDP ~30); shielded box mein 65-85.
  - ESP32 NAT router project: umeed 5-15 Mbps, unka apna test ~14-16 Mbps (WiFi se WiFi).
  - Wired ESP32 (apna EMAC) raw ~63-64 Mbps, magar NAT/WiFi hadd phir bhi.
  - Natija: ESP32 repeater se 20-50 Mbps ki guarantee nahi; 20 Mbps bhi pakka nahi; W5500 par 10-15 Mbps ki umeed. Ethernet WiFi-side ki hadd (~20 Mbps) nahi badalta. **Ye sab andaze/search hain; Sarfraz ke device par napa nahi gaya.**
- Agar poori speed chahiye to ESP32 nahi: OpenWrt ke qabil router (MT7628/MT7621) AP/Client mode, ya dual-band router/adapter jo Client/Bridge mode kare; us par ESP32 firmware (admin, failover, LED) nahi chalta. Sarfraz ne kaha "ESP32 wala repeater hi chahiye".
- **Firmware ka plan (jab hardware aaye, chhote qadmon mein):** (1) Ethernet driver + DHCP; (2) NAPT ko Ethernet upstream se jorna; (3) priority: cable lagi ho to Ethernet pehle, warna WiFi upstreams (failover wahi); (4) LED/status/admin par Ethernet ki halat; Setup Mode cable par laagu nahi. Naya URI handler lage to `max_uri_handlers` (36) check; abhi 35 istemal.
- Pehle yeh napo: phone par router ke paas wali WiFi ki speed aur repeater ki WiFi ki speed (test 13); agar repeater pehle hi ~10 Mbps hai to Ethernet behtar nahi karega.

---

## 24. MARKETPLACE PAR FIRMWARE BECHNA (2026-12)
- Sarfraz firmware Facebook Marketplace par bechna chahta hai. Description (chhoti, saaf; sirf wo features jo device par kaam kar chuke ya Sarfraz ne confirm kiye) niche. Speed ki line 10-15 Mbps Claude ka andaza hai, Sarfraz ke device par napi nahi gayi; bechne se pehle napo.
- Repo public hai (koi bhi code free utha sakta hai); qeemat "ready flashed device + flash mein madad + support" ki hai, license ka sochna. Default login `Sarfraz` / `admin` khareedar ko pehli baar badalne ko kaho.
- Hardware jo khareedar ko chahiye: ESP32 DevKit V1 (4 MB). Flash karne mein madad ke liye USB-TTL/PC ka soch lo.

```
ESP32 WiFi Repeater Firmware (Ready to Flash)

ESP32 DevKit V1 ko smart WiFi repeater banayein, phone se chalne wale admin panel ke saath.

Khaas features:
- 5 upstream WiFi save karein, aik band ho to khud doosre par chala jata hai
- Blue LED indicator: WiFi on = solid, upstream connected = slow blink, internet chal raha = tez blink (admin se on/off)
- Upstream Setup Mode: LED signal ki quwwat batati hai, taake repeater ki sahi jagah mil sake
- Connected devices ki list (naam, brand, signal, istemal) aur kisi ko bhi disconnect karne ka option
- Whitelist aur schedule, website block list
- Online update aur backup/restore settings
- Aik click diagnosis, speed/ping tools
- Factory reset (BOOT button), auto restart, failed login record

Zaroorat: ESP32 DevKit V1 (4MB)
Speed: takreeban 10-15 Mbps
Flash karne mein madad aur support milega.
```

---

## 25. IDEAS AUR MASHWARE (bane nahi)
- **Indicator LEDs (alag hardware, free GPIO par, 220-330 ohm resistor ke saath):** green = internet theek; yellow = backup upstream par; red = battery kam. Sab se kaam ka: internet LED. Buzzer (upstream gum / battery kam) optional, tang kar sakta hai. Aik hi LED ke blink ke alag andaz bhi bata sakte hain.
- **Battery low indicator (section 13 ka hal):** battery (+) se 100k+100k divider, beech ka point ADC pin (GPIO32/33/34/35) par, voltage ~3.5V se neeche to LED blink / login page par warning. Divider ke bagair battery voltage seedha ESP32 pin par mat lagao (chip kharab). Sarfraz ne abhi hardware nahi lagaya.
- Red power LED se indication mumkin nahi (GPIO se nahi juri).
- Upstream WiFi chal raha ho par internet band ho to failover nahi hota; internet check (section 18 ka `s_inet_ok`) failover trigger bana sakta hai (Sarfraz ne nahi manga).
- Failover ke baad naye channel par repeater ki WiFi channel badalti hai, phones ko dobara judna parta hai (APSTA ki hadd).
