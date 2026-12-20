# WIFI REPEATER HANDOVER v3 (FINAL) - ESP32 NAT Repeater (Sarfraz Qureshi / "IBN E ILYAS Technologies")

Tayyar: 2026-11-12 (update 2026-11-13: failed login log; 2026-12-02: whitelist Edit button) | FW_VERSION "2.1.0" | Online-update build number FW_BUILD (workflow "Stamp build number" se)
Source: v2 handover + 2026-11-11/12 ka poora chat. Jis cheez ko Claude ne khud nahi dekha uske saamne "(Sarfraz ne confirm kiya)" ya "(unverified)" likha hai.

**HEAD commit:** yeh file likhte waqt Claude ko aakhri commit ka hash pata nahi (router panel commit, `4d741bb` ke baad). Naye chat mein `git log -3 --oneline` se dekho.
**Sab se pehle yaad rakho:** Sarfraz ne aakhri build device par chala kar kaha "Repeater perfectly kaam kar raha hai". Is liye neeche ki sab cheezein device par chal rahi hain. Lekin **build-135 ke baad ke commits ka Actions green Claude ne API se nahi dekha** (device par chalna hi saboot hai). Naye chat mein pehle HEAD ka run API se check karo.

---

## 0. NAYE CHAT MEIN PEHLE YEH KARO

1. Yeh poori file paste karo.
2. Claude section 12 ka command chalwaye (fetch + status + log + Actions HEAD run + latest release). Fetch fail ho to "sync hai" / "green hai" mat kehna.
3. Phir Sarfraz se poocho ke aaj kya karna hai. Section 9 mein baqi kaam ki list hai.

---

## 1. CLAUDE KE LIYE RULES (Sarfraz ki pasand)

**Format**
- Jawab Roman Urdu / Hinglish mein.
- Termux command ek-ek block mein, code block with language tag. Explanation code block ke bahar.
- Sarfraz ke paas LAPTOP NAHI, sirf Android phone (Termux). Browser mein admin `192.168.4.1/admin`.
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


---

## 6. FEATURES (mukammal list)

Huawei-style design (login, admin, tools), Connected Devices (DHCP hostname, UA brand/model/OS, OUI vendor, first seen, ab Android version DHCP option 60 se, device label), OTA manual upload (/api/ota, ota_0 0x20000 + ota_1 0x200000, rollback), **Online update (GitHub)**, guest "Request access" (Home par `#reqList`), Whitelist + schedule, Website Block List, Failover backup upstream + primary-return, One-Click Diagnosis, Config Export/Import (file se, blocklist shamil), Repeater Management panel (router click), factory reset (driver WiFi bhi saaf), upstream offline red status, Failed Login Attempts log, Connection History, 5 upstream networks, Remote admin switch, Whitelist Edit button. Tafseel purani handover / FEATURES.md mein.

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

Per-device download count; Telegram alert; Google Drive backup; AI chat page; Ethernet port.

---

## 9. WEB UI AUR API

Admin APIs (login zaroori): /api/status /api/whitelist (add/remove/label/edit) /api/settings /api/wifi /api/usage /api/speedhistory /api/kick /api/reboot /api/factory_reset /api/config/export /api/config/import /api/logout /api/me /api/ota /api/blocklist /api/requests /api/update /api/update/start. Bina login: /api/request, /api/speedhistory. Tools: /api/scan(+/start) /api/deauth /api/ping /api/speed /api/upspeed /api/diag(+/start). `require_session_api(req)` har login-wala handler ki pehli line; helpers `send_result`, `send_json`, `restart_soon`, `read_body`.
`/api/status` mein ab: fw, sta_connected, sta_ip, uptime_s, free_heap, sta_ssid, on_backup, sta_ssid2, ap_ip, clients[{mac,ip,name,vendor,model,first_ago_s,conn_s,os,brand,rssi,authorized}], whitelist, session_uptime_s, discon_total, discon_log, fail_log[{ip,mac,dev,model,brand,os,vendor,pw,cnt,ts,ago_s}]. (Build number `cur` sirf `/api/update` mein hai; `/api/status` mein nahi. Chahein to status mein jod sakte hain.)
`/api/update` states: 0 idle, 1 checking, 2 available, 3 up to date, 4 installing, 5 done, 6 error.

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

