# السجل العمراني لسوريا · Syria Urban Record

**خريطة تاريخية للتوسع العمراني، 1906–2020**
**A historical map of urban expansion, 1906–2020**

إعداد: عبد الرحمن الجلود، باكس ميموريا
Prepared by Abdulrahman Al Jaloud, Pax Memoria

---

## بالعربية

يعرض هذا المستودع كيف نمت أربع عشرة مدينة سورية منذ أقدم الخرائط التفصيلية، ويعود أقدمها إلى عام 1906، حتى عام 2020، مع معالم مؤرَّخة وأضرار المباني حتى عام 2017. لكل مدينة نموذج تفاعلي ثلاثي الأبعاد يتنقل فيه القارئ بين السنوات.

الغرض من هذا العمل أن تكون البيانات مرجعًا مفتوحًا ومؤرَّخًا لمراقبة إعادة الإعمار، يستطيع الباحثون والصحفيون والمنظمات وسكان هذه المدن العودة إليه. لا يصف السجل حال المدن في كانون الأول/ديسمبر 2024 أو بعده، حيث تنتهي بيانات GHSL في عام 2020، وتنتهي تقييمات الأضرار في عام 2017.

- **الخريطة على موقع باكس ميموريا:** https://paxmemoria.org/syria-urban-record/
- **هذه النسخة:** افتح `index.html` من خادم ويب. النسخة الإنكليزية عبر `?lang=en`. لا تتضمن خطوط ثمانية، لأن رخصتها تقتصر على موقع باكس ميموريا، فتظهر الصفحات بخطوط النظام.
- **البيانات:** المجلد `data/` فيه حزمة لكل مدينة وحزمة للمدن الأربع عشرة، وتشرح صفحة `sources.html` محتواها.
- **المصادر والطريقة والحدود:** في `sources.html`.

## In English

This repository shows how fourteen Syrian cities grew from the earliest detailed maps, the oldest from 1906, to 2020, with dated landmarks and building damage up to 2017. Each city has an interactive 3D model in which readers move between the years.

The aim of this work is for the data to serve as an open, dated reference for monitoring reconstruction, which researchers, journalists, organisations, and the people of these cities can return to. The record does not describe the cities in December 2024 or later, because GHSL ends in 2020 and the damage assessments end in 2017.

- **The map on the Pax Memoria website:** https://paxmemoria.org/syria-urban-record/
- **This copy:** open `index.html` from a web server. The English version is at `?lang=en`. It does not include the Thmanyah fonts, whose licence covers the Pax Memoria website only, so the pages use system fonts.
- **Data:** the `data/` folder holds a package for each city and one for all fourteen cities, and `sources.en.html` describes what they contain.
- **Sources, method, and limitations:** in `sources.en.html`. The English text is a translation of the Arabic original, and the Arabic applies if the two differ.

## Run it locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765/.

## Licences

| Part | Licence |
|---|---|
| Website code, based on Paper Terrain by Alexander Chen | MIT, see `LICENSE` |
| Data, maps, and texts | CC BY-SA 4.0, see `LICENSE-CONTENT.md` |
| Built-up area (GHSL, European Commission JRC) | CC BY 4.0 |
| Building damage (UNITAR-UNOSAT) | CC BY-SA |
| Base map (OpenTopoMap, © OpenStreetMap contributors) | CC BY-SA |
| Three.js | MIT |

## How to cite

Abdulrahman Al Jaloud, Pax Memoria, "Syria Urban Record: A historical map of urban expansion, 1906–2020", 2026. Based on GHSL (European Commission, Joint Research Centre) and UNITAR-UNOSAT.

عبد الرحمن الجلود، باكس ميموريا، «السجل العمراني لسوريا: خريطة تاريخية للتوسع العمراني، 1906–2020»، 2026، اعتمادًا على GHSL وUNITAR-UNOSAT.
