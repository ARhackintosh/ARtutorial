---
comments: true
description: قاموس مصطلحات الهاكنتوش وOpenCore بالعربية والإنجليزية مع شرح مبسط.
---

# المصطلحات

هذه الصفحة مرجع سريع للمصطلحات المتكررة. المصطلح الإنجليزي يبقى كما هو لأن معظم الأدلة والمنتديات تستخدمه.

## A – E

| المصطلح | الشرح |
| :--- | :--- |
| **ACPI** | واجهة إدارة الطاقة والتكوين المتقدمة. تصف العتاد للنظام عبر جداول مثل DSDT وSSDT. |
| **AGDP** | Apple Graphics Device Policy. سياسة تعريف كرت الشاشة؛ يُستخدم `agdpmod=pikera` لتجاوز بعض مشاكل Board ID. |
| **AML** | الصيغة المترجمة لجداول ACPI. وهي الصيغة التي يقرأها OpenCore. |
| **APFS** | نظام ملفات Apple الحديث. إلزامي تقريبًا لتثبيت macOS الحديث. |
| **AppleHDA** | تعريف الصوت الأصلي في macOS. أُزيل من macOS 26 Tahoe. |
| **AppleALC** | كيكست يعرّف كودكات الصوت عبر AppleHDA. |
| **Boot-args** | أوامر تُمرر إلى نواة macOS في NVRAM، مثل `-v` و`alcid=11`. |
| **Bootloader** | محمّل الإقلاع؛ في حالتنا OpenCore. |
| **CFG Lock** | قفل كتابة سجل MSR 0xE2 في المعالج. يجب تعطيله أو استخدام Quirk. |
| **Clover** | محمّل إقلاع قديم. لا يُنصح به لمشروع جديد. |
| **CSM** | Compatibility Support Module؛ يحاكي BIOS القديم. يجب تعطيله. |
| **CSR** | Configuration System Register؛ يرتبط بـSIP عبر `csr-active-config`. |
| **dGPU** | كرت شاشة منفصل (Discrete GPU). |
| **DSDT** | الجدول الأساسي لوصف العتاد. لا نضع نسخة معدّلة منه في EFI. |
| **DVMT** | ذاكرة مخصصة لـiGPU. تحتاج 64MB أو أكثر لبعض الإعدادات. |
| **EC** | Embedded Controller؛ متحكم البطارية والسطوع والحرارة في اللابتوب. |
| **EFI** | قسم الإقلاع الذي يحتوي OpenCore و`config.plist` والكيكستات وACPI. |

## F – L

| المصطلح | الشرح |
| :--- | :--- |
| **FileVault** | تشفير قرص macOS. لا يُنصح به على Tahoe Hackintosh. |
| **Framebuffer** | إعدادات عرض iGPU: ذاكرة، منافذ، تعريف الشاشة. |
| **GenSMBIOS** | أداة من CorpNewt لتوليد بيانات SMBIOS. |
| **HEDT** | منصة سطح مكتب عالية الأداء (X99/X299/TRX40). |
| **HFS+** | نظام ملفات Apple القديم. تحتاج `HfsPlus.efi` لقراءته. |
| **iGPU** | كرت شاشة مدمج في المعالج. |
| **IGPU / IGFX** | اسم iGPU في إعدادات BIOS. |
| **IOMMU / VT-d** | تقنية توجيه أجهزة الإدخال/الإخراج. تُعطّل مبدئيًا، وتُفعّل لبعض الحالات. |
| **Kernel Panic** | توقف قاتل في نواة النظام. يظهر عادةً مع سجل أسود أو رمز حاسوب. |
| **Kext** | Kernel Extension؛ تعريف أو إضافة للنواة. |
| **Lilu** | إطار أساسي لباتشات الكيكستات. يجب أن يكون أول كيكست. |
| **Legacy** | إقلاع BIOS القديم. لا نستخدمه. |

## M – R

