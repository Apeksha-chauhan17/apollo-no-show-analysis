# Apollo Hospitals: Appointment No-Show and Patient Engagement Analysis

Exploratory data analysis in Python of 75,000 hospital appointments across 15 Indian cities (2022 to 2024). The goal is to find out why patients miss appointments, what it costs, and how to reduce it.

**Full analysis:** [apollo_no_show_analysis.ipynb](apollo_no_show_analysis.ipynb)

## Key results

| Metric | Value |
|---|---|
| Overall no-show rate | 15.94% |
| Estimated revenue lost to no-shows | Rs 1.62 crore (22% of revenue earned) |
| No-show rate with no reminder | 30.2% |
| No-show rate with SMS + WhatsApp + Call | 11.4% |

## Main insights

- **Reminders:** the first SMS is linked to the biggest drop in no-shows, from 30.2% to 16.3%.
- **Appointment type:** home visits (26.2%) have more than double the no-show rate of in-clinic visits (12.2%).
- **Specialty:** Psychiatry (24.5%) is the highest and Neurology (10.7%) is the lowest.
- **Timing:** evenings, weekends and bookings made many days ahead have more no-shows.
- **No real difference:** gender, chronic condition and visit reason.
- **Doctor fees:** experience and fee are strongly linked within a specialty, but the link looks weak when all doctors are mixed together.

## Data issue found

In the `is_first_visit` column, no first visit is marked as completed, so the column is not reliable. Patient history was rebuilt using appointment dates. After this, first-time (15.6%) and repeat patients (16.2%) have almost the same no-show rate.

## Recommendations

1. Send at least one reminder for every appointment.
2. Add WhatsApp and a call for home visits, Psychiatry and Dermatology.
3. Ask patients to confirm 1-2 days before if they booked more than 7 days ahead.
4. Follow up personally with patients who have two or more past no-shows.

## Method

- No-show rate = No-Show / (Completed + No-Show + Cancelled). Scheduled appointments are excluded.
- Revenue, wait time, satisfaction and utilisation use completed appointments only.
- `None` means "does not apply". It is not treated as a missing value.
- Lost revenue is an estimate, based on the average revenue of completed visits with the same specialty and appointment type.

## Files

| File | Description |
|---|---|
| `apollo_no_show_analysis.ipynb` | Full analysis with code, charts and insights |
| `apollo_appointments_fact.csv` | 75,000 appointments, 52 columns |
| `apollo_doctors_dim.csv` | 320 doctors, 15 columns |
| `Data Dictionary.docx` | Meaning of each column |

## How to run

1. Download all the files into one folder.
2. Install the libraries: `pip install pandas matplotlib jupyter`
3. Open `apollo_no_show_analysis.ipynb` in Jupyter and run all cells.

**Tools:** Python, pandas, Matplotlib, Jupyter Notebook
