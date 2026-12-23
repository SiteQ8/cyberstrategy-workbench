# <img src="docs/about/mark.svg" width="36" height="36" alt="" align="center"> CyberStrategy Workbench

<!-- film -->
![Ten seconds of the workbench: the last box of the plan, an initiative marked critical that goes to the top, and the brief for the board that takes it over](docs/about/flow.gif)

From your first 90 days in the job to the brief for the board.

**[Open it](https://siteq8.github.io/cyberstrategy-workbench/)** | [How it works](https://siteq8.github.io/cyberstrategy-workbench/about/) | [بالعربية](#بالعربية)
<!-- /film -->

Five worksheets on one page in the browser. There is nothing to install, and nothing you write is sent or saved.

## The worksheets

| Worksheet | What you do in it | What comes out |
|---|---|---|
| 90-day plan | Fill twelve boxes: people, process, technology and governance over three months | One page with the boxes you filled |
| Stakeholders | Enter each person with their influence, interest and where they stand today | A map in four parts and a table |
| Roadmap | Enter initiatives with priority, due quarter and effort, and four SWOT lists | A list sorted by priority |
| Policies | Choose one of six drafts and enter the organization, owner, scope and review cycle | A policy draft |
| Board brief | Enter up to six figures, the top risks, the results and the request | A one-page brief with the first three initiatives of the roadmap |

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
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

Chapter 21 of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), says which head of security gets the budget: the one who brings the board a crosswalk, a notification register, the result of a resilience test and a plan for people. The brief is the page that goes on top of them.

CyberStrategy Workbench is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
من أول 90 يوما لك في المنصب إلى موجز مجلس الإدارة.

**[افتحها](https://siteq8.github.io/cyberstrategy-workbench/)** | [شرحها](https://siteq8.github.io/cyberstrategy-workbench/about/ar/)
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

في فصل الحوكمة من كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) أن تقرير المجلس يجيب عن أسئلة المجلس لا عن أسئلة الفنيين، ما أهم المخاطر وما الذي يحتاج إلى قرار أو مال، وعلى هذه الأسئلة رتبت ورقة الموجز.

&rlm;CyberStrategy Workbench من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## License

MIT. See [LICENSE](LICENSE).