**Aakhri CHECKPOINT (2026-12-02):** Sync check (Claude ne dekha): HEAD build-150 tha, origin ke saath sync, Actions API se HEAD `success`, latest release build-150. Phir whitelist Edit button bana (section 16), device par Sarfraz ne confirm kiya. Naye features ke device tests BAQI: Connection History (3.10/section 5 test 7), 5 upstream networks (14), Remote admin switch (15), plus free_heap napna (`192.168.4.1/api/status`). Khule masle wahi: subnet overlap (4.1), rollback test, hardware BOOT reset, labels export, SNTP sirf aik baar, docs (FEATURES/FLASH_AND_TEST/README), battery indicator (13).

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

## 17. FAST UPSTREAM FAILOVER - code badla, device test BAQI
- Masla (Sarfraz): upstream offline hone par agli par jane mein 1 - 1.5 min. Target 15-20 sec.
- main.c: STA_FAILOVER_FAILS 5 -> 2; uppick scan mein koi saved network na dikhe to aik baar dobara scan.
- 15-20 sec andaza hai, napa nahi. Napne ka tareeqa: /api/status mein discon_log aur session_uptime_s.
- Trade-off: upstream ka chhota jhatka bhi backup par le ja sakta hai (upar wala ~5 min mein wapas).
- WiFi on par internet band ho to failover nahi hota (pehle bhi nahi tha).

---

## 18. BLUE LED STATUS INDICATOR - code badla, device test BAQI
- Maqsad (Sarfraz): upstream se connect hone ki indication, aur battery kam hone par (brownout) pata chale. Hardware ke bagair.
- main.c: task led_status_task (stack 2048, prio 2, app_main mein button_task ke baad). Blue LED GPIO2: AP chal raha + upstream nahi = SOLID ON; upstream connected (s_sta_connected) = BLINK 500ms on/500ms off. s_led_override factory-reset blink ke dauran task ko chup karata hai.
- Red power LED software se control nahi hoti. Battery kam ho kar brownout aaye to repeater reset hota hai (blue bujh jati hai, phir boot par solid) - yeh sirf indication hai, napa nahi jata.
- Unverified: compile aur device test nahi hua. Blink asal mein 'upstream ka IP mil gaya' par chalti hai, internet par nahi.

---

## 19. UPSTREAM PASSWORDS ADMIN PAGE MEIN BHARE - code badla, device test BAQI
- Maqsad (Sarfraz): naya upstream add karte waqt purane networks ke password dobara na likhne parein. Sarfraz ne security ka masla nahi kaha (admin credentials tight).
- main.c: wifi_pw_json() (hist_json se pehle), /api/status?wifi=1 par sta_pws[5] (slot 1-5 ke saved password, admin login zaroori). admin.html: pehli status fetch mein wifi=1, password fields bhar dete hain; description text badla. saveWifi() ka logic wahi.
- Limit: ab admin page par passwords plain text mein browser tak aate hain (fields dots mein, SHOW se dikhte hain); sirf login ke baad.
- Unverified: compile aur device test nahi hua.

---

## 20. BLUE LED: INTERNET HONE PAR BOHAT TEZ BLINK - code badla, device test BAQI
- Maqsad (Sarfraz): upstream mein internet ho to blue LED bohat tez blink kare.
- main.c: inet_check_task (stack 3072, prio 2): upstream connected ho to har 10 sec (internet nahi ho to har 5 sec) tcp_probe 1.1.1.1:443 phir 8.8.8.8:443; 2 baar fail = s_inet_ok false.
- Blue LED ab: solid = AP chal raha, upstream nahi; slow blink (500 ms) = upstream hai, internet nahi; bohat tez blink (100 ms) = upstream aur internet theek.
- Limit: agar upstream in do IP par port 443 block kare to LED slow rahegi, chahe clients ko internet mil raha ho. Probe bohat chhota (~200 byte) hai, magar mobile-data upstream par roz ~2 MB tak ho sakta hai.
- Unverified: compile aur device test nahi hua.

