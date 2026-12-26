# Xtream Port + M3U Reader

**تطوير: Al-Kawaz**

بلكن لإضافة روابط M3U و Xtream ورفع الملفات من الموبايل، مع هوست **M3U Reader** لبرنامج E2iPlayer.

## المتطلبات

- جهاز Enigma2 بصورة تعمل بـ Python 3
- برنامج E2iPlayer (IPTVPlayer) منصب مسبقاً
- هارد مركب على `/media/hdd`

## التثبيت

عن طريق التلنت:

```bash
wget -O /tmp/xtreamport.ipk "https://raw.githubusercontent.com/abdulla-ahmed/m3ureader/main/enigma2-plugin-extensions-xtreamport_1.1_all.ipk" && opkg install --force-reinstall /tmp/xtreamport.ipk && init 4 && sleep 5 && init 3
```

الأمر ينزّل الحزمة ويثبتها ثم يعيد تشغيل الواجهة (بدون ريبوت).

## طريقة الاستخدام

1. افتح **Xtream Port** من قائمة البلكنات.
2. افتح العنوان الظاهر على الشاشة من متصفح الموبايل (على نفس الشبكة)، مثل `http://192.168.1.10:8004`
3. أضف رابطاً أو ارفع ملفاً، واكتب له اسماً (اختياري).
4. اخرج من البلكن، ثم افتح **M3U Reader** من E2iPlayer.

## حذف البرنامج

```bash
opkg remove enigma2-plugin-extensions-xtreamport && init 4 && sleep 5 && init 3
```

الروابط والملفات المحفوظة في `/media/hdd/m3ureader` لا تُحذف.
