# israel-legal-deadlines

מאגר נתונים פתוח של מועדי הגשה והתיישנות בהליכים אזרחיים ומנהליים בישראל.
Open dataset of civil and administrative filing deadlines and limitation periods in Israel.

Publisher / מפרסם: Kobi Bell Law Firm - kobibell.com  ·  License / רישיון: CC BY 4.0  ·  Rows / שורות: 33  ·  Verified on / אומת ב: 2026-12-17

## עברית

### מה במאגר
כל שורה היא מועד משפטי אחד שמופיע באתר kobibell.com במחשבוני המועדים, עם הכלל והמקור כפי שנכתבו באתר. המאגר אינו מוסיף טענה שאינה באתר. תחומי המשפחה, הביטוח, התאונות וההוצאה לפועל אינם כלולים.

### קבצים
- `deadlines.json` – כל הרשומות, עם מטא־נתונים.
- `deadlines.csv` – אותן רשומות, UTF-8 עם BOM (נפתח נכון באקסל).
- `build_dataset.py` – הסקריפט שמפיק את הקבצים מנתוני המחשבונים.

### שדות
| שדה | משמעות |
|---|---|
| `id` | מזהה השורה, זהה לבחירה במחשבון (`#m=<id>`) |
| `topic_he`, `topic_en` | הנושא בעברית ובאנגלית |
| `deadline`, `unit` | משך המועד (`day`, `month`, `year`) |
| `starts_from` | האירוע שממנו נספר המועד (ריק כשהאתר אינו קובע אירוע אחד) |
| `law_he`, `section` | החוק והסעיף, רק כפי שהם כתובים באתר; ריק כשהאתר אינו מציין |
| `source_url` | קישור רשמי לחוק באתר הכנסת (לפי מזהה החוק המאומת באתר); ריק כשאין חוק מזוהה בשורה |
| `source_text_he` | הכלל והמקור בלשון האתר |
| `kobibell_page` | כתובת העמוד באתר |
| `calculator_url` | אותו עמוד עם הבחירה מסומנת |
| `verified_on` | תאריך ההתאמה לטקסט האתר |

### הערות חשובות
- `verified_on` מתעד התאמה לטקסט שבאתר ולעמודים שבבנייה הנוכחית, ולא בדיקה עצמאית חדשה מול המקור הרשמי.
- המידע כללי ומשוער ואינו ייעוץ משפטי. מועד ההמצאה, שבתות, חגים ופגרות יכולים לשנות את המועד, והמועד המחייב כתוב במסמך או בהודעה עצמם.

### עמודים באתר
- [מחשבון מועדים להגשה / Filing deadlines calculator (24)](https://kobibell.com/machshevon-moadim.html)
- [התנגדות לתוכנית בנייה / Objection to a planning scheme (2)](https://kobibell.com/machshevon-hitnagdut-letochnit.html)
- [מחשבון התיישנות / Limitation periods calculator (3)](https://kobibell.com/machshevon-hityashnut-tviaa.html)
- [רשות ערעור בבית הדין לעבודה / Leave to appeal, labour court (4)](https://kobibell.com/machshevon-rashut-erur-avoda.html)
- [נתונים רשמיים ומועדים להורדה / Open data hub](https://kobibell.com/nitunim-rasmiyim-2026.html)

### רישיון וציטוט
CC BY 4.0. חובה לציין: **Kobi Bell Law Firm - kobibell.com**. ראו `LICENSE`.

## English

### What is in the dataset
Each row is one civil or administrative legal deadline that already appears on kobibell.com, in its deadline calculators, with the rule and source as written on the site. The dataset adds no claim that is not on the site. Family law, insurance, accidents and enforcement-office (execution) matters are excluded.

### Files
- `deadlines.json` – all records with metadata.
- `deadlines.csv` – the same records, UTF-8 with BOM (opens correctly in Excel).
- `build_dataset.py` – the script that generates both files from the calculators' data.

### Fields
| Field | Meaning |
|---|---|
| `id` | Row id, identical to the calculator choice (`#m=<id>`) |
| `topic_he`, `topic_en` | Topic in Hebrew and English |
| `deadline`, `unit` | Length of the period (`day`, `month`, `year`) |
| `starts_from` | The event the period runs from (Hebrew; empty where the site names no single event) |
| `law_he`, `section` | Statute and section exactly as stated on the site; empty where the site gives none |
| `source_url` | Official Knesset page of the statute (from the site's verified law ids); empty where the row names no identified statute |
| `source_text_he` | The rule and its source as worded on the site |
| `kobibell_page` | Full URL of the page on the site |
| `calculator_url` | The same page with the choice preselected |
| `verified_on` | Date the row was matched against the site text |

### Notes
- `verified_on` records a match against the site text and pages in the current build, not a fresh independent check against the official source.
- General and approximate information, not legal advice. Service dates, holidays and court recesses can change a deadline; the binding date is the one written in the document or notice itself.

### Pages
- [מחשבון מועדים להגשה / Filing deadlines calculator (24)](https://kobibell.com/machshevon-moadim.html)
- [התנגדות לתוכנית בנייה / Objection to a planning scheme (2)](https://kobibell.com/machshevon-hitnagdut-letochnit.html)
- [מחשבון התיישנות / Limitation periods calculator (3)](https://kobibell.com/machshevon-hityashnut-tviaa.html)
- [רשות ערעור בבית הדין לעבודה / Leave to appeal, labour court (4)](https://kobibell.com/machshevon-rashut-erur-avoda.html)
- [נתונים רשמיים ומועדים להורדה / Open data hub](https://kobibell.com/nitunim-rasmiyim-2026.html)

### License and citation
CC BY 4.0. Attribution required: **Kobi Bell Law Firm - kobibell.com**. See `LICENSE`.

Suggested citation: Kobi Bell Law Firm - kobibell.com, "israel-legal-deadlines", 2026, https://kobibell.com/nitunim-rasmiyim-2026.html
