# Event Media Sorter

A free tool for event photographers and videographers. It copies a folder of footage into a clean structure, sorted by date and type, and names every photo and video after the event.

The interface is in Arabic and English. It runs in your browser with nothing to install, and your files never leave your computer.

## Example

```
C7918.MP4   ->  PowerElec_Sorted/2026-12-20/Video/PowerElec_2026-12-20_001.mp4
C7919.MP4   ->  PowerElec_Sorted/2026-12-20/Video/PowerElec_2026-12-20_002.mp4
```

## How to use

1. Download `event-media-sorter.html` and open it in Chrome or Edge on a computer.
2. Type the event name.
3. Choose the footage folder.
4. Choose a different folder for the sorted copy.
5. Check the preview, then start copying.

## What it does

- Copies only. It does not change, move or delete your originals.
- Sorts into `Photos`, `RAW`, `Video`, `Audio` and `Other`.
- Gives a RAW file, its JPEG and its XMP file the same number.
- Checks the size of every copied file.
- Saves `file-list.csv` with the old and new name of every file.

## Limits

- Photo dates come from the camera data in JPEG and common RAW files. Videos, and photos without that data, use the file's modified date.
- Copied files get today's date as their modified date. The original date is kept in the file name and in `file-list.csv`.
- It does not work in Safari, Firefox or on phones.
- This is an early version. Keep your originals until you have checked the copies.

## Feedback

Found a problem or have an idea? Open an issue, in Arabic or English.

## About

Made by Monther Gbagah, a video producer in Tripoli, Libya, with coding help from Claude.

---

<div dir="rtl">

## بالعربي

أداة مجانية لمصوري الفعاليات. تنسخ ملفات التصوير وترتبها حسب التاريخ والنوع، وتسمّيها باسم الفعالية. الملفات الأصلية ما تتغيرش، وكل شي يتم على جهازك.

**الاستخدام:** نزّل ملف `event-media-sorter.html` وافتحه في Chrome أو Edge على الكمبيوتر، واكتب اسم الفعالية، واختار فولدر التصوير وفولدر الحفظ، وراجع النتيجة قبل النسخ.

ما تمسحش الملفات الأصلية قبل ما تتأكد من النسخ.

</div>
