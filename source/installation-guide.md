---
comments: true
description: إنشاء فلاشة تثبيت macOS 26 Tahoe من macOS أو Windows أو Linux، والإقلاع منها وتثبيت النظام خطوة بخطوة.
---

# إنشاء المثبت والتثبيت

!!! info "آخر تحقق"
    المعلومات المتعلقة بالإصدارات في هذه الصفحة روجعت في **12 ديسمبر 2026**، وآخر تحديث Tahoe معروف هو **26.7.3** (9 نوفمبر 2026). تحقق من أحدث إصدار قبل التنزيل.

هذه الصفحة تغطي إنشاء فلاشة التثبيت والإقلاع وتثبيت macOS. لا تبدأ قبل تجهيز EFI ([OpenCore](opencore-guide.md) + [الكيكستات](kexts-guide.md) + [ACPI](acpi-guide.md) + [`config.plist`](efi-configuration.md)).

!!! danger "سيتم حذف القرص بالكامل"
    أثناء التثبيت ستختار قرصًا وتفرمته. **كل** ما عليه سيُحذف، بما في ذلك Windows أو Linux أو ملفاتك. انقل بياناتك إلى قرص خارجي واختبر استعادتها قبل المتابعة.

## 1. المتطلبات

- فلاشة USB **16 GB** أو أكبر (يفضل 32 GB).
- EFI جاهز ومختبر مبدئيًا.
- اتصال Ethernet، لأن Wi-Fi قد لا يعمل في المثبت.
- نسخة احتياطية كاملة.
- وقت: التثبيت قد يستغرق 30–90 دقيقة حسب الجهاز.

## 2. إنشاء المثبت من macOS

### الطريقة الرسمية

1. نزّل مثبت Tahoe من App Store، أو استخدم:

```bash
softwareupdate --list-full-installers
```

ثم:

```bash
sudo softwareupdate --fetch-full-installer --full-installer-version 26.7.3
```

استبدل `26.7.3` بأحدث إصدار متاح في القائمة. بعد الانتهاء ستجد التطبيق في `/Applications`.

!!! info "ليس كل تحديث له مثبت كامل"
    إذا لم يظهر `26.7.3` في `--list-full-installers`، فاستخدم أحدث إصدار كامل متاح. التحديثات الأمنية الفرعية لا تُنشر دائمًا كتطبيق مثبت كامل.

2. افرمت الفلاشة:
   - افتح **Disk Utility**.
   - اختر **View → Show All Devices**.
   - اختر الفلاشة (القرص كاملًا، لا القسم).
   - **Erase**:
     - Name: `MyVolume`
     - Format: **Mac OS Extended (Journaled)**
     - Scheme: **GUID Partition Map**

3. أنشئ المثبت:

```bash
sudo /Applications/Install\ macOS\ Tahoe.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

إذا كان اسم التطبيق مختلفًا، عدّل المسار. انتظر حتى ينتهي.

4. ثبّت EFI:
   - ثبّت [MountEFI](https://github.com/corpnewt/MountEFI) أو استخدم:

```bash
diskutil list
sudo diskutil mount diskXs1
```

   - انسخ مجلد `EFI` إلى قسم EFI في الفلاشة.
   - تأكد من أن المسار `EFI/OC/OpenCore.efi` موجود.

### التحقق

```bash
diskutil list
```

يجب أن ترى قسم `EFI` وقسم المثبت. لا تنزع الفلاشة قبل `sync` أو `diskutil eject`.

## 3. إنشاء المثبت من Windows

### الطريقة: macrecovery

1. نزّل [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases) وفك الضغط.
2. اذهب إلى `Utilities/macrecovery`.
3. افتح Command Prompt في المجلد (Shift + كليك يمين → Open PowerShell/Command Prompt).
4. ثبّت Python 3 إن لم يكن موجودًا.
5. نزّل الريكفري:

```bat
py macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download
```

سيظهر `BaseSystem.dmg` و`BaseSystem.chunklist` (أو ملفات RecoveryImage).

!!! info "أي إصدار سيُنزّل؟"
    الأمر أعلاه هو الأمر الرسمي في Dortania لتنزيل **أحدث إصدار (Tahoe 26)**. `-os latest` مهم؛ بدونه قد يحاول `macrecovery` جلب إصدار أقدم. إذا لم يعمل، أنشئ المثبت من macOS باستخدام `createinstallmedia`.

6. افرمت الفلاشة FAT32:
   - افتح **Disk Management**.
   - احذف كل الأقسام على الفلاشة (احذر اختيار القرص الصحيح).
   - أنشئ وحدة تخزين بسيطة بصيغة **FAT32**.
   - إن كانت الفلاشة أكبر من 32 GB، استخدم [Rufus](https://rufus.ie/) واختر **GPT** مع **Large FAT32**.
   - تأكد من أن الفلاشة **GPT** وليست MBR إن كنت تستخدم Rufus؛ بعض لوحات UEFI تتعامل مع MBR بشكل مختلف.

7. أنشئ مجلدًا في جذر الفلاشة باسم:

```text
com.apple.recovery.boot
```

8. انسخ `BaseSystem.dmg` و`BaseSystem.chunklist` داخله.
9. انسخ مجلد `EFI` إلى جذر الفلاشة.

الشكل النهائي:

```text
USB/
├── EFI/
│   ├── BOOT/
│   └── OC/
└── com.apple.recovery.boot/
    ├── BaseSystem.dmg
    └── BaseSystem.chunklist
