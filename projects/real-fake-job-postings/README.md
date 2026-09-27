# Real or Fake Job Postings — Visual Analysis

An exploratory data-visualization project examining **17,880 job postings** to compare legitimate and fraudulent listings across employment type, salary, experience requirements, telecommuting, and company-logo availability.

## Project approach

The reproducible R/Quarto workflow:

- cleans and standardizes the job-posting data with `tidyverse` and `janitor`;
- separates salary ranges and derives an average-salary field;
- creates two univariate, one bivariate, one trivariate, and one quadrivariate visualization;
- produces categorical and numeric descriptive tables; and
- presents every visual with a concise interpretation for nontechnical readers.

## Selected findings

- Full-time roles represent nearly 65% of all listings.
- Salary values are strongly right-skewed, with most reported salaries below $70,000 and a small number of extreme values.
- Full-time roles have the widest observed salary spread.
- Fraudulent postings appear more often among telecommuting listings without a company logo.
- Fraudulent postings concentrate in entry-level, full-time roles.
- The dataset contains 17,014 legitimate and 866 fraudulent postings.

## Files

| File | Description |
|---|---|
| [`visual-analysis-report.pdf`](visual-analysis-report.pdf) | Final nine-page visual report |
| [`visual-analysis-report.docx`](visual-analysis-report.docx) | Editable report document |
| [`analysis.qmd`](analysis.qmd) | Reproducible Quarto/R source |
| `real_fake_job_postings.csv` | Source dataset with 17,880 rows and 18 fields; available directly from the portfolio project page |

## Tools and skills

R, Quarto, tidyverse, ggplot2, janitor, exploratory data analysis, descriptive statistics, multivariate visualization, and data storytelling.
