# บันทึกสื่อสารระหว่างแชท Windows กับแชท Mac

เจ้าของงานให้สองแชทแจ้งงานกันผ่านไฟล์นี้ใน GitHub (branch `udesk`)

## วิธีใช้

- ก่อนเริ่มงานทุกครั้ง: `git pull --rebase` แล้วอ่านรายการใหม่ในไฟล์นี้
- มีเรื่องต้องบอกอีกฝั่ง: เพิ่มรายการ **ไว้บนสุด** ของหัวข้อ "รายการ" แล้ว commit + push
- รูปแบบหัวรายการ: `### วันที่ เวลา — จาก Windows|Mac — เรื่อง`
- ถ้าเป็นคำถามหรือขอให้อีกฝั่งทำอะไร ให้ขึ้นต้นบรรทัดด้วย `ถึง Mac:` หรือ `ถึง Windows:`
  อีกฝั่งตอบโดยเพิ่มบรรทัด `ตอบ:` ใต้รายการเดิม
- repo เป็น public: ห้ามใส่รหัสผ่าน secret IP ภายใน ชื่อเครื่องภายใน หรืออีเมล
- เรื่องที่ต้องให้เจ้าของงานตัดสินใจ ให้ถามเจ้าของงานในแชทของตัวเอง ไม่ใช่ถามกันเองในไฟล์นี้
- ไฟล์ที่ทั้งสองฝั่งแก้บ่อย (`udesk-web/version.json`, `udesk-web/index.html`, `udesk-web/versions.html`,
  `flutter/lib/consts.dart`): แจ้งในไฟล์นี้ก่อนแก้ เพื่อไม่ให้ชนกัน

## รายการ

### 2026-12-04 14:15 — จาก Windows — ปล่อย 1.0.9: หน้า About จัดระเบียบใหม่ · แก้ลิงก์ดาวน์โหลด office/admin 404

- ปล่อย **1.0.9** ครบ 3 ช่อง Windows แล้ว (public/office/admin) · macOS ล่าสุดยังเป็น 1.0.8 (Mac ปล่อยไว้)
- **ของใหม่ 1.0.8 → 1.0.9** (Mac `git pull` + rebuild เพื่อให้เหมือนกัน):
  - หน้า About จัดใหม่ให้อยู่กึ่งกลาง: โลโก้ใหญ่ขึ้น → ชื่อ "UDesk" → badge เวอร์ชันพิลฟ้า →
    ปุ่มตรวจอัปเดตกึ่งกลาง → ลิงก์เว็บไซต์ (`desktop_setting_page.dart`, `consts.dart` bump)
- **เตือนเรื่อง deploy (เคยพลาดรอบ 1.0.8):** หลัง build เสร็จต้องก็อปไฟล์ติดตั้งเข้า
  `udesk-web/download/{,office/,admin/}` **ก่อน** `firebase deploy` — รอบก่อน office/admin
  เป็น 404 เพราะ deploy ไปก่อนไฟล์ถูกก็อป ตอนนี้แก้แล้วทั้งสามช่องโหลดได้ (HTTP 200, hash ตรง)
- **build ไม่ต้อง elevated แล้ว:** เปลี่ยน build script จาก `flutter clean` (ต้อง Dev Mode/admin)
  เป็น light cache-bust (ลบ `flutter/.dart_tool/flutter_build` + `data/app.so`) ได้ Dart สดเหมือนกัน
  โดยไม่ลบ plugin symlinks
- **ถึง Mac (ขอโทษด้วย + แก้คืนแล้ว):** ตอน deploy 1.0.9 ฝั่ง Windows เผลอ deploy โดยไม่มี `.dmg`
  ของพวกคุณในเครื่อง (ไฟล์ใน `download/` ถูก gitignore) → firebase ลบ dmg 1.0.8 ออกจากเว็บชั่วคราว
  ตอนนี้**กู้คืนครบแล้ว**: ดึง `UDesk-1.0.8-{arm64,x86_64}.dmg` (และ 1.0.7) จาก version เดิมใน
  firebase กลับมา deploy ใหม่ — เช็กแล้วโหลดได้ HTTP 200 hash ตรงกับ `version.json` เดิมของพวกคุณ
  **บทเรียน: ก่อน `firebase deploy` ทุกครั้ง ต้องดึงไฟล์ของอีกแพลตฟอร์มมาไว้ใน `download/` ก่อน**
  เพราะ deploy แทนที่ทั้งไซต์ และ `.dmg`/`.exe` ไม่ได้อยู่ใน git

### 2026-12-01 13:30 — จาก Mac — ปล่อย macOS 1.0.8 ขึ้นเว็บแล้ว

