# Can Anthropic's Economic Index be linked with LinkedIn data to study AI's effect on jobs?

*Assessment compiled December 2026. Economic Index coverage figures come from the 26 June 2026 data release (April–May 2026 data).*

**Short answer:** yes, but only by matching **aggregate tables**, not individual people. The two sources line up best at the level of **country (or Indian state) × occupation × month**.

- **ADB developing member countries:** the benefit is moderate. The link is workable for about **18 of the 41 countries**, and it covers mainly their formal, urban, white-collar workers.
- **India on its own:** the benefit is high and the link is very workable, because India is among the largest markets for both sources and both report by state. **India is the better place to pilot.**

*Disclosure: the Economic Index is Anthropic's data, and this assessment was drafted with Claude, which Anthropic makes. It aims to be even-handed about the data's limits.*

---

## 1. What each source offers

| | Anthropic Economic Index | LinkedIn |
|---|---|---|
| What it measures | How people **use** Claude: the tasks they ask for help with, whether Claude does the task for them or works alongside them, and whether it's for work or personal use | Labour-market **outcomes**: hiring rates, job adverts, skills added to profiles, job moves, migration, AI talent |
| Geography | Countries (121 published) and states or provinces within some countries (including 27 Indian states) | Countries, regions and cities |
| Job categories | US occupation codes (SOC) and O*NET tasks. Countries get occupation shares; larger countries also get detailed metrics by broad occupation group | LinkedIn's own job-title and skills taxonomy, which maps to the international occupation codes (ISCO) |
| How often | Monthly snapshots, released every few months since early 2025. The definitions have changed between releases, so the time series is short | Monthly, going back to about 2015 |
| Access | Open download, CC-BY licence | **Public:** country-level hiring rates, AI skill and AI hiring indicators (via OECD.AI and the Stanford AI Index), and World Bank–LinkedIn datasets on skills and migration. **Detailed:** LinkedIn's "Data for Impact" programme for multilateral institutions, run in a secure "clean room" where only aggregates leave. **Commercial:** Revelio Labs and similar vendors |
| What you can't do | No firm or individual identifiers, and API usage has no geography | No individual-level data leaves LinkedIn |

### How the link works

1. Translate the US occupation codes into international ones (SOC → ISCO-08).
2. Build an **"actual AI use" score for each occupation and country**: Claude's share of usage for that occupation, scaled by how many people work in it (from ILOSTAT or national labour-force surveys).
3. Add the **automation share** for each occupation. Automation means Claude does the task; augmentation means the person works with Claude.
4. Relate these scores to LinkedIn outcomes: hiring, the share of junior hires, job adverts, the skills employers ask for, and job moves.

This is the main thing the link adds to the literature in [`literature-review.md`](literature-review.md). Those studies measure **potential exposure** to AI. This would measure **actual use**, and it can separate **automating** uses from **augmenting** ones.

---

## 2. ADB developing member countries

### Coverage in the May 2026 Economic Index data