```

## 4. إنشاء المثبت من Linux

### الطريقة: macrecovery

```bash
python3 macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download
```

### تهيئة الفلاشة

```bash
lsblk
sudo umount /dev/sdX*
sudo mkfs.vfat -F32 /dev/sdX1
sudo mkdir -p /mnt/usb
sudo mount /dev/sdX1 /mnt/usb
```

ثم:

```bash
sudo mkdir -p /mnt/usb/com.apple.recovery.boot
sudo cp BaseSystem.dmg BaseSystem.chunklist /mnt/usb/com.apple.recovery.boot/
sudo cp -r EFI /mnt/usb/
sync
sudo umount /mnt/usb
```

تأكد من أن `/dev/sdX` هو الفلاشة، وليس قرص النظام. `lsblk` هو صديقك.

## 5. إقلاع الفلاشة

1. أدخل الفلاشة.
2. أعد تشغيل الجهاز.
3. ادخل إلى قائمة الإقلاع (F12/F8/F11/Esc حسب اللوحة).
4. اختر **UEFI: USB** أو اسم الفلاشة.
5. يجب أن تظهر قائمة OpenCore.

### إن لم تظهر القائمة

| المشكلة | الحل |
| :--- | :--- |
| الجهاز لا يرى الفلاشة | تأكد من UEFI Boot، وعطّل CSM/Fast Boot. |
| OpenCore يظهر لكن لا يوجد مثبت | تحقق من `ScanPolicy=0` و`HfsPlus.efi` ووجود `com.apple.recovery.boot`. |
| شاشة سوداء | جرّب `-v`، وتحقق من كرت الشاشة و`agdpmod=pikera`. |
| `OCB: StartImage failed` | أعد نسخ EFI، وتحقق من `BOOTx64.efi`. |
| `Failed to load kext` | كيكست ناقص/غير مذكور؛ راجع `config.plist`. |

## 6. التثبيت <a id="install"></a>

1. اختر **macOS Base System** أو **Install macOS Tahoe**.
2. انتظر حتى يفتح مثبت macOS.
3. اختر اللغة العربية إن أردت.
4. افتح **Disk Utility**.
5. اختر **View → Show All Devices**.
6. اختر القرص الداخلي (وليس الفلاشة).
7. **Erase**:
   - Name: `Macintosh HD` أو أي اسم إنجليزي.
   - Format: **APFS**.
   - Scheme: **GUID Partition Map**.
8. أغلق Disk Utility.
9. اختر **Install macOS**.
10. وافق على الشروط، واختر القرص.
11. سيعيد التشغيل عدة مرات. في كل مرة اختر:
    - `macOS Installer` أثناء التثبيت.
    - `macOS` بعد اكتمال التثبيت.

!!! warning "لا تنزع الفلاشة"
    حتى يكتمل التثبيت ويفتح Setup Assistant، لا تنزع الفلاشة. بعض إعادة التشغيل تحتاج EFI من الفلاشة.

## 7. الإعداد الأول

1. اختر البلد واللغة.
2. اختر شبكة Ethernet إن أمكن.
3. لا تسجّل الدخول إلى iCloud الآن؛ أنشئ حسابًا محليًا.
4. أكمل الإعداد حتى سطح المكتب.

بعد ذلك:

- انسخ EFI إلى القرص الداخلي.
- أعد تشغيل من القرص الداخلي للتأكد.
- انتقل إلى [ما بعد التثبيت](post-installation.md).

## 8. التثبيت المزدوج مع Windows

الترتيب الموصى به:

1. ثبّت macOS أولًا على قرص منفصل إن أمكن.
2. ثبّت Windows على قرص آخر.
3. لا تعتمد على OpenCore لإقلاع Windows؛ اختر Windows من BIOS/UEFI لتجنب حقن ACPI/SMBIOS.
4. إن كان لا بد من مشاركة القرص، قسّمه بعناية قبل التثبيت، وخذ نسخة احتياطية.

!!! warning "Windows قد يحذف EFI"
    تحديثات Windows الكبرى قد تعيد كتابة ترتيب الإقلاع. احتفظ بفلاشة OpenCore احتياطية، وستحتاج أحيانًا لإعادة إضافة مسار OpenCore من BIOS.

## 9. إن فشل التثبيت

- التقط صورة لآخر شاشة مع `-v`.
- اقرأ [استكشاف الأخطاء](troubleshooting.md).
- لا تبدأ من الصفر فورًا؛ غالبًا المشكلة في كيكست أو SSDT أو إعداد BIOS.
- إذا وصلت إلى مثبت macOS لكن القرص لا يظهر، تحقق من وضع SATA/NVMe ومن `ScanPolicy`.

بعد نجاح التثبيت، انتقل إلى [ما بعد التثبيت](post-installation.md).