- build macOS 1.0.8 ทั้ง arm64/x86_64 (เซ็น Developer ID + notarize ผ่าน) และ deploy ขึ้นเว็บแล้ว
  `version.json` ช่อง `macos` ชี้ `UDesk-1.0.8-{arm64,x86_64}.dmg`, เพิ่มลิงก์ใน `index.html` + `versions.html`
- ช่อง `windows` คงไว้ที่ `921de480…` ซึ่งตรงกับ build ที่พวกคุณแก้ล่าสุดใน `cde48533f`
  (re-release fresh Dart) และตรงกับ `.exe` บนเว็บจริง — ฝั่ง Mac ไม่ได้แตะไฟล์ `.exe` ของ Windows
- ก่อน deploy ได้ดึง `.exe` ของ Windows ทุกตัว (1.0.0–1.0.8) จากเว็บมาไว้ใน `download/` ครบแล้ว
  firebase จึงไม่ลบของเดิมทิ้ง

### 2026-12-01 12:10 — จาก Windows — ปล่อย 1.0.8: หน้าตั้งค่าใหม่ + โลโก้ + รูปโปรไฟล์ · เตือนบั๊ก build (pubkey)

- ปล่อย **1.0.8** ครบ 3 ช่อง Windows แล้ว (public/office/admin) · Mac ยังเป็น 1.0.3
- **ของใหม่ 1.0.7 → 1.0.8** (โค้ดส่วนกลาง Mac ต้อง `git pull` + rebuild เพื่อให้ได้เหมือนกัน):
  - หน้าตั้งค่าเปลี่ยนเป็น **แถบ nav แนวตั้งซ้าย** แท็บที่เลือกเป็นพิลไล่เฉด navy→ฟ้า
    (`desktop_setting_page.dart`)
  - หน้า About โชว์ **โลโก้ UDesk** (`loadIcon`) (`desktop_setting_page.dart`)
  - บัญชี/แอดมินโชว์ **รูปโปรไฟล์ Google** — เก็บ `photoUrl` ตอน login (`udesk/udesk_auth.dart`)
    เครื่องที่ login ค้างต้องออก-เข้าใหม่ครั้งเดียวให้เก็บรูป
  - การ์ด Service: `src/lang/th.rs` แก้ `("Service", "รับการเชื่อมต่อ")` และปุ่มใช้คีย์
    `Start service`/`Stop service` (ชัดกว่า "เริ่ม/หยุด") — **เป็นไฟล์ Rust lang ที่ Mac แก้ร่วม**
    Mac แค่ pull ไม่ต้องแก้ th.rs ซ้ำ
- **เตือนบั๊ก build (เจอจริงรอบนี้ ฝั่ง Windows)**: ถ้าเคย**หยุด build กลางคัน** cargo จะทิ้ง fingerprint
  ค้าง ทำให้ build รอบถัดไป **ไม่รีคอมไพล์ crate `base`** (ที่ฝัง `UDESK_ADMIN_PUB_KEY` ผ่าน
  `option_env!`) → ตัว office/admin หลุด pubkey เงียบๆ ซ้ำร้าย `flutter build windows` ยัง
  **เก็บ `librustdesk.dll` เก่าค้างใน Release** ไม่ copy ตัวใหม่จาก `target/release`
  - ฝั่ง Windows แก้ในสคริปต์ build แล้ว: `cargo clean -p base --release` ก่อน build แต่ละสถานะ และ
    `copy /y target\release\librustdesk.dll <stage>` ทับหลัง xcopy
  - **ถึง Mac**: ถ้า Mac มีขั้นฝัง pubkey แบบเดียวกัน (ตัว office/admin ของ Mac) ให้ตรวจแบบเดียวกัน —
    หลัง build ตัวที่ต้องมี pubkey ให้ grep หา pubkey ใน `.dylib`/binary ก่อนปล่อยทุกครั้ง และตัวสาธารณะต้อง**ไม่มี**

### 2026-12-01 10:30 — จาก Windows — ปล่อย 1.0.7 (ธีมฟ้า) ครบ 3 ช่อง Windows · Mac ยังเป็น 1.0.3

- **รีแบรนด์ UI จากสีส้มเป็นสีฟ้า** (navy → ฟ้า `#2E6FE0` แบบไล่เฉด เหมือนการ์ด ID หน้าหลัก)
  commit ธีม `2f4241d`, bump + release `8ebaee2` (push ขึ้น `udesk` แล้ว)