| Coverage | Countries |
|---|---|
| **Full occupation-group detail (18)** | India, Indonesia, Pakistan, Thailand, Viet Nam, Philippines, Malaysia, Bangladesh, Kazakhstan, Nepal, Sri Lanka, Uzbekistan, Georgia, Azerbaijan, Mongolia, plus Cambodia, Armenia and Kyrgyz Republic (occupation shares only) |
| **Not published (20)** | **PRC** (Claude isn't offered there, and LinkedIn left China in 2023), all **Pacific** members including Fiji and Papua New Guinea, Afghanistan, Bhutan, Lao PDR, Maldives, Myanmar, Tajikistan, Turkmenistan, Timor-Leste |
| Possible benchmarks | Korea, Singapore and Taipei,China are covered. Hong Kong, China is not |

The 41 countries checked are ADB's borrowing developing members; check the list against ADB's current membership. A country missing from the release means its data did not meet Anthropic's publication thresholds (or Claude is not offered there), not that usage is zero.

### Benefits

- It gives a cross-country measure of actual AI use, by occupation, to place alongside the potential-exposure work in ADB's April 2026 Asian Development Outlook special topic and ADB's 108-country exposure working paper.
- LinkedIn's monthly outcomes help fill gaps where labour-force surveys are infrequent or out of date.
- It can test whether **automation-heavy uses** go with weaker hiring, and **augmentation-heavy uses** with stronger skill demand, across countries at different income levels.
- There is a precedent: ADB and LinkedIn's 2022 *Digital Jobs and Digital Skills* report used LinkedIn data for India, Indonesia, Malaysia and the Philippines.

### Main risks

1. **Who is represented.** Both sources capture mostly formal, urban, English-using service workers. In most developing member countries the bulk of employment is informal or agricultural, so any results apply to only a thin slice of the workforce. Reweighting against labour-force surveys helps but doesn't solve this.
2. **Claude is one AI provider.** In many of these countries other AI tools have a larger share of users. Claude usage also rises with income (about 0.7% more per 1% higher GDP per head). So compare occupations within a country, and changes over time, rather than levels across countries.
3. **US task definitions.** O*NET describes how tasks are done in the US, which may not match these economies, and the SOC → ISCO translation is approximate.
4. **Short, changing time series.** The Economic Index has only about a year of comparable snapshots, so any study would rest on short-run correlations rather than causal estimates.
5. **Data access.** Occupation-by-country LinkedIn data probably needs a formal Data for Impact agreement.

### Verdict

Worth doing for the 18 covered countries as an **observational, cross-country panel**. Don't use it for estimates across all 41 countries, and present it as evidence about the formal, digitally connected workforce.

---

## 3. India

### Why India works better

- **Scale in both sources.** India has **7.1% of all Claude.ai use**, second only to the US. It is also LinkedIn's second-largest market, with an estimated 160 million+ members.
- **State detail in both sources.** The Economic Index publishes **27 Indian states**, with occupation detail for the larger ones. Maharashtra 17.7%, Karnataka 12.7%, Delhi 11.0% and Tamil Nadu 9.9% together account for just over half of India's use. LinkedIn also reports by state and city.
- **Usage fits the sectors that matter.** Computer and mathematical occupations are **26%** of India's Claude use. In Anthropic's India brief, India has the highest share of software-related use of any country (45%). Education (15%) and arts, design and media (12%) follow. These are the IT, outsourcing (BPO) and corporate-centre jobs that are well covered on LinkedIn and central to India's services exports.
- **A policy question with clear stakes.** Whether **junior or fresher hiring** in IT services is falling where AI use is heaviest is exactly the question the US and UK LinkedIn-based studies are asking.
- India's automation share is 52%, slightly above other covered countries, which makes the automation-versus-augmentation comparison worth testing.

### Design

A **state × occupation × quarter panel**:

- **AI-use side:** occupation shares and the automation share from the Economic Index.
- **Outcome side:** LinkedIn hiring rates (already published monthly for India), the share of entry-level hires, job adverts, AI skills added to profiles, and moves between states and abroad.
- **Validation:** check results against official and other job-market sources: the Periodic Labour Force Survey (quarterly urban data), EPFO payroll records and the Naukri JobSpeak index.

### Limits

- Use per person is low (index 0.30, below 1 means under-represented), so data thins out quickly beyond the top states and beyond software work.
- Close to 90% of Indian employment is informal (ILO estimates), so findings describe the formal, digital workforce only.
- Claude is a minority AI tool in India, where ChatGPT is widely reported as having its second-largest user base. Treat Claude use as a **proxy** for AI use and cross-check against other sources where possible.

### Verdict

**High benefit and highly workable** for the formal IT and services labour market. Running India first would test the method before extending it across developing member countries.

---

## 4. Next steps

1. Build the occupation-by-country AI-use table from the Economic Index releases (open data).
2. Pair it with **public** LinkedIn indicators (hiring rates, AI skill penetration, AI hiring) for a first, country-level look.
3. Prepare the occupation-code translation and the employment weights.
4. Propose an India-first study to LinkedIn's Data for Impact programme, building on the 2022 ADB partnership.

---

## Sources

- [Anthropic Economic Index](https://www.anthropic.com/economic-index) · [June 2026 report: Cadences](https://www.anthropic.com/research/economic-index-june-2026-report) · [January 2026 report: Economic primitives](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report) · [March 2026 report: Learning curves](https://anthropic.com/research/economic-index-march-2026-report)
- [Economic Index data documentation, June 2026 release (Hugging Face)](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_06_26/data_documentation.md)
- [Anthropic India brief](https://anthropic.com/research/india-brief-economic-index) · [September 2025 geography report](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report) · [Business Today on India's Claude usage](https://www.businesstoday.in/amp/technology/story/india-ranks-low-on-claude-usage-but-coding-and-job-tasks-dominate-usage-anthropic-report-522386-2026-03-25)
- [Anthropic supported countries](https://anthropic.com/supported-countries)
- [LinkedIn Data for Impact](https://economicgraph.linkedin.com/data-for-impact) · [LinkedIn clean rooms](https://economicgraph.linkedin.com/blog/balancing-member-privacy-and-data-impact-piloting-clean-rooms) · [LinkedIn Economic Graph](https://economicgraph.linkedin.com/)
- [ADB–LinkedIn, Digital Jobs and Digital Skills (2022)](https://www.adb.org/sites/default/files/publication/829711/digital-jobs-digital-skills.pdf) · [ADB news release](https://www.adb.org/news/digital-skills-critical-jobs-asia-and-pacific-says-adb-linkedin-report)
- [ADB Asian Development Outlook, April 2026 special topic](https://www.adb.org/sites/default/files/publication/1135881/ado-april-2026-special-topic.pdf) · [ADB: Workers' exposure to AI across development stages](https://www.adb.org/publications/workers-exposure-artificial-intelligence) · [ADBI: AI and labor market transitions in Asia](https://www.adb.org/adbi/publications/artificial-intelligence-and-labor-market-transitions-in-asia)
- [World Bank–LinkedIn data catalog](https://datacatalog.worldbank.org/search/dataset/0038044) · [World Bank green skills via Prosperity Data360](https://blogs.worldbank.org/en/opendata/linkedin-green-skills-data-available-in-77-countries-via-prosper) · [Brookings on LinkedIn coverage in Africa](https://www.brookings.edu/articles/figures-of-the-week-digital-skills-and-the-future-of-work-in-africa/)
- [LinkedIn India membership (NewsBytes)](https://www.newsbytesapp.com/news/business/linkedins-user-base-in-india-grows-20-in-a-year/tldr) · [YourStory interview](https://yourstory.com/2025/09/india-linkedin-biggest-market-country-manager-networking-platform)
- [ILO on generative AI in ASEAN labour markets](https://www.ilo.org/resource/article/navigating-generative-ai%E2%80%99s-transformations-asean-labour-markets)
