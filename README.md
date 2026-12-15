# [Project title]: Does the Source Label Change How People Follow Advice?

Final project for DATASCI 241 (Experiments and Causal Inference). We ran a randomized online experiment testing whether labeling a hint as coming from **AI**, a **crowd**, or **no source** (control) changes how much people defer to it, and whether that deference helps or hurts accuracy.

## Abstract

When it comes to taking advice under uncertainty, does the source of the advice matter? Furthermore, does attributing the advice to AI rather than a crowd increase its adoption? We conducted a three-arm randomized survey experiment in which participants answered 20 trivia questions and reported their confidence before and after receiving a suggested answer. Suggested answers were identical across groups, but were either attributed to AI, to other quiz-takers (crowd), or presented without a source (control). Of 164 randomized participants, 122 were included in the analytical sample. The primary outcome was advice adoption, defined as the proportion of initially disagreeing responses that were revised to match the suggested answer. Secondary outcomes included confidence change and final accuracy. Adoption rates were 60.5% under AI attribution, 44.4% under crowd, and 64.0% without attribution. Regression estimates indicated that adoption was 16.1 percentage points higher under AI than crowd attribution (p=0.030), while crowd attribution reduced adoption relative to control by 19.7 percentage points (p=0.008). AI attribution did not differ significantly from control. Confidence increased more under AI than crowd attribution, but final accuracy was similar across conditions. Overall, rather than an increase in uptake of AI-attributed advice, our findings suggest a reduced adoption of crowd-attributed advice relative to both AI-attributed and unattributed advice. However, limited statistical power and convenience sampling warrant caution in interpreting and generalizing the results.

## Design

- Participants answered 20 trivia questions: initial answer and confidence (1-10), then a hint, then a final answer and confidence (30-second timer).
- Seven of the 20 hints were wrong. Question order was fixed.
- Participants were randomized to one of three arms: AI, Crowd, or Control.
- Primary outcomes: switch rate, confidence change, confidence change on wrong-hint trials, and final accuracy.

## Repository structure

```
├── generate_clean_data.Rmd    # Step 1: raw survey export -> clean analysis tables
├── analysis_script.Rmd        # Step 2: all analyses, tables, and figures
├── data/
│   ├── w241_final_data.csv                       # Raw survey export
│   ├── keys_and_questions.csv                    # Answer key and hint accuracy per question
│   ├── clean_data_participants.(csv|rds)         # One row per participant
│   └── clean_data_questions_x_participant.(csv|rds)  # One row per participant x question
├── figures/                   # PNGs used in the report and slides
├── Final Report 241.pdf       # Written report
├── AI Trust_ DATASCI 241 Final Project Slides.pdf # Final presentation
└── README.md
```

## How to reproduce

1. Open the project in RStudio (or set the working directory to the repo root).
2. Install the required packages:
   ```r
   install.packages(c("data.table", "sandwich", "lmtest", "AER", "ggplot2",
                      "patchwork", "stargazer", "rmarkdown"))
   ```
3. Knit `generate_clean_data.Rmd` to create the cleaned `.rds` and `.csv` files in `data/`.
4. Knit `analysis_script.Rmd` to reproduce all results (output is a PDF).

`analysis_script.Rmd` reads the cleaned `.rds` files, so run step 3 first.

## Analysis summary

- **Sample:** intent-to-treat among finishers, excluding minors.
- **Estimation:** difference in means with HC2 robust standard errors. Holm correction across the four primary outcomes.
- **Robustness:** Lin covariate adjustment, randomization inference, rank-based tests, CACE, and alternative sample definitions.
- **Trial-level models:** arm x wrong-hint interactions with participant-clustered standard errors.
- **Exploratory:** moderators, subgroup effects, per-question patterns, and attrition.

## Data notes

- The cleaned data contain only coarsened demographic flags (for example, age 18-24, bachelor's+).
- Participant IDs are Qualtrics response IDs.

## Authors

- Cameron Wehr (cameron_wehr@ischool.berkeley.edu)
- Malachi Ngyuen (mayanguy@ischool.berkeley.edu)
- Nicole Yokota (nyokota@ischool.berkeley.edu)
- Prathik Kakarlamudi (prathik.k@ischool.berkeley.edu)
- Sohil Nadarajan (sohilgn@ischool.berkeley.edu)