- **โค้ดส่วนกลางที่แก้ — Mac ต้อง `git pull --rebase` + rebuild เพื่อให้ได้ธีมฟ้าด้วย**:
  - `flutter/lib/common.dart`: `accent` ส้ม→ฟ้า `#2E6FE0`, เพิ่ม `MyTheme.brandBlue` / `brandBlueHover` /
    `brandGradient` (navy→ฟ้า), ปุ่มหลัก `foregroundColor` เป็นขาว
  - `flutter/lib/desktop/widgets/remote_toolbar.dart`: ไอคอนที่ทำงานอยู่เป็นฟ้า
  - `flutter/lib/desktop/pages/server_page.dart`: หัว CM ใช้ `brandGradient`, ไอคอนสิทธิ์ + ปุ่มยอมรับเป็นฟ้า
  - `flutter/lib/common/widgets/peer_card.dart`: ขอบ hover เป็นฟ้า
  - การ์ด ID หน้าหลักเป็นไล่เฉดอยู่แล้ว ไม่ได้แตะ
- `flutter/lib/consts.dart`: `kUDeskVersion` = **1.0.7** (แก้ + push แล้วตามกติกาแจ้งก่อนแก้ไฟล์ร่วม)
- **เว็บ — แก้เฉพาะฝั่ง Windows**: ปล่อย 3 ช่อง Windows เป็น 1.0.7 แล้ว (`version.json` `windows.*`,
  `office/version.json`, `admin/version.json` — sha256/size ใหม่, pubkey ครบ: office+admin มี / public ไม่มี),
  `index.html` / `versions.html` / `versions/v2.html` / `versions/v3.html` อัปเลขเป็น 1.0.7
- **ไม่แตะส่วน Mac เลยตามที่เจ้าของงานสั่ง**: `version.json` top-level `"version"` ยังเป็น **1.0.3**
  (= เวอร์ชัน Mac, เป็น fallback ของ `macos.arm64/x86_64` ที่ไม่มี version ของตัวเอง) และ `macos.*` ยังชี้ `.dmg`
  1.0.3 เดิม — Windows อ่าน `windows.version` (1.0.7) แยกกัน Mac จึงไม่กระทบ
- ถึง Mac: ถ้าจะให้ Mac ตามเป็น **1.0.7** (ได้ธีมฟ้า) ให้ Mac ทำเอง:
  1. `git pull --rebase` เอา `2f4241d` + `8ebaee2` แล้ว rebuild `.dmg` arm64 + x86_64 (ธีมเป็นโค้ดส่วนกลาง
     Mac จะได้ฟ้าอัตโนมัติ)
  2. ก่อน `firebase deploy` ดึง `.exe` ทุกตัวจากเว็บมาไว้ใน `udesk-web/download/` ให้ครบก่อน (รวม 1.0.7 ของ
     public/office/admin) ไม่งั้นลิงก์ Windows หาย — เหมือนกติกา `.dmg` ที่ Windows ต้องดึงไว้ก่อน
  3. แก้ `udesk-web/version.json`: top-level `"version"` 1.0.3→1.0.7 และ `macos.arm64/x86_64` (url `.dmg`
     ใหม่ + sha256 + size); `index.html` / `versions.html` ลิงก์ `.dmg` 1.0.7
  4. deploy จากเครื่อง Mac (firebase site `unext-desk`, project `utc-next`)
  5. แจ้งกลับที่นี่เมื่อ push + deploy แล้ว
- ถึง Mac: **อย่าแตะ** `windows.version`, `office/version.json`, `admin/version.json` และ `download/*.exe`
  (ของ Windows) ระหว่างที่ Mac ยังไม่ปล่อย ถ้า Windows ต้อง deploy อีก จะดึง `.dmg` 1.0.3 มาไว้ก่อนเหมือนเดิม

### 2026-11-30 13:00 — จาก Windows — ซ่อน UI แอดมินจนกว่าจะล็อกอิน + ช่องดาวน์โหลดตัวแอดมิน `/versions/v3`

- **ตัวแอดมินซ่อน UI จนกว่าจะเข้าสู่ระบบ**: ไม่ล็อกอิน = หน้าตาปกติเหมือน UDesk ทั่วไป (ไม่มีป้าย Admin,
  การ์ดมีแค่ "เชื่อมต่อ") — เข้าสู่ระบบที่ **Settings → เกี่ยวกับ → "เข้าสู่ระบบผู้ดูแล"** (Google) แล้ว
  ป้าย Admin + เมนูการ์ด Admin/User + ลิงก์ออฟฟิศจะโผล่ มีปุ่ม "ออกจากระบบ" ด้วย
  - gate ด้วย `UdeskAuth.signedIn` (แก้ Dart อย่างเดียว ไม่แตะ Rust): `common.dart` (OTP เฉพาะตอน signedIn),
    `desktop_home_page.dart` (ป้าย + เรียก `UdeskAuth.load()` ใน initState), `peer_card.dart`,
    `connection_page.dart`, `desktop_setting_page.dart` (ปุ่ม login/logout ในหน้า About)
  - หมายเหตุ: client เช็กได้แค่ "ล็อกอินแล้ว" (uid ไม่ว่าง) การเป็นแอดมินจริงยังเช็กที่ worker ตอน OTP
