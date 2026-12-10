# Apollo Hospitals Appointment No-Show and Patient Engagement Analysis

## Project overview

This project analyses Apollo Hospitals appointment data to understand booking volume, no-show behaviour, patient engagement, demographic patterns, financial exposure, doctor utilisation, and service quality.

Each row in the fact dataset represents one appointment. The doctor dimension is joined on `doctor_id` for doctor-level experience and consultation-fee analysis.

## Project objectives

The dataset contains 75,000 appointments, including 72,652 appointments with final outcomes and 55,275 completed appointments.

The analysis covers:

- Monthly, quarterly, and yearly appointment trends.

- Appointment outcomes and official no-show rate.

- Booking-channel volume, mix, and no-show risk.

- No-show patterns by specialty, city, lead time, time of day, weekend status, and appointment type.

- Reminder effectiveness and prior no-show history.

- Membership, repeat-visit, first-time-patient, age, gender, chronic-condition, and visit-reason analysis.

- Estimated no-show revenue exposure and completed revenue by specialty, appointment type, and city.

- Payment-mode mix and insurance-related out-of-pocket payment.

- Doctor utilisation, waiting time, consultation duration, satisfaction, experience, and consultation fee.

## Data files

- `data/apollo_appointments_fact.csv` — 75,000 appointment records and 52 columns.

- `data/apollo_doctors_dim.csv` — 320 doctor records and 15 columns.

- `data/Data Dictionary.docx` — field definitions supplied with the project.

## Methodology rules

- Scheduled appointments are excluded from official no-show-rate denominators because their final outcome is not known.

- Official no-show rate is calculated as:

   `No-Show / (Completed + No-Show + Cancelled) × 100`

- Waiting time, satisfaction, consultation duration, and utilisation are analysed only for Completed appointments.

- Revenue analysis is restricted to Completed appointments.

- Literal `None` values are retained where they represent non-applicable fields.

- No-show revenue is reported as estimated opportunity because no-show rows contain zero realised revenue.

## Main findings

- The official no-show rate is approximately 15.94% among appointments with a known final outcome.

- Psychiatry has the highest specialty no-show rate, while Neurology has the lowest.

- Ahmedabad has the highest city no-show rate, while Pune has the lowest.

- Home Visits and Video Consults have higher no-show rates than In-Clinic appointments.

- Reminder groups have lower observed no-show rates than the No Reminder group.

- Apollo members have lower observed no-show rates than non-members.

- First-time patients have a high observed no-show rate but no completed appointments, so this result is documented as a data-quality observation.

- Estimated gross listed-fee opportunity associated with no-shows is approximately Rs 1.97 crore.

- Gastroenterology has the highest average utilisation, while Psychiatry has the lowest; the difference is small.

- Consultation duration and satisfaction have almost no linear correlation in this dataset.

- Doctor experience has a positive relationship with consultation fee, particularly within specialties.

## Repository contents

- `notebooks/Apollo_EDA_Final.ipynb` — final analysis notebook.

- `data/` — source datasets and data dictionary.

- `outputs/` — exported CSV summary tables from the analysis.

- `README.md` — project documentation.

## Running the notebook

The notebook was tested with Python 3.15 and the following packages:

`pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`, `ipykernel`, and `openpyxl`.

The notebook uses portable relative paths. Keep the repository structure unchanged, with the notebook inside `notebooks/` and the datasets inside `data/`.

Open the notebook in VS Code, select a Python environment with the required packages, and run all cells from the beginning.
