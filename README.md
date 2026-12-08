# LLMs for Data Cleaning: Worth It? What's the Catch?

Turning SAcommunity.org free text into closed fields with the Gemini API.
Talk by Yong Kheng Beh at GDG Adelaide DevFest 2026.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kheng2023/gemini-data-cleaning/blob/main/gemini_data_cleaning.ipynb)

- **Notebook:** [`gemini_data_cleaning.ipynb`](gemini_data_cleaning.ipynb)
- **Slides:** [`slides.pdf`](slides.pdf)

## The idea

Volunteers have typed opening hours as free text for 15+ years
(`Mon, Wed, Fri 8.30am - 4pm`). The new site needs closed fields: a day from a fixed
list, 24-hour times and a public-holiday choice.

**Gemini proposes, code checks.** A response schema makes Gemini's answer the right
*shape*, but not *true*. So every row also carries the exact words it came from, and
plain code checks that the quote, the days and the times are really in the text.
Anything that fails goes to a person.

```
Data extraction › Preprocessing › Gemini API › Code checks › Import or review
```

## Run it

1. Get a free API key at <https://aistudio.google.com/apikey>.
2. Click **Open in Colab** above.
3. In Colab, open the 🔑 **Secrets** panel, add `GEMINI_API_KEY`, and give the notebook access.
4. Run all. `DEMO_LIMIT = 100` processes a small sample; set it to `None` for a full run.

Running locally: `export GEMINI_API_KEY=...`, then open the notebook in Jupyter.

> ⚠️ On the free tier, Google may use your prompts to improve its products. This demo
> only sends public open data. Don't send personal or private data on a free key.

## Results (full run, Gemini 3.5 Flash Lite)

| | |
|---|---|
| Listings with opening hours | 6,091 (3,830 distinct texts) |
| Cleaned | 5,405 (88.7%) |
| Sent to a person | 686 (11.3%) |
| Hand-read sample of cleaned listings | 18 of 20 fully right |
| Cost on the paid tier | US$1.83 (Batch API ≈ US$0.91); 96% of it is output tokens |

Examples of the checks catching Gemini during development:
- `Office 8am - 4pm`: Gemini added Mon–Fri, which the text never says.
- `Visiting hours … 11am-1pm and 3-8pm`: no days at all, and Gemini filled in all 7.
- `Public holidays 1pm - 7.30pm`: Gemini wrote 1.30pm.

## Limitations

The checks catch **wrong** rows, not **missing** ones, which is why the notebook also prints
a sample to read by hand.

- **A skipped row passes.** If Gemini leaves out a period (`Wed daylight saving 6pm`), no check can see it.
- **Wrong labels can pass** if they were copied from the text. Labels added by code can be wrong
  too: in `Weekends, Public and School Holidays 1:30pm`, "School Holidays" is read as a season.
- **Qualifiers are dropped:** "by prior appointment only", "or as needed", "most Wed".
- **Season wording on its own line** ("Closed during January and December") isn't tied to rows.
- **Ambiguous text goes to a person by design:** "Sunday morning - Friday", days stated on the
  line above the time, overnight hours (`5pm - 9am`), and a lunch break in a listing with
  several services.

Ideas for later:
- A schema field for frequency and season, instead of adding them to the label.
- A small labelled test set from the hand-read samples, so changes to the checks can be tested without Colab.

## Data

[SA Community Directory 2021](https://data.sa.gov.au/data/dataset/sacommunitydirectory),
data.sa.gov.au, licensed CC-BY. The notebook downloads it directly and only sends the
opening-hours column to Gemini, never names, phones or emails.

## Licence

Code: [MIT](LICENSE). The data is the State of South Australia's, under its own CC-BY licence.
