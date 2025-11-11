
# Detection of financial statemnet fraud using modified FMEA

This project develops a quantitative, governance-based framework to proactively detect and manage financial disclosure risks associated with financial statement fraud (FSF) in India’s pharmaceutical industry—a sector known for its regulatory intensity, concentrated ownership, and high compliance burden.


## objective

1. To create an integrated data-driven governance model that connects financial analytics with ethical oversight and board-level governance to:

2. Detect early signs of financial manipulation,

3. Prioritize critical disclosure risks,

4. Strengthen financial integrity and transparency.
## Dataset

This study adopts a mixed-method data design that integrates expert-based assessments with firm-level financial data to evaluate financial disclosure risk and fraud vulnerability in India’s pharmaceutical sector. The data collection process was structured in three distinct stages to ensure methodological clarity and empirical robustness.

Stage 1: Expert-based data collection- Two structured questionnaires were developed to capture expert assessments of financial and governance-related fraud risk factors. An 11-member expert panel—comprising a CEO, a forensic auditor, chartered accountants, an external auditor, a company secretary, and senior accountants with 5–10 years of professional experience—participated in this process. The first questionnaire required experts to rate key financial performance indicators on a five-point linguistic scale (Very Low to Very High). These ratings were aggregated using the geometric mean, which minimizes the effect of extreme judgments and maintains proportionality. The resulting composite formed the Performance Measure Index (PMI), used to identify financially weak indicators that may indicate disclosure risk. Next, to align financial weaknesses with potential governance issues, the expert panel engaged in a structured group discussion. Drawing from prior literature, this discussion identified and mapped the top ten governance-related fraud factors most relevant to India’s pharmaceutical sector. The second questionnaire then measured the impact and likelihood of these ten fraud factors on a 1–10 numerical scale. The averaged expert scores were incorporated into the modified Failure Mode and Effects Analysis (FMEA) model to assess fraud severity, likelihood, and detectability.

Stage 2: Secondary data compilation- Firm-level financial and governance data were collected for five years (2019–2023) from the CMIE ProwessIQ database, supplemented by audited financial statements, board disclosures, annual reports, and regulatory filings of NSE- and BSE-listed pharmaceutical companies. Data from 2019–2021 were used for identifying financially underperforming firms (the “pre-intervention” period). Data from 2022–2023 were used to validate and test the performance of the proposed framework (the “post-intervention” period). Firms with missing data, inconsistent reporting, or fewer than two years of observations were excluded, resulting in a final balanced panel of 665 firm-year observations. (Thesecodary consist of 18 performance measure with there fraud and non fraud labelling)

Stage 3: Firm classification- Firms were classified as FSF (financial statement fraud) or non-FSF using a dual-layered approach to ensure accuracy and replicability: Following Patel et al. (2019) and Moepya et al. (2014), companies with unmodified audit opinions were categorized as non-FSF, while those with modified, qualified, adverse, or disclaimer opinions, or audit reports containing Emphasis of Matter or Other Matter paragraphs (IAASB, 2016), were identified as FSF cases. Firms were additionally categorized as FSF if they were penalized or sanctioned by regulatory authorities—SEBI, MCA, SFIO, or NFRA—under Sections 447–449 of the Companies Act, 2013, for fraud, misstatement, or suppression of material facts. After applying these filters, the final analytical sample comprised 115 FSF firm-year observations and 550 non-FSF firm-year observations. Having established the methodological foundation and data sources, the subsequent section applies the framework to the sample of NSE/BSE-listed pharmaceutical firms and reports key findings.

## Preprocessing of the data

1. Quatitative data
 Handing of the missing data by imputing the mean value form the respective company data.
2. Text data
 Converted all text to lowercase.
 Replaced negations like "n't" with "not".
 Removed punctuation and non-alphabetic tokens.
 Expanded contractions (e.g., “you’re” → “you are”, “can’t” → “cannot”).
 Applied lemmatization using spaCy to reduce words to their base form.
 Constructed a cleaned text corpus stored in a DataFrame column.
 For numerical data, calculated RPN = Severity × Occurrence × Detection.
 Split the dataset into training and testing subsets.
 Applied Min–Max scaling to normalize input and output variables.
 Inverse-transformed scaled outputs to original scale after prediction.
## Authors

Name- Himanshoo Dabar
Research scholar
National Institute of Technology, Warangal
Email ID: hd22smr1r01@student.nitw.ac.in


