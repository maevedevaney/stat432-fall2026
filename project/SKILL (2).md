---
name: student-habit-random-forest
description: Guides a reusable random forest regression workflow for training, tuning, evaluation, interpretation, and reporting across tabular datasets.
---

# Student Habitat Random Forest Analysis Skill

## Purpose

Guide a reproducible random forest regression analysis using a user-supplied tabular dataset, response variable, predictor variables, and random seed. Keep all instructions dataset-independent and use only random forest models for the candidate analysis.

## Data and setup

- Confirm the response, predictors, sample size, missing values, and predictor types.
- Keep identifiers and other variables that are not legitimate predictors out of the model.
- Split the data before model fitting or tuning. Reserve a final test set with a reproducible seed. Use stratified sampling when appropriate for the response.
- Record the split sizes and random seed.

## Modeling workflow

- Start by defining one preprocessing recipe that is appropriate for the fitted model and data types.
- Estimate all data-dependent preprocessing only within training folds and apply it unchanged to each validation fold.
- Build a random forest candidate grid for values of `mtry` and minimum node size. Keep the number of trees fixed and document that choice.
- Use the same cross-validation folds for every candidate setting. The folds must be created only from the training data.
- Tune all settings using only cross-validation results. Choose the setting with the strongest primary metric, such as RMSE for continuous outcomes.
- If tied or nearly tied candidates have materially different complexity, state that trade-off and justify the final choice.
- Refit the selected workflow on all training observations. Evaluate it exactly once on the reserved test set.

## Reporting

- Report the seed, split sizes, candidate grid, cross-validation metric, selected settings, and final test metrics.
- Include one compact table comparing the model candidates and one useful figure, such as tuning performance or observed-versus-predicted values.
- Report permutation or otherwise clearly identified variable importance.
- Interpret important predictors as predictive associations, not causal effects.
- State limitations caused by missingness, measurement quality, sample representativeness, overlap, tuning instability, or a narrow response range.

## AI-assisted revision

- Check calculations and plots against the data and source workflow.
- Revise unclear or unsupported interpretations without changing the data, split, or candidate grid after seeing test performance.
- Report what was revised and what remained uncertain or unverified.
