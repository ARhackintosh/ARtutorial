# دليل الهاكنتوش بالعربي — الإصدار الحديث (macOS 26 Tahoe)

دليل عربي عملي لتثبيت macOS 26 Tahoe على أجهزة Intel وAMD المكتبية، مع تغطية خاصة للابتوبات، باستخدام **OpenCore 1.0.8**. هذا المستودع هو مصدر موقع التوثيق المبني بـ [MkDocs](https://www.mkdocs.org/) وثيم [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

!!! warning "قبل أي شيء"
    الهاكنتوش تجربة تعليمية وعملية غير رسمية. أنت مسؤول بالكامل عن جهازك وبياناتك. **خذ نسخة احتياطية كاملة قبل البدء**، ولا تستخدمه كنظام وحيد لبيانات مهمة أو عمل حساس.

!!! tip "نصيحة مهمة"
    الصبر هو الشيء المهم في هذه العملية لضمان تثبيت الهاكنتوش وعمله بالكامل، فلا تيأس.

## حالة الدليل

| العنصر | الحالة |
| :--- | :--- |
| نظام التشغيل المستهدف | macOS 26 Tahoe (آخر إصدار يدعم Intel) |
| OpenCore | 1.0.8 (صدر في 27 سبتمبر 2026) |
| الحد الأدنى لـ Tahoe | OpenCore 1.0.5 |
| Lilu المطلوب لـ Tahoe | 1.7.2 أو أحدث |
| آخر مراجعة للمعلومات | 12 ديسمبر 2026 |
| macOS 27 Golden Gate | **غير مدعوم** على أجهزة Intel ولا يوجد دليل هاكنتوش له |

## ما الذي يغطيه الدليل؟

- متطلبات العتاد والتوافق الحقيقي، بما في ذلك ما لا يعمل.
- إعدادات BIOS/UEFI المشروحة، ولماذا كل خيار مطلوب.
- بنية EFI وOpenCore و`config.plist` خطوة بخطوة.
- الكيكستات الأساسية والاختيارية، وترتيب تحميلها.
- ACPI وSSDT باستخدام SSDTTime.
- إنشاء مثبت macOS من macOS أو Windows أو Linux.
- أدلة منفصلة لـ Intel وAMD واللابتوبات، ودليل NVIDIA تجريبي.
- ما بعد التثبيت، التحديثات، واستكشاف الأخطاء.
- مصطلحات ومصادر موثقة، مع توضيح ما لم يتم التحقق منه.

## بنية المستودع

```text
.
├── source/
│   ├── index.md
│   ├── start.md
│   ├── compatibility.md
│   ├── bios-settings.md
│   ├── opencore-guide.md
│   ├── efi-configuration.md
│   ├── kexts-guide.md
│   ├── acpi-guide.md
│   ├── installation-guide.md
│   ├── intel-guide.md
│   ├── amd-guide.md
│   ├── laptop-guide.md
│   ├── post-installation.md
│   ├── macos-updates.md
│   ├── troubleshooting.md
│   ├── glossary.md
│   ├── sources.md
│   ├── archive.md
│   ├── nvidia-gpu.md
│   ├── config-setup/      # إعدادات مرجعية قديمة (Big Sur)
│   ├── EFI-setup/         # شرح قديم محفوظ للأرشيف
│   ├── Installation/      # شرح قديم محفوظ للأرشيف
│   └── making-installer/  # شرح قديم محفوظ للأرشيف
├── mkdocs.yml
├── requirements.txt
└── overrides/
```

## بناء الموقع محليًا

يتطلب Python 3.10 أو أحدث. لا يحتاج البناء إلى Git؛ تواريخ التحقق مكتوبة يدويًا في الصفحات.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
mkdocs serve
```

ثم افتح `http://127.0.0.1:8000`.

لبناء نسخة ثابتة:

```bash
mkdocs build --clean
```

ناتج البناء يكون في `site/`.

## المساهمة

- افتح Issue قبل التغييرات الكبيرة.
- لا تضف إعدادات أو باتشات لم تجرّبها أو لم توثق مصدرها.
- عند تحديث إصدار OpenCore أو كيكست، حدّث تاريخ «آخر تحقق» في الصفحة ذات الصلة وفي `sources.md`.
- لا تحذف الصفحات القديمة دون نقلها إلى الأرشيف وتوثيق سبب ذلك.
- راجع [CONTRIBUTING.md](CONTRIBUTING.md).

## الترخيص

هذا العمل مرخص تحت **AGPLv3**. راجع [LICENSE](LICENSE) و[ترخيص المحتوى](source/extra/LICENSE.md). الصور والعلامات التجارية المذكورة ملك لأصحابها.

## شكر وتقدير

يعتمد هذا الدليل على عمل مجتمعي هائل، أبرزهم:

- [Dortania](https://dortania.github.io/) — أدلة OpenCore وتثبيت macOS.
- [Acidanthera](https://github.com/acidanthera) — OpenCore وLilu وVirtualSMC والكيكستات الأساسية.
- [AMD-OSX](https://github.com/AMD-OSX) — باتشات AMD Vanilla.
- [CorpNewt](https://github.com/corpnewt) — ProperTree وGenSMBIOS وSSDTTime وUSBToolBox.
- [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) — مشروع مختلف لأجهزة Mac الحقيقية، وليس بديلاً عن OpenCore في الهاكنتوش.
- [Nullmoth](https://nullmothsystems.com/) — تعريف NVIDIA طرف ثالث تجريبي (Turing وما بعده). ليس تعريفًا رسميًا من Apple، وتغطيته محدودة؛ راجع [دليل NVIDIA](source/nvidia-gpu.md).
