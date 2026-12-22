# AI-Augmented Healthcare Insurance Claims Risk Analysis

Rule-based risk scoring for health insurance claims, with Gemini used to write a short plain-English reason for each flagged claim.

## Problem

Manual review of every claim is slow and inconsistent. This project scores claims from several risk signals and turns a high score into a short explanation an analyst can read.

## Tools

| Category | Tools |
|---|---|
| Data processing | Python, Pandas |
| Risk scoring | Rule-based score from approval ratio, claim timing, provider volume, claim amount, and chronic-condition flags |
| Explanations | Google Gemini |
| Environment | Google Colab |
| Data | Healthcare fraud detection dataset, 10,000 records and 21 features |

## Pipeline

```
Raw claims CSV
  -> cleaning
  -> rule-based risk score
  -> high-risk filter
  -> Gemini explanation
  -> analyst-ready report
```

## Method

1. Combine five signals into one risk score: approval ratio, days between service and claim, provider claim frequency, claim-amount percentile, and chronic-condition status.
2. Flag the highest-scoring claims for review. The earlier project notes put this at about 2.4% of claims (239 of 10,000) with a score of 4 or higher.
3. Ask Gemini for a 2–3 sentence explanation of why each flagged claim was selected.

## Key insights

- Claims with several flags at once — low approval ratio, late submission, and high provider volume — were the main high-risk group.
- Claims submitted 90 or more days after service had higher risk scores.
- Providers in the top 10% of monthly claim volume showed up repeatedly among the flagged claims.

## Business recommendation

Use the score and the written explanation as a first-pass triage step, so a reviewer sees why a claim was flagged instead of only a number.

## Next steps

- Replace the rule score with a trained classifier such as Random Forest or XGBoost.
- Put the flagged claims on a Streamlit or Looker Studio dashboard.
- Add provider-level summaries.

## Repository contents

```
README.md
```

The Colab notebook export was removed from this repository because it contained database connection strings. A cleaned notebook, with the Gemini key and database credentials loaded from the environment, should be added back before this project is shared as runnable code.

## Author

Navya Vashistha, B.Tech CSE (Data Science and Big Data Analytics), IILM University  
[GitHub](https://github.com/Navya2057) · [LinkedIn](https://linkedin.com/in/navya-vashistha-71386629b)