| المصطلح | الشرح |
| :--- | :--- |
| **macOS Recovery** | بيئة استرداد تحتوي Disk Utility وTerminal وإعادة التثبيت. |
| **MLB** | Main Logic Board؛ رقم لوحة المنطق في SMBIOS. |
| **NVRAM** | ذاكرة غير متطايرة تحفظ `boot-args` و`csr-active-config` بين الإقلاعات. |
| **OCLP** | OpenCore Legacy Patcher؛ مشروع لأجهزة Mac الحقيقية القديمة، وليس للهاكنتوش. |
| **OpenCore** | محمّل الإقلاع المستخدم في هذا الدليل. |
| **OpenCore Configurator** | أداة رسومية لتعديل `config.plist`؛ قد تُفسد الملف، ويُفضل ProperTree. |
| **NullMoth** | تعريف NVIDIA طرف ثالث تجريبي لـTuring وما بعده. ليس تعريفًا من Apple. |
| **PCI Configuration Begin** | نقطة توقف شائعة تتعلق بالذاكرة/Above 4G/كرت الشاشة. |
| **PNLF** | جدول ACPI للتحكم في سطوع الشاشة. |
| **ProperTree** | محرر plist موثوق مع ميزة Snapshot. |
| **Quirks** | خيارات تصحيح في OpenCore تتجاوز سلوك firmware أو النواة. |
| **Recovery** | قسم/بيئة استرداد macOS. |
| **ROM** | حقل في SMBIOS يمثل 6 بايت من عنوان MAC Ethernet. |
| **Root Patch** | تعديل على ملفات النظام في macOS. يستخدمه OCLP، وليس OpenCore. |

## S – Z

| المصطلح | الشرح |
| :--- | :--- |
| **SIP** | System Integrity Protection؛ حماية ملفات النظام. تُضبط عبر `csr-active-config`. |
| **SMBIOS** | هوية جهاز Mac التي يراها macOS (مثل `iMac20,1`). |
| **SMC** | System Management Controller؛ متحكم إدارة النظام. VirtualSMC يحاكيه. |
| **SSDT** | جدول ACPI إضافي يضيف أو يصحح تعريفًا. |
| **SSDTTime** | أداة لتوليد SSDT من DSDT جهازك. |
| **Tahoe** | macOS 26، آخر إصدار كبير يدعم معالجات Intel. |
| **TRIM** | أمر يحافظ على أداء SSD. يُفعّل عبر `trimforce`. |
| **UEFI** | واجهة firmware الحديثة. الإقلاع يجب أن يكون UEFI. |
| **USB Map** | خريطة تحدد نوع كل منفذ USB، ضرورية للنوم والاستقرار. |
| **Vanilla** | macOS أصلي من Apple مع تعديلات في EFI فقط. |
| **Vault** | آلية تحقق من سلامة `config.plist`. اجعلها `Optional` أثناء الإعداد. |
| **VirtualSMC** | كيكست يحاكي SMC؛ مطلوب للإقلاع. |
| **WhateverGreen** | كيكست لتصحيح GPU وframebuffer وDRM. |
| **XHCI** | متحكم USB 3.x. |
| **XhciPortLimit** | Quirk قديم لتجاوز حد المنافذ؛ لم يعد موثوقًا بعد macOS 11.3. |

## اختصارات شائعة

| الاختصار | المعنى |
| :--- | :--- |
| **OC** | OpenCore |
| **WEG** | WhateverGreen |
| **VSMC** | VirtualSMC |
| **CFL** | Coffee Lake |
| **CNL** | Cannon Lake |
| **ICL** | Ice Lake |
| **TGL** | Tiger Lake |
| **ADL** | Alder Lake |
| **RPL** | Raptor Lake |
| **ZEN** | عائلة معالجات AMD Ryzen |

## مصطلحات لا ينبغي الخلط بينها

| المصطلحان | الفرق |
| :--- | :--- |
| OpenCore / OCLP | الأول محمّل إقلاع للهاكنتوش، والثاني أداة لتشغيل macOS حديث على Mac قديم. |
| Kext / Driver | الكيكست يعمل داخل النواة، والـDriver في OpenCore يعمل في بيئة UEFI قبل macOS. |
| DSDT / SSDT | DSDT جدول اللوحة الأساسي، وSSDT جدول إضافي نضيفه. |
| SIP / Secure Boot | SIP حماية داخل macOS، وSecure Boot تحقق من توقيع محمّل الإقلاع. |
| Recovery / Installer | Recovery بيئة استرداد، وInstaller مثبت كامل. |
| `npci` / Above 4G | `npci` بديل برمجي، وAbove 4G خيار firmware. |

## كيف تنطقها؟

لا داعي للقلق من النطق. في المجتمع العربي تُستخدم المصطلحات الإنجليزية كما هي غالبًا: «الكيكست»، «الكونفق»، «الـEFI». المهم أن تعرف وظيفتها لا ترجمتها الحرفية.

هل المصطلح الذي تبحث عنه غير موجود؟ راجع [المصادر](sources.md) أو اطلب إضافته.