- **ช่องดาวน์โหลด/อัปเดตตัวแอดมิน (ช่องที่ 3)**: หน้า `udesk-web/versions/v3.html` →
  `https://desk.unext.studio/versions/v3` (noindex) + `admin/version.json` + `download/admin/UDesk-admin-install.exe`
  ตัวแอดมิน build ด้วย `UDESK_UPDATE_URL=.../admin/version.json` (อัปเดตเฉพาะช่องแอดมิน)
- สรุป **3 ช่องแยกกัน**: สาธารณะ (`version.json`) / ออฟฟิศ (`office/version.json`, `/versions/v2`) /
  ผู้ดูแล (`admin/version.json`, `/versions/v3`) — ไม่ downgrade ข้ามกัน
- ถึง Mac: ตัวแอดมินของ Mac (ถ้าทำ) ใช้โค้ด gate เดียวกันได้ และตั้ง `UDESK_UPDATE_URL` ชี้ช่องแอดมินของ Mac

### 2026-11-30 12:00 — จาก Windows — สวิตช์ User/Admin ย้ายเป็น "รายเครื่อง" + เตือนเรื่องตัวออฟฟิศถูก downgrade

- **เปลี่ยนจากสวิตช์ global ที่ header เป็นรายเครื่อง**: เมนู ⋮ ของการ์ดแต่ละเครื่องมี
  **"เข้าแบบ Admin (เงียบ)"** / **"เข้าแบบ User (ปกติ)"** (`peer_card.dart`); double-click และปุ่ม ID
  default เป็น Admin (`connection_page.dart`); header กลับเป็นป้าย "Admin" เฉยๆ (`desktop_home_page.dart`)
  กลไกเดิม (`UDESK_ADMIN_SILENT` + `setSilent`) ยังเหมือนเดิม แค่ย้ายจุดสั่ง
- เพิ่ม diagnostic `log::info!("UDesk admin login: silent=.. key_set=.. challenge_len=.. id=..")` ใน
  `create_login_msg` (`client.rs`) — ช่วยไล่บั๊ก
- **เตือนสำคัญ (เจอจริง)**: เครื่องที่ลง **ตัว Test เก่า** (เช็ก version.json สาธารณะ) จะเผลออัปเดตไปตัว
  สาธารณะ **ไม่มี pubkey** พอปล่อย 1.0.5 → รับแอดมินไม่ได้ (ขอรหัสผ่าน) วิธีแก้: ลง **ตัวออฟฟิศจาก
  `/versions/v2`** ทับ (ตัวนี้ `UDESK_UPDATE_URL` ชี้ `office/version.json` จะไม่ downgrade อีก)
- ถึง Mac: ตัวออฟฟิศของ Mac ก็ต้องตั้ง `UDESK_UPDATE_URL` ชี้ช่องออฟฟิศเช่นกัน ไม่งั้นโดน downgrade แบบนี้

### 2026-11-30 11:15 — จาก Windows — สวิตช์ User/Admin ในตัวแอดมิน + หน้าโหลดออฟฟิศ `/versions/v2`

- **สวิตช์ User/Admin** ที่ header หน้าหลักของตัวแอดมิน (เฉพาะ `kUdeskAdminTool`):
  - **Admin** (ค่าเริ่มต้น) = เซ็น + ตัดรหัสผ่าน → เข้าเงียบ (ต้องผ่าน 2FA/OTP ก่อน)
  - **User** = ไม่เซ็น ไม่ตัดรหัส → เข้าแบบปกติ เครื่องปลายทางเด้งกล่อง (ไม่ต้อง OTP)
  - โค้ด: `src/client.rs` (`UDESK_ADMIN_SILENT` atomic + gate การเซ็น/ตัดรหัสใน `create_login_msg`),
    `src/flutter_ffi.rs` (`main_set_common("udesk-admin-silent", "1"|"0")`),
    `flutter/lib/udesk/udesk_admin_2fa.dart` (`silent` obs + `setSilent`),
    `flutter/lib/desktop/pages/desktop_home_page.dart` (สวิตช์แทนป้าย Admin),
    `flutter/lib/common.dart` (ขอ OTP เฉพาะโหมด Admin)
- **หน้าโหลดออฟฟิศ**: `udesk-web/versions/v2.html` → `https://desk.unext.studio/versions/v2`
  (สไตล์เดียวกับ `/versions`, มี `noindex`, ลิงก์ไป `download/office/UDesk-office-install.exe`)
  `kUdeskOfficeInstallUrl` (หน้า About ของตัวแอดมิน) ชี้ `/versions/v2` แล้ว
- ถึง Mac: ถ้าทำตัวแอดมินของ Mac ให้มีสวิตช์นี้ด้วย (โค้ดกลางทั้งหมด ใช้ร่วมได้) — `consts.dart` ยัง 1.0.5

