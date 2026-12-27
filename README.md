# Hi, I’m Akshay Kumar Mandal 👋

**Seeking a part-time internship in London in software development or data analysis.**

I’m a final-year BSc Computer Science student at the **University of Roehampton**, expecting to graduate in **April 2027**. I work with Python to analyse data and I’m designing navigation tools that help people plan journeys in English and Nepali.

**Tools** · Python · pandas · NumPy · Matplotlib · Jupyter Notebook · Microsoft Excel

## UK house prices across nine English regions

*Data visualisation coursework · Python and pandas*

I analysed **148,275 area-by-month records** from the October 2025 UK House Price Index release. I wanted to know whether the regions with the highest prices also had the fastest growth.

| Region | Average price, October 2025 | Annual change |
| :--- | ---: | ---: |
| London | £547,468 | −2.4% |
| North East | £163,153 | +5.0% |

London had the highest average price, yet prices fell over the year. The North East had the lowest average price and the fastest growth. I kept the regions in the same order across both charts so readers could compare them directly.

I also tracked **250 months** of national prices and compared four property types. I used area codes to separate national, regional and local records, and kept valid overall prices when individual property types had missing values.

<details>
<summary>Python example · Checking for missing or duplicate months</summary>

This example checks a UK-only DataFrame with a parsed date column. A row count alone could miss a duplicated month paired with a missing one.

```python
import pandas as pd

def check_uk_prices(uk_prices):
    expected = pd.period_range("2005-01", "2025-10", freq="M")
    months = uk_prices["Date"].dt.to_period("M")
    assert months.is_unique
    assert set(months) == set(expected)
    assert uk_prices["AveragePrice"].notna().all()
    assert uk_prices["AveragePrice"].gt(0).all()
```

</details>

## Software and AI projects

### Smart Travel Assistant for Nepal · Final-year project in design

> “I have six hours in Kathmandu and a limited budget. What can I visit if it rains?”

I’m designing a mobile-friendly assistant for **Kathmandu and Pokhara**. I plan to rank destinations by interests, distance and budget, check whether the route fits the time available and use a five-day forecast to suggest alternatives. I’ll test whether equivalent questions in Nepali and English get equally useful answers.

### AI Mapper · In development

I’m exploring how a navigation app can clarify a destination before giving directions. Here’s an example of the interaction I’m designing.

> **Traveller** · Take me to Stratford.  
> **AI Mapper** · Do you mean Stratford station or Stratford International?  
> **Traveller** · The one where I can catch the Central line.

The last answer points to Stratford station. I want the app to recognise a useful clue even when someone doesn’t know the full station name.

### AI ethics and algorithmic bias · Group literature review

For our machine learning presentation, I reviewed research on bias in models trained on electronic health records. My section examined how researchers measured fairness and checked performance across patient groups.

## Experience and background

I have nearly a year of retail experience at Co-op and a local convenience shop. Busy shifts taught me to listen carefully, ask clear questions and coordinate with colleagues. I speak **English, Nepali and Hindi**.

- **Learning interests** · Software testing, technical documentation and AI evaluation
- **Earlier education** · Higher secondary education at Monastic School, Nepal
- **Certification** · UK First Aid Certificate