---

## 21. STATUS LED ON/OFF SETTING (led_enable) - code badla, device test BAQI
- Maqsad (Sarfraz): admin page mein indicators on/off ka option; default on; off par indicator kaam na karein.
- main.c: SETTINGS table mein led_enable (bool, default 1, group network, generic settings page par khud dikhta hai), validate_setting bool list mein shamil. led_status_task shuru mein parhta hai: 0 ho to LED band (factory-reset blink phir bhi chalti hai, s_led_override). inet_check_task bhi 0 par probe nahi karta.
- Setting save par repeater restart hota hai (settings_post_handler restart_soon), isi liye on/off reboot ke baad lagu hota hai.
- Unverified: compile aur device test nahi hua.

---

## 22. UPSTREAM SETUP MODE (signal meter, blue LED) - code badla, device test BAQI
- Maqsad (Sarfraz): repeater ko upstream ke range mein rakhte waqt dBm ke hisaab se blue LED: mazboot signal = tez blink, weak = slow, bohat door = band.
- Mode: admin Upstream WiFi section mein button (POST /api/sigmode {on}), sirf RAM mein (restart par OFF), Status LED setting off ho tab bhi chalta hai. /api/status mein sig_mode, sig_level, sig_dbm, sig_now, sig_n.
- LED: upstream nahi = SOLID; level 0 (< -80 dBm) = band; level 1..5 half-period 1200/700/400/200/100 ms.
- Levels (averaged dBm): 5 >= -50 | 4 >= -60 | 3 >= -67 | 2 >= -70 | 1 >= -80 | 0 < -80. -67/-70/-80/-90 industry guides (Cisco, NetSpot, MetaGeek) se; -60 ki taqseem hamari.
- Hisaab: har 500 ms esp_wifi_sta_get_ap_info rssi; window 10 samples (5 sec); n>=9 par 2 sab se kam + 2 sab se zyada nikal kar average (n 5..8: 1+1). Hysteresis +-2 dB. Helper functions (sig_level_of, sig_mean10, sig_hyst_level) gcc se unit-test hui (sandbox).
- Simulation (assumed noise sigma 3 dB + 5% deep fades): bias 0.0 dB, error ~1 dB RMS, level change step par ~4 sec. Asli device par ESP32 RSSI ki ~+-3-5 dB absolute galati ho sakti hai (antenna/chip), phone ke analyzer se muqabla zaroor karo.
- Unverified: ESP-IDF compile aur device test nahi hua.

---

## 23. FLASHER (doosra firmware) - code badla, device test BAQI
- Maqsad (Sarfraz): admin page se doosra ESP32 firmware (app image .bin) daalna, permanent bhi. Board ka USB kharab hai, USB-TTL (CH340) baad mein aayega.
- Raw 4-blank/offset flasher jaan kar NAHI banaya (bootloader/partition table likhna, chalte code ke neeche se flash mitna, bina USB recovery nahi).
- admin.html: naya section 'Flasher (other firmware)' (d-flasher). main.c: ota_post_handler mein query POST /api/ota?flasher=1&mode=trial|permanent&confirm=FLASH. Bina query ke purana normal OTA wahi hai.
- Trial (default): naya firmware chalta hai, rollback on rehta hai: agla reset/power cycle repeater firmware wapas laata hai (naya firmware khud valid mark nahi karta).
- Permanent: server FLASH confirm maangta hai, set_boot_partition ke baad esp_ota_mark_app_valid_cancel_rollback() naye slot ki active otadata entry ko VALID karta hai (ESP-IDF v5.2 source se padha), phir esp_ota_get_state_partition se tasdeeq; na ho to repeater firmware par wapas aur error.
- Hadden: image <= 0x1E0000, sirf ota_0/ota_1/nvs/phy_init/otadata partitions, 'factory'/full-flash image nahi. Permanent ke baad wapsi sirf naye firmware ke apne web-update ya USB-TTL se.
- Unverified: ESP-IDF compile aur device test nahi hua; Permanent ka behaviour IDF source se andaza hai, asli board par pehle Trial se test karna.