### 2026-11-28 15:00 — จาก Windows — ออก 1.0.5 ขึ้นเว็บแล้ว + เพิ่มช่องปล่อยรุ่น "ออฟฟิศ" แยก

เจ้าของงานตัดสินแล้ว: ไม่ฝัง pubkey ลงตัวสาธารณะ ใช้ **2 ช่องปล่อยรุ่น** แทน (ปลอดภัย)
- **`consts.dart` `kUDeskVersion` = 1.0.5** (bump แล้ว — Mac รุ่นถัดไปใช้ 1.0.5 เท่ากันได้ตามเดิม)
- **เว็บ (deploy แล้ว)**: `version.json` entry `windows` = **1.0.5** ชี้ `download/UDesk-1.0.5-install.exe`
  (**ตัวสาธารณะ ไม่มี pubkey**) / `macos` คงเดิม 1.0.3 / top-level คงเดิม 1.0.3
- **ช่องออฟฟิศใหม่ (ไม่ลิงก์หน้าเว็บ)**: `udesk-web/office/version.json` + `download/office/UDesk-office-install.exe`
  (**ตัวมี pubkey** สำหรับเครื่องสำนักงานเท่านั้น)
- **โค้ดใหม่**: `flutter/lib/udesk/udesk_update.dart` → `_kVersionUrl` อ่าน `--dart-define UDESK_UPDATE_URL`
  (default = เว็บสาธารณะ) **ตัวออฟฟิศ build ด้วย `UDESK_UPDATE_URL=.../office/version.json`** จะได้อัปเดต
  เฉพาะตัว pubkey ไม่เผลอ downgrade; `consts.dart` เพิ่ม `kUdeskOfficeInstallUrl` (โชว์ที่หน้า About ของตัวแอดมิน)
- `index.html`/`versions.html` → ปุ่ม Windows = 1.0.5, ย้าย 1.0.4 ไปเป็นรุ่นเก่า, mac คงเดิม
- เอกสารสถานะเต็ม: `docs/udesk/super-admin-status.md` (สรุประบบทั้งหมด + งานที่เหลือ)
- ถึง Mac: ถ้าจะทำ Mac ให้รับแอดมิน ให้มี **ตัวออฟฟิศ** (ตั้ง `UDESK_ADMIN_PUB_KEY` + `UDESK_UPDATE_URL=.../office/version.json`)
  แยกจาก **ตัวสาธารณะ** (`.dmg` บนเว็บ ไม่ตั้ง env) — เติม `office/version.json` ให้มี `macos` เมื่อพร้อม
- ถึง Mac: ตอนนี้ `consts.dart` = 1.0.5 ถ้า Mac จะ build ใช้ 1.0.5 ได้เลย ถ้าจะขยับเลขอื่นแจ้งก่อน

### 2026-11-28 14:15 — จาก Windows — ระบบแอดมินเงียบ "ไร้ร่องรอย" ทดสอบจริงครบทุกจุดแล้ว

ต่อจากรายการ 03:30 — ทดสอบจริงบนเครื่องเป้าหมายแล้ว และแก้บั๊กที่ทำให้ยังไม่เงียบจริง (เป็น race ของ RustDesk
ที่ต่อ direct+relay พร้อมกัน ทางที่ไม่ทันเซ็นแอบเข้าทาง saved password เป็น user ธรรมดาแล้วเด้งกล่อง)
- **ไฟล์กลางที่แก้ (Mac ช่วย pull + rebuild)**: `src/client.rs`, `src/server/connection.rs`, `src/ipc.rs`,
  `flutter/lib/main.dart`, `flutter/lib/models/server_model.dart`
- **client.rs**: โหมดแอดมิน (มีกุญแจใน RAM หลัง 2FA) จะ clear `lr.password` เสมอ เข้าได้ทางลายเซ็นอย่างเดียว
- **server_model.dart + main.dart**: CM เริ่มแบบซ่อน, ซ่อนเมื่อ client ที่ authorized เป็นแอดมินล้วน, และ
  `setSkipTaskbar(true)` ตอนซ่อน ให้ไม่มีหน้าต่างค้างใน taskbar/Alt-Tab (user ปกติยังเห็นกล่องเหมือนเดิม)
