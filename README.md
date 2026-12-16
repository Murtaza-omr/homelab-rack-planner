<!-- discoverability-v1 -->
<div align="center">

<img src="assets/banner.svg" alt="Homelab Rack Planner | مخطط راك السيرفرات المنزلي" width="100%"/>

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-Open_Now-e11d2e?style=for-the-badge)](https://murtaza-omr.github.io/homelab-rack-planner/)
[![GitHub Stars](https://img.shields.io/github/stars/Murtaza-omr/homelab-rack-planner?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/homelab-rack-planner/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Murtaza-omr/homelab-rack-planner?style=for-the-badge)](https://github.com/Murtaza-omr/homelab-rack-planner/commits)
[![Arabic / English](https://img.shields.io/badge/Arabic_%2F_English-bilingual-green?style=for-the-badge)](https://murtaza-omr.github.io/homelab-rack-planner/)

### ▶️ [جرّبه الآن مباشرة | Try the Live Demo](https://murtaza-omr.github.io/homelab-rack-planner/)

</div>

# مخطط راك السيرفرات المنزلي | Homelab Rack Planner

**المبرمج مرتضى | Programmer Mortada**

رابط المعاينة | Live preview: https://murtaza-omr.github.io/homelab-rack-planner/

## بالعربي

أداة حقيقية لتخطيط راك سيرفرات منزلي (Homelab) — فكرة منتشرة في أمريكا وأوروبا ونادرة بالعربية. لا أجهزة جاهزة ولا محاكاة: قائمة الأجهزة تبدأ فارغة وكل جهاز تدخله أنت، والإعدادات (جهد/قاطع/سعر…) تبدأ بقيم افتراضية ظاهرة قابلة للتعديل — عدّلها لأرقامك الحقيقية، وكل المؤشرات تُحسب فوراً في متصفحك وتُحفظ على جهازك فقط.

### ماذا يحسب؟
- الحمل الأقصى والمتوسط (واط) من خمول/ذروة كل جهاز وعامل الحمل.
- القدرة الآمنة للقاطع (جهد × أمبير × عامل قدرة × حد الحمل المستمر) ونسبة الاستخدام والتيار والهامش.
- استهلاك الكهرباء يومياً/شهرياً/سنوياً وتكلفته بسعرك.
- الحرارة BTU/hr وأطنان التبريد وتدفق الهواء المطلوب CFM و m³/h حسب ΔT، مع هامش أمان ومقارنة بالهواء المركّب فعلياً.
- زمن تشغيل UPS المتوقع من بطارية Wh والكفاءة والحمل الحرج، والبطارية اللازمة لهدفك.
- منظر مرئي للراك (U) ورسم الحمل حسب الجهاز وتنبيهات حقيقية (قاطع، امتلاء، UPS، هواء) وسجل أحداث.

### طريقة الاستخدام
1. افتح رابط المعاينة.
2. من تبويب «الأجهزة» أضف أجهزتك الحقيقية: الاسم، العدد، الارتفاع U، واط الخمول والذروة (مقاسة من UPS أو مقياس ذكي إن أمكن)، وعلّم الأحمال الحرجة.
3. من «الطاقة وUPS» اضبط الجهد والقاطع وسعر الكهرباء وبطارية UPS وارتفاع الراك.
4. من «التبريد» اضبط ΔT وحرارة الدخول وتدفق الهواء المركّب.
5. راجع لوحة التحكم والتنبيهات، وصدّر JSON/CSV أو استورد JSON أو اطبع التقرير أو امسح كل البيانات من تبويب «التقرير». زر اللغة يبدّل عربي/إنجليزي بالكامل.

ملاحظة صدق: زمن UPS وتدفق الهواء تقديرات هندسية بالمعادلات المعروضة داخل المشروع، لا ضمانات — جرّب فعلياً.

## English

A real homelab server-rack planner — common in the US/Europe, rare in Arabic. No preset devices, no simulation: the device list starts empty and every device is yours; settings (voltage/breaker/price…) start from visible editable defaults — set them to your real numbers, everything calculates instantly in your browser and is stored only on your device.

### What it calculates
- Peak and average load (W) from each device's idle/peak watts and your load factor.
- Safe circuit capacity (V × A × PF × continuous limit), utilization, current and headroom.
- Electricity use per day/month/year and its cost at your price.
- Heat BTU/hr, cooling tons, required airflow CFM and m³/h for your ΔT, with safety margin vs. actually installed airflow.
- Expected UPS runtime from battery Wh, efficiency and critical load, plus battery needed for your target.
- Visual rack (U) view, per-device load chart, live alerts (circuit, rack full, UPS, airflow) and an event log.

### How to use
1. Open the live preview link.
2. In **Devices**, add your real gear: name, quantity, height U, idle/peak watts (measured from a UPS or smart meter if possible), and mark critical loads.
3. In **Power & UPS**, set voltage, breaker, electricity price, UPS battery and rack height.
4. In **Cooling**, set ΔT, intake temperature and installed airflow.
5. Check the dashboard and alerts; export JSON/CSV, import JSON, print, or clear all data from **Report**. The language button switches fully between Arabic (RTL) and English (LTR).

Honesty note: UPS runtime and airflow are engineering estimates using the formulas shown inside the app, not guarantees — test in real life.

---
**المبرمج مرتضى | Programmer Mortada**

---

## 🔎 كلمات بحث | Keywords

**English:** homelab rack planner, server power calculator, UPS runtime, BTU cooling, breaker load, electricity cost, Arabic RTL, bilingual web app, real dashboard, Sabouna AI assistant, Programmer Mortada.

**بالعربي:** مخطط راك سيرفرات، حاسبة طاقة، زمن UPS، تبريد BTU، تكلفة كهرباء، تطبيق ويب عربي إنجليزي، لوحة تحكم حقيقية، مساعد صابونة AI، المبرمج مرتضى.

**Topics:** `homelab · rack-planner · server · ups · btu · calculator · self-hosted · arabic`

