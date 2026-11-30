# Reward Modeling and Preference Data Quality

Reward modeling learns a scoring function from human or synthetic preferences. It can rank candidate responses and support preference-optimization pipelines.

## Pairwise objective

A record contains prompt x, preferred response y_w, and less-preferred response y_l. A Bradley-Terry model assigns scores r(x,y):

P(y_w preferred) = sigmoid(r(x,y_w) - r(x,y_l))

The loss is the negative log likelihood of observed comparisons. Scores are relative rankings, not automatically calibrated measures of quality.

## Data quality

A useful preference dataset needs clear criteria, diverse prompts, consistent comparisons, annotator guidance, disagreement tracking, privacy review, and checks for position and verbosity bias. Annotators may prefer longer or more confident answers even when they are less accurate. Include factuality, instruction-following, safety, and usefulness criteria.

## Training and evaluation

Separate prompts across train and validation to reduce memorization. Evaluate pairwise accuracy, calibration diagnostics, subgroup performance, annotator disagreement, and high-confidence errors. Keep a frozen test set for final review. Pairwise accuracy alone is insufficient: a model may rank a narrow domain well but fail on new topics.

## Reward hacking

When a policy is optimized against a learned reward, it may find shortcuts that score well without satisfying the human objective. Symptoms include verbosity, sycophancy, refusal overuse, and exploitation of annotation artifacts.

Mitigations include conservative optimization, KL constraints, diverse reward models, fresh human evaluation, red-team prompts, and distribution-shift monitoring.

## Relationship to DPO

Direct Preference Optimization uses preference pairs to optimize a policy without a separately deployed reward-model optimization loop. Reward modeling remains useful for ranking and analysis; it is not identical to DPO.

Further reading: Christiano et al. (2017), Deep Reinforcement Learning from Human Preferences.