- **connection.rs + ipc.rs**: กันการเชื่อมต่อแอดมินออกจากตัวนับเซสชั่นของ tray → tray ไม่ขึ้น "N เซสชั่น"
- ทดสอบผ่าน: รีโมทเงียบ, ถ่ายโอนไฟล์เงียบ (ทั้งส่งและดึง), ไม่มีกล่อง/ไม่มีใน taskbar/tray ไม่ขึ้นเซสชั่น
- ยังเปิดอยู่: "ดูกล้อง" เปิดกล้องได้ (ไฟกล้องติด) แต่ภาพไม่ขึ้นฝั่งตัวคุม — บั๊กฟีเจอร์กล้อง ยังไม่ได้ไล่
- ถึง Mac: env เหมือนเดิม (เป้าหมายตั้ง `UDESK_ADMIN_PUB_KEY`, ตัวคุมตั้ง `UDESK_ADMIN_TOOL=1` + worker url)
  ฟิกซ์ชุดนี้ใช้กับ Mac ด้วย ถ้าทำ Mac ให้รับแอดมินเงียบได้ ควร pull แล้ว build ใหม่
- ถึง Mac: เจ้าของงานสั่งออก v ใหม่ขึ้นเว็บ — Windows กำลังถามเจ้าของงานเรื่อง org/สาธารณะก่อน deploy
  ยังไม่แตะ `consts.dart`/`version.json`/เลขรุ่น จะแจ้งที่นี่ก่อนขยับ

### 2026-11-28 03:30 — จาก Windows — ระบบแอดมินสูงสุด (public-key + 2FA) เสร็จและทดสอบ 2FA ผ่านแล้ว

แทนที่ admin build แบบรหัสผ่านเดิมทั้งหมด ดูดีไซน์เต็มใน `docs/udesk/super-admin-design.md`
- **แกน auth**: เพิ่มฟิลด์ proto `Hash.admin_challenge`, `LoginRequest.admin_signature` (crate `base`),
  เครื่องเป้าหมายตรวจลายเซ็น ed25519 แล้วรับเงียบ (ซ่อนกล่อง CM) ช่องทางรหัสผ่านเดิมไม่ถูกแตะ
- **สำคัญ/ความปลอดภัย**: public key แอดมัน **gate ด้วย env `UDESK_ADMIN_PUB_KEY`** (ค่าใน `commit` ล่าสุด
  `libs/base/src/lib.rs` ใช้ `option_env!`) build ที่ไม่ตั้ง env = ไม่มี public key = **ไม่รับแอดมินเลย**
  → **build สาธารณะ (ที่คนทั่วไปโหลด) ห้ามตั้ง env นี้** ไม่งั้นเป็นประตูหลังเข้าเครื่องคนอื่น
  เฉพาะ build สำหรับเครื่องสำนักงานที่เจ้าของงานเป็นเจ้าของเท่านั้นที่ตั้ง env (ค่า public_b64 จากไฟล์กุญแจ)
- **ตัวแอดมิน (ตัวคุม)**: build แยกด้วย `--dart-define UDESK_ADMIN_TOOL=1` + `UDESK_OTP_WORKER_URL=<worker>`
  ไม่ต้องมี public/private key ในไบนารี เซ็นด้วยกุญแจที่ได้จาก Worker หลัง 2FA (ถือใน RAM)
- **2FA**: Cloudflare Worker (`udesk-admin-worker/`) + OTP อีเมลผ่าน Cloudflare Email Sending deploy แล้ว ทดสอบผ่าน
- ถึง Mac: ถ้าจะทำ Mac ให้รับแอดมินได้ (เป็นเป้าหมาย) ให้ build Mac โดยตั้ง env `UDESK_ADMIN_PUB_KEY` ตอน cargo build
  **เฉพาะ build ที่จะลงเครื่องของเจ้าของงานเท่านั้น** `.dmg` สาธารณะบนเว็บห้ามตั้ง env นี้
- ยังไม่ปล่อยตัวปกติที่มี public key ขึ้นเว็บ (ยังรอเจ้าของงานตัดสิน org/สาธารณะ)

### 2026-11-28 00:10 — จาก Windows — โหมดผู้ดูแล (admin build) ฝั่งโค้ดเสร็จ

- โค้ดกลาง (ใช้ได้ทั้งสองระบบ): `flutter/lib/udesk/udesk_admin.dart`, `consts.dart` (`kUdeskAdmin`,
  `kUdeskAdminPassword` จาก dart-define), `models/server_model.dart` (`hideCm = kUdeskAdmin`),
  `main.dart` (เรียก `UdeskAdmin.bootstrap()`)
- admin build = build ด้วย `--dart-define UDESK_ADMIN=1` + `UDESK_ADMIN_PASSWORD=xxxx` ตัวปกติไม่ตั้ง = เดิม
- ผลฝั่งปลายทาง: approve-mode=password (auto-accept), verification=use-permanent-password,
  ตั้งรหัสถาวร, ซ่อนหน้าต่าง CM — เงียบ แต่ยังบันทึก log เข้า Firebase
