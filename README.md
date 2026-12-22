<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/about/logo-dark.svg">
    <img src="docs/about/logo.svg" height="84" alt="CyberStrategy Workbench">
  </picture>
</p>
<!-- /logo -->

# CyberStrategy Workbench

Five worksheets for whoever leads security in an organization. They run in the browser as one page, with nothing to install, and nothing you write is sent or saved.

**[Open the workbench](https://siteq8.github.io/cyberstrategy-workbench/)**

<img src="docs/about/shot-en.webp" width="100%" alt="The 90 day plan: three months across, and people, process, technology and governance down">

## The worksheets

| Worksheet | What you do in it | What comes out |
|---|---|---|
| 90 day plan | Fill twelve boxes: people, process, technology and governance over three months | One page with the boxes you filled |
| Stakeholders | Enter each person with their influence, interest and where they stand today | A map in four quarters and a table |
| Roadmap | Enter initiatives with priority, due quarter and effort, and four SWOT lists | A list sorted by priority |
| Policies | Choose one of six drafts and enter the organization, owner, scope and review cycle | A policy draft |
| Board brief | Enter up to six figures, the top risks, the results and the request | A one page brief with the first three initiatives of the roadmap |

Everything that comes out is copied as text into your own document.

The six policy drafts are vulnerability management, cloud security, artificial intelligence, access control, incident response and data classification. They are in English.

## How the brief judges exposure

The brief gives one word for exposure, from two of the figures alone, and leaves it out when either is missing.

| Exposure | Rule |
|---|---|
| Elevated | MFA coverage under 60%, or more than 48 hours to detect |
| Low | MFA coverage of 90% or more, and 8 hours or less to detect |
| Moderate | Everything between |

## Run it yourself

```bash
git clone https://github.com/SiteQ8/cyberstrategy-workbench.git
cd cyberstrategy-workbench
python3 -m http.server 8000 --directory docs
```

The whole tool is `docs/index.html`. The drafts are in the `DRAFTS` object near the end of the file.

## Limits

- The page keeps nothing. Copy your work before you close it or reload it.
- The deadlines in the policy drafts are common starting points, not requirements of any regulator. Check them against the rules that bind you.
- The drafts are templates and no substitute for legal review.

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

CyberStrategy Workbench is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). When boards or regulators start asking for a new figure, it is added to the brief here, and the chapter’s list of what to report is updated from it. It adds:

- An exercise in ranking initiatives by risk before the budget is shared out (chapter 5, Principles of Security Engineering and Risk)
- A one page brief that answers what a board asks: the risks, the results and the request (chapter 21, People, Culture and Workforce)
- The first 90 days of a new security leader, planned in four areas (chapter 21, People, Culture and Workforce)

The [About page](https://siteq8.github.io/cyberstrategy-workbench/about/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

خمس أوراق عمل لمن يقود أمن المعلومات في مؤسسته، من خطة أول 90 يوما إلى الموجز الذي يعرض على المجلس.

أعدها [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

إذا بدأت المجالس أو الجهات التنظيمية تسأل عن رقم جديد يضاف إلى ورقة الموجز هنا، ثم تعدل عليها قائمة ما يرفع إلى المجلس في الفصل.

- تمرين في ترتيب المبادرات بحسب الخطر قبل توزيع الميزانية (الفصل 3، إدارة المخاطر)
- موجز من صفحة واحدة يجيب عن أسئلة المجلس: ما المخاطر، وما الذي أنجز، وما المطلوب (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- خطة الأيام التسعين الأولى لمن يتولى قيادة أمن المعلومات (الفصل 19، المسيرة المهنية في أمن المعلومات)

في [صفحة عن الأداة](https://siteq8.github.io/cyberstrategy-workbench/about/ar/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## License

MIT. See [LICENSE](LICENSE).