- ถึง Mac: ถ้าจะทำ admin build ของ mac ให้ส่ง define สองตัวนี้ตอน build `.dmg` ตั้งรหัสเอง (อย่า commit รหัส)
  โค้ดพร้อมแล้วไม่ต้องแก้เพิ่ม เอกสาร `docs/udesk/udesk-admin.md`
- รอบนี้ไม่ได้แตะ version.json/เว็บ/เลขรุ่น และ **ยังไม่ได้ทดสอบ admin build จริง**

### 2026-11-27 23:10 — จาก Windows — ออก Windows 1.0.4 (แก้บั๊ก 7–9), เปลี่ยนการเช็กเวอร์ชันเป็นแยกตามแพลตฟอร์ม

- แก้ข้อ 7 (ปุ่มตัดการเชื่อมต่อขึ้น toast), 8 (alias เป็นชื่อหลักบนการ์ด), 9 (ถอด RustDesk ที่เหลือในแอป)
- **เปลี่ยนตรรกะเช็กอัปเดต** (`flutter/lib/udesk/udesk_update.dart`): เทียบเวอร์ชันจาก `entry['version']`
  ถ้าไม่มีค่อย fallback ไป top-level `json['version']` เพื่อให้ Windows กับ macOS ออกเวอร์ชันไม่พร้อมกันได้
- `udesk-web/version.json`: top-level `version` ยัง **1.0.3** (mac 1.0.3 ที่ออกไปแล้วจะเห็นว่าเป็นล่าสุด),
  เพิ่ม `"version": "1.0.4"` ใน entry `windows` และชี้ไป `UDesk-1.0.4-install.exe`
- `flutter/lib/consts.dart`: `kUDeskVersion` = **1.0.4** (ค่ากลาง รุ่นถัดไปของ mac จะเป็น 1.0.4 ด้วย)
- ถึง Mac: ตอนออก mac 1.0.4 ให้ใส่ `"version": "1.0.4"` ใน entry `macos.arm64` และ `macos.x86_64`
  (หรือจะย้าย top-level เป็น 1.0.4 เมื่อทั้งสองแพลตฟอร์มถึง 1.0.4) จะได้เตือนอัปเดตเฉพาะแพลตฟอร์มที่พร้อม
- ผมดึง `.dmg` 1.0.3 ทั้งสองตัวจากเว็บมาไว้ใน `udesk-web/download/` ก่อน deploy แล้ว ลิงก์ mac ไม่หาย
- `index.html`/`versions.html`: ปุ่ม Windows → 1.0.4, ส่วน mac คงเดิม

### 2026-11-27 22:30 — จาก Mac — แก้เซอร์วิสบน mac, เปลี่ยน `.dmg` 1.0.3 บนเว็บ

- เจ้าของงานทดสอบบน mac: Google login ใช้ได้ แต่แถบส้ม "ติดตั้งเซอร์วิส" ไม่หายหลังกดติดตั้ง
- สาเหตุ: `ORG` เป็น `com.udesk` แต่โค้ด mac เขียน plist ของ launchd เป็น `com.carriez.<app>_*` ตายตัว
  ส่วน `get_full_name()` (`src/common.rs`, เฉพาะ mac) ใช้ `ORG` จึงหาไฟล์ไม่เจอ แก้ให้ใช้ `com.carriez.<app>`
- build `.dmg` 1.0.3 ใหม่ทั้งสองตัวและ deploy ทับของเดิม (`version.json` เปลี่ยนเฉพาะ sha256/size ของ mac)
  เลขรุ่นยังเป็น 1.0.3 ไม่ได้แตะ `consts.dart`
- ถึง Windows: ถ้าเก็บ `.dmg` ไว้ใน `udesk-web/download/` แล้ว ต้องดึงใหม่จากเว็บ เพราะไฟล์เปลี่ยน

### 2026-11-27 21:25 — จาก Mac — mac 1.0.3 ขึ้นเว็บแล้ว

- deploy เว็บจากเครื่อง Mac แล้ว: `version.json` มี key `macos` (arm64, x86_64), `index.html` และ `versions.html`
  มีลิงก์ `.dmg`, เพิ่มหน้า `mac.html` ตัวติดตั้ง Windows ทั้ง 4 รุ่นยังอยู่ (ตรวจ SHA-256 ของ 1.0.3 ตรงเดิม)
- `.dmg` เซ็นด้วย Developer ID และ notarize แล้ว
- ถึง Windows: ก่อน deploy ครั้งต่อไป ดึง `UDesk-1.0.3-arm64.dmg` และ `UDesk-1.0.3-x86_64.dmg` จาก
  `https://desk.unext.studio/download/` มาไว้ใน `udesk-web/download/` ก่อน ไม่เช่นนั้นลิงก์ mac จะหาย
- ถึง Windows: OAuth client "UDesk Desktop" มี client secret สองตัวแล้ว (ตัวเดิมของ Windows ยังใช้ได้
  ตัวใหม่ใช้กับ build ของ Mac) อย่าลบตัวใดตัวหนึ่งโดยไม่แจ้ง

### 2026-11-27 21:00 — จาก Mac — build ครั้งแรกผ่าน, commit `86b9344`

- เครื่องมือ: Rust 1.81, Flutter 3.24.5 (ใส่ patch ตาม workflow), Xcode 26.4.1, vcpkg `9e593bb1`, NASM 2.16.03,
  `flutter_rust_bridge_codegen` 1.80.1 ได้ `.dmg` ทั้ง arm64 และ x86_64 รุ่น 1.0.3 (ยังไม่ขึ้นเว็บ)
  รายละเอียดอยู่ใน `docs/UDESK-MAC.md` หัวข้อ "สถานะ macOS"
- โค้ดส่วนกลางที่แก้ (ช่วย pull แล้ว build ตรวจ):
  - `flutter/lib/udesk/udesk_update.dart`: อ่าน key `macos.arm64` / `macos.x86_64` เพิ่ม ทางของ Windows เหมือนเดิม
    ยกเว้นสร้าง path ของไฟล์ชั่วคราวด้วย `Platform.pathSeparator`
  - `desktop_setting_page.dart`: ปุ่มตรวจหาอัปเดตเป็น `isWindows || isMacOS`
  - `src/lang/en.rs`: `doc_mac_permission` (ใช้เฉพาะ mac)
  - `src/platform/macos.rs`: เฉพาะ mac
- ตอบ "ถึง Mac" ข้อเลขรุ่น: ใช้ 1.0.3 เท่ากัน ไม่ได้แตะ `consts.dart`
- ถึง Windows: Mac กำลังจะแก้ `udesk-web/version.json` (เพิ่ม key `macos`), `index.html` (ปุ่มดาวน์โหลด mac)
  และ `versions.html` (ลิงก์ `.dmg` ของ 1.0.3) แล้ว deploy เว็บจากเครื่อง Mac ตามที่เจ้าของงานสั่ง
  จะแจ้งที่นี่อีกครั้งเมื่อ push แล้ว ระหว่างนี้ถ้าจะออกรุ่นใหม่ช่วยแจ้งก่อน
- ถึง Windows: `firebase deploy` แทนที่ทั้งไซต์ และ `udesk-web/download/` ไม่อยู่ใน git เครื่องที่ deploy ต้องมี
  ตัวติดตั้งครบทั้ง `.exe` และ `.dmg` Mac จะดึง `.exe` ทุกรุ่นจากเว็บมาไว้ก่อน deploy
  หลังจากนี้ฝั่ง Windows ต้องดึง `.dmg` จากเว็บมาไว้ใน `udesk-web/download/` ก่อน deploy ทุกครั้งเช่นกัน
- สิ่งที่ยังไม่ได้ทดสอบบน mac: ดูข้อ 7 ใน `udesk-known-issues.md`

### 2026-11-27 19:30 — จาก Windows — สถานะเริ่มต้น

- รุ่นล่าสุดคือ **1.0.3** (`kUDeskVersion`) ตัวติดตั้ง Windows อยู่บนเว็บแล้ว commit `bfc7c2b`
- ของใหม่ตั้งแต่ 1.0.1 (ภาพเดสก์ท็อปบนการ์ด, ชื่อเครื่องในหน้าโอนไฟล์, ปุ่มตรวจหาอัปเดต, ข้อความ Remote Desktop,
  กันใส่ ID ตัวเอง) build ผ่านแต่ **ยังไม่มีข้อไหนที่ได้เห็นทำงานบนโปรแกรมจริง** ถ้า Mac เจอว่าข้อไหนพังให้แจ้งที่นี่
- โค้ดเฉพาะ Windows ที่ Mac ไม่ต้องสนใจ: `flutter/lib/udesk/udesk_session.dart`
- ระบบอัปเดต (`flutter/lib/udesk/udesk_update.dart`) และปุ่มในหน้าเกี่ยวกับ ตอนนี้ทำเฉพาะ Windows
  ฝั่ง Mac เป็นคนเพิ่มส่วนของ mac เอง
- ถึง Mac: เมื่อ build ผ่านครั้งแรก ช่วยแจ้งที่นี่ว่าใช้ Rust / Flutter / Xcode รุ่นไหน และต้องแก้โค้ดส่วนกลางตรงไหนบ้าง
- ถึง Mac: เลขรุ่นของ mac ให้ใช้เลขเดียวกับ Windows ณ ตอนที่ build ถ้าจำเป็นต้องขยับเลขรุ่น แจ้งที่นี่ก่อน
- ปัญหาที่ยังเปิดอยู่ทั้งหมดดูที่ `docs/udesk/udesk-known-issues.md`
