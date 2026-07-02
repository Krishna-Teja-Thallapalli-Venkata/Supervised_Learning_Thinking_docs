# Decision Tree: The Evolutionary Thinking Framework
**A thinking document for ADAS and autonomous vehicles**

---

## STEP 1 - The Human Story

Before decision trees became a machine learning algorithm, people were already making decisions by asking one question after another.

A mechanic diagnosing a vehicle fault does not begin with an equation. They ask: does the engine crank? Is the battery voltage low? Is the fuel pump active? Is there an error code? Each answer narrows the search. A doctor does the same during triage. A safety engineer does the same during hazard analysis. A driving system does the same when it reasons about a road scene: is the object in the lane? Is it moving toward the ego path? Is time-to-collision low? Is the classification confidence high? Is the track stable?

Older statistical tools, especially linear regression and logistic regression, were powerful because they used weighted evidence. But they were awkward when the decision logic was naturally conditional. A single global line or probability curve says, "this feature always pushes the output in the same direction." Real operational logic often says something more specific: "If the object is close and moving laterally into the lane, then treat it differently; but if it is close and moving away, do not." That is not just a stronger weight. That is a branch.

Decision trees emerged as the mathematical version of this familiar human behavior. Instead of forcing every case through one equation, the tree splits the world into smaller regions. In each region, the decision becomes simpler. The algorithm asks a sequence of if-then questions, each chosen because it separates the training examples better than other possible questions.

That made decision trees feel inevitable. They gave machine learning a model that looked less like a formula and more like a checklist, policy, diagnostic guide, or safety decision flow. For ADAS and autonomous vehicles, that matters because many decisions are not only about prediction accuracy. They must also be inspected, challenged, audited, and explained to engineers who need to understand why a scene was classified as risky.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 2 - The Intuition Build

Imagine an ADAS system watching a pedestrian near the edge of the road.

A human safety driver does not compute one smooth score in their head. They ask a series of practical questions:

- Is the pedestrian close to the ego lane?
- Are they moving toward the vehicle path?
- Is there enough time to brake comfortably?
- Is the object classification reliable?
- Is the scene occluded by a parked vehicle?
- Is the vehicle speed high enough that small uncertainty matters?

If the pedestrian is far away, the driver may keep monitoring. If the pedestrian is close but standing still behind a barrier, the driver may stay alert but not brake. If the pedestrian is close, partly occluded, and moving into the lane, the driver prepares to slow down. The logic is not one straight relationship. It changes depending on the answers to earlier questions.

That is the natural intuition behind a decision tree.

A decision tree says: let us split the data using questions that reduce confusion. First ask the question that separates the examples best. Then, inside each smaller group, ask the next best question. Continue until the groups are mostly pure, simple enough, or too small to split safely.

For an ADAS model, a tree might learn:

- If time-to-collision is high, classify as low immediate risk.
- If time-to-collision is low, check lateral motion.
- If lateral motion is toward the lane, check object class confidence.
- If confidence is low but occlusion is high, route to a cautious decision.

The key idea is not that these exact rules are correct. The key idea is that the model's shape is conditional. The meaning of one feature depends on the path already taken through the tree.

Linear regression says:

**"Add up weighted evidence and predict a number."**

Logistic regression says:

**"Add up weighted evidence and convert it into a probability."**

Decision trees say:

**"Ask the most useful question, then ask a more specific question for the cases that remain."**

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 3 - The Hypothesis

### Part A - Plain Language Hypothesis

A decision tree assumes the world can be divided into useful if-then regions. It does not assume one straight line, one global slope, or one smooth probability curve. It assumes that a sequence of threshold questions can break a complex decision into simpler local decisions.

In ADAS terms, the model is betting that driving risk can be approximated by rules such as "if TTC is below a threshold, then inspect lane-relative position; if lane-relative position is risky, inspect object motion; if object motion is toward the path, inspect confidence and occlusion."

### Part B - The Hypothesis Table

| What the hypothesis is | What it can capture | What it cannot capture | What you're betting on |
|------------------------|---------------------|------------------------|------------------------|
| A hierarchy of feature-based if-then splits | Nonlinear thresholds, feature interactions, local decision rules, interpretable paths | Smooth relationships, stable probabilities, subtle temporal dynamics, complex perception patterns | The target can be separated well by a small number of meaningful questions |

### Part C - The Regression Comparison

Linear regression has one global hypothesis: the relationship is approximately a line. Every feature contributes through a coefficient, and that contribution is applied everywhere.

A decision tree has a local hypothesis: different parts of the feature space may need different rules. In one branch, TTC may dominate. In another branch, object class confidence may matter more. In another branch, occlusion may become decisive. This is why decision trees can capture interactions without manually creating interaction terms.

The tradeoff is stability. A line is limited but smooth. A tree is flexible but can become brittle. A small change in training data can change a split near the top of the tree, and that can change the entire downstream logic.

**REALITY CHECK**
If you ignore this concept:
- You may choose a linear model for a rule-like safety decision and miss important threshold behavior.
- You may choose a deep tree because it looks interpretable, while it is actually memorizing scenario artifacts.

The hypothesis is not a technical detail. It is the shape of the world you are asking the model to believe in.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 4 - The Loss Function

### Part A - Plain Language Explanation

A decision tree does not usually train by minimizing cross-entropy through gradient descent. It grows by asking: which split makes the child groups cleaner than the parent group?

For classification, "cleaner" usually means lower Gini impurity or lower entropy. In plain language, a node is impure when it contains a mixed bag of labels. If a node has half risky scenes and half non-risky scenes, it is confused. If a split creates one group that is mostly risky and another group that is mostly non-risky, the split helped.

In an ADAS example, suppose a node contains 1,000 object tracks:

- 500 are path-relevant obstacles.
- 500 are not path-relevant obstacles.

That node is highly mixed. If splitting on time-to-collision creates one child with mostly path-relevant obstacles and another child with mostly non-risk objects, the tree prefers that split.

### Part B - Why This Specific Loss

Gini impurity and entropy became practical because they are local, fast, and aligned with the tree's structure. A tree is not adjusting one global equation. It is choosing one question at a time. So the scoring system must answer: which question creates the most useful immediate separation?

Gini asks how often you would misclassify a random example if you labeled it according to the node's class mix. Entropy asks how much uncertainty remains in the node. Both reward splits that create more ordered groups.

Historically, this worked because tree learning needed a greedy rule. Searching every possible tree is computationally explosive. A local impurity reduction is not perfect, but it is practical.

### Part C - Thinking Framework #3 Applied

```
THINKING FRAMEWORK #3 APPLIED TO DECISION TREE:
The loss function is a business decision, not a technical one.

For a decision tree, the default impurity criterion treats label cleanliness as the goal. That is useful, but ADAS safety decisions often have asymmetric cost. A missed path-relevant pedestrian-risk event is not the same as a nuisance warning. If the tree only optimizes purity, it may prefer splits that improve average correctness while hiding rare high-severity misses.

The business decision is not just "Gini or entropy." It is also class weights, minimum leaf size, maximum depth, and the metric used to choose the final tree. You may train with impurity reduction, but you must select and tune using safety-relevant metrics: false negative rate in critical scenarios, nuisance braking rate, scenario-slice recall, and calibration of leaf probabilities.

What you tell the agent: do not report only accuracy or impurity. Evaluate the tree against the operational cost of mistakes.
```

### Part D - Reality Check

```
REALITY CHECK
If you ignore this concept:
- The tree may look accurate overall while missing rare cut-in pedestrian or cyclist cases.
- The tree may reduce impurity by learning easy majority-class splits and still fail in night, rain, occlusion, or construction-zone slices.

A clean tree is not automatically a safe tree.
```

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 5 - The Optimization

Decision trees are where many students discover that not every ML model learns through gradient descent.

Linear regression can find the best line with calculus or gradient descent. Logistic regression adjusts weights to reduce cross-entropy. Neural networks push errors backward through layers. Decision trees do something different.

A decision tree grows greedily. At each node, it tries candidate splits and chooses the one that improves impurity the most. Then it repeats the process inside each child node. It does not ask, "What entire tree is globally best?" because that search is too expensive. It asks, "What is the best next split right here?"

```
THIS IS WHERE THE REAL LEARNING IS:
Decision tree has no gradient descent. There are no weights being nudged downhill. Instead: the algorithm searches over feature thresholds and chooses the split that most improves node purity.

This means Thinking Framework #5 (gradient descent is the universal engine) has an important qualifier: it is universal for parametric models that optimize a continuous loss. Decision tree is a non-parametric, rule-based model built through greedy recursive partitioning.

What this teaches you about ML thinking: optimization is always present, but the form of optimization depends on the hypothesis. A tree optimizes structure, not just numbers.
```

Decision tree optimization has its own failure modes:

- Greedy splits can choose an early question that looks good locally but blocks a better global tree.
- A top-level split can become unstable when two candidate features have similar impurity gains.
- Continuous variables can create overly specific thresholds.
- High-cardinality categorical variables can look artificially attractive.
- Deep trees can memorize training artifacts instead of learning general scene logic.
- Small leaves can produce overconfident probability estimates from too few examples.

Compared to gradient descent problems, you are not tuning learning rate or watching loss curves converge. You are controlling growth: depth, minimum samples per split, minimum samples per leaf, pruning, class weights, and validation strategy.

**REALITY CHECK**
If you ignore this concept:
- You will debug a decision tree as if it were a neural network and waste time looking for learning-rate issues that do not exist.
- You will trust a deep tree because training accuracy is high, when the real problem is that the tree has memorized route-specific quirks.

Optimization is not one universal mechanism. It is the search process that matches the model's shape.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 6 - All 13 Thinking Frameworks Applied

### THINKING FRAMEWORK #1: Problem framing is the highest-leverage skill

The core insight: the same business question can be regression, classification, ranking, or decision support, and that framing changes everything.

Applied to decision tree:

In ADAS, "detect risky object" is not precise enough. Are you predicting whether an object is a real obstacle? Whether it requires braking? Whether it should be escalated to a safety monitor? Whether it should be ranked above other objects for planner attention? A decision tree can serve all of these, but each framing changes the labels, features, evaluation, and acceptable failure modes.

A tree is especially tempting when stakeholders want explainability. But explainability is not the same as correct framing. A readable tree for the wrong target is still wrong.

Compared to linear regression:

Similar - the framing comes before the algorithm. Linear regression asks whether the output should be a number. A decision tree asks whether conditional rules are the right shape for the decision.

### THINKING FRAMEWORK #2: Every model is a hypothesis - know its limitations before you start

The core insight: every model makes a bet about the shape of the world.

Applied to decision tree:

A decision tree bets on thresholds and branches. It says that the world can be usefully partitioned by questions like "TTC less than X?" or "lateral offset greater than Y?" That is powerful for safety rules, triage logic, and interpretable baselines.

But this hypothesis struggles when the true relationship is smooth, when tiny threshold changes should not cause large decision jumps, or when temporal context matters more than current-frame features.

Compared to linear regression:

Fundamentally different - linear regression is one smooth global surface; decision tree is a set of local regions. This matters because the tree can learn interactions automatically, but it can also create brittle boundaries.

### THINKING FRAMEWORK #3: The loss function is a business decision, not a technical one

The core insight: the scoring rule determines what kind of mistake the model learns to avoid.

Applied to decision tree:

Gini and entropy reward cleaner nodes. But in ADAS, not all impurity is equally expensive. A leaf with a small number of missed high-risk examples may be operationally unacceptable even if it looks good statistically.

For safety use cases, you may need class weights, scenario-weighted validation, or rules that prevent certain types of false negatives from being hidden by aggregate impurity improvements.

Compared to linear regression:

Similar - both require business-aware error definitions. Different execution - regression changes the loss directly; trees often adjust impurity criteria, class weights, pruning, and final selection metrics.

### THINKING FRAMEWORK #4: The universal ML architecture: Hypothesis -> Loss -> Optimization

The core insight: every ML algorithm has a hypothesis, a way to score badness, and a way to search for improvement.

Applied to decision tree:

Hypothesis: if-then regions. Loss: node impurity or variance reduction. Optimization: greedy recursive splitting and pruning.

This framework is useful because it prevents a common mistake: treating a tree as "just rules." It is still an ML system. It still has a shape, an objective, and a search process.

Compared to linear regression:

Identical at architecture level, fundamentally different in mechanics. Linear regression searches for coefficients. Decision tree searches for structure.

---
That covers the first four frameworks. Take a moment.
When you're ready for frameworks 5-13, type: continue
---

### THINKING FRAMEWORK #5: Gradient descent is the universal engine, but its variants matter enormously

The core insight: many models learn by moving downhill on a loss surface, but the learning engine matters.

Applied to decision tree:

Decision trees do not use gradient descent. They do not have a learning rate, epochs, or weight updates. They split nodes greedily using impurity reduction.

This matters because the debugging toolkit changes. You inspect tree depth, leaf sizes, split features, validation curves by depth, and scenario-slice behavior. You do not inspect gradient instability.

Compared to linear regression:

Fundamentally different - linear regression can be optimized by calculus or gradient descent; a decision tree is built by recursive partitioning.

### THINKING FRAMEWORK #6: The feature vs complexity tradeoff defines senior ML engineers

The core insight: better features often beat more complex models.

Applied to decision tree:

Trees can discover threshold interactions, so people often believe feature engineering matters less. That is dangerous. In ADAS, raw sensor values are not enough. Domain features like TTC, lane-relative offset, object persistence, track age, occlusion score, relative lateral velocity, and map context make the tree's questions meaningful.

A shallow tree with strong domain features can be safer and more explainable than a deep tree using raw, noisy features.

Compared to linear regression:

Similar - feature quality still dominates. Different execution - trees need features that create useful splits, while linear models need features that make additive relationships meaningful.

### THINKING FRAMEWORK #7: Data leakage is the silent killer

The core insight: leakage makes offline performance look real while using information unavailable at prediction time.

Applied to decision tree:

Trees are especially good at exploiting leakage because a single leaked feature can become a top split. A post-processed object label, final track classification, intervention result, or future trajectory summary can make the tree look excellent.

The danger is that the tree will appear interpretable. The first split may look logical, but it may use a feature that only exists after the event.

Compared to linear regression:

Similar - leakage is dangerous everywhere. More severe in trees because leaked thresholds can dominate the entire structure.

### THINKING FRAMEWORK #8: How you split data matters as much as that you split it

The core insight: validation must match deployment.

Applied to decision tree:

ADAS data is sequential and correlated. Randomly splitting frames from the same drive can put nearly identical scenes in train and test. The tree then memorizes route, lighting, vehicle software version, or sensor setup.

Use splits by drive, route, city, time, weather, or scenario family depending on the deployment question.

Compared to linear regression:

Identical principle - wrong split gives fake confidence. Different risk - trees can memorize local regions and route-specific thresholds very easily.

### THINKING FRAMEWORK #9: Regularization is universal - but what kind of simplicity do you want?

The core insight: regularization is how you tell the model what kind of simplicity you prefer.

Applied to decision tree:

Decision tree regularization means limiting growth. Max depth, minimum samples per leaf, minimum impurity decrease, pruning, and maximum leaf nodes all force simpler rules.

The question is not "how do I reduce overfitting?" The senior question is: what kind of simplicity is acceptable? A shallow tree is easier to audit. Larger leaves give more stable probability estimates. Pruning removes rules that only helped training data.

Compared to linear regression:

Similar goal, different mechanism. Ridge and Lasso shrink coefficients. Tree regularization limits rule complexity.

### THINKING FRAMEWORK #10: Report business metrics, not just technical ones

The core insight: stakeholders act on operational impact, not model scores.

Applied to decision tree:

For an ADAS decision tree, do not stop at accuracy, F1, or impurity. Report false negative rate for safety-critical scenarios, nuisance warning rate, emergency braking false positives, scenario-slice recall, latency impact, and comparison against the current rule-based baseline.

If the tree is intended as an interpretable safety gate, report how often its branches align with known safety logic and where they contradict expert expectation.

Compared to linear regression:

Identical principle - business metrics matter most. Different metrics - regression may report error in units; ADAS trees must report decision consequences.

### THINKING FRAMEWORK #11: The best features come from domain frameworks, not technical tricks

The core insight: domain knowledge creates the features that make models useful.

Applied to decision tree:

For ADAS, useful tree features come from driving physics and perception reliability: TTC, time headway, lane-relative position, yaw rate, relative velocity, lateral motion, object class confidence, track stability, map context, occlusion, and sensor agreement.

These are not random transformations. They encode how safety engineers already reason about risk.

Compared to linear regression:

Similar - domain features matter. Different effect - in trees, domain features become explicit questions in the model's logic.

### THINKING FRAMEWORK #12: Violated assumptions give you confidently wrong answers

The core insight: models fail silently when their assumptions are false.

Applied to decision tree:

A tree assumes that threshold-based splits learned from training data will remain meaningful in deployment. That can fail when sensors change, feature distributions drift, labels are inconsistent, or the true decision depends on temporal context rather than current-frame features.

Decision trees also assume that local leaf statistics are reliable. If a leaf has too few rare examples, the predicted probability can be overconfident.

Compared to linear regression:

Fundamentally different assumptions. Linear regression worries about linearity and residual behavior. Decision trees worry about split stability, leaf support, distribution drift, and threshold brittleness.

### THINKING FRAMEWORK #13: The pipeline is universal, but the gotchas at each stage are where projects die

The core insight: every supervised ML project follows a pipeline, but each algorithm has specific traps.

Applied to decision tree:

Problem definition must specify the decision the tree supports. EDA must inspect class balance and feature thresholds. Cleaning must treat missingness carefully because trees may turn missingness into a rule. Feature engineering must create safety-relevant variables. Training must use grouped/time/scenario splits. Evaluation must inspect slices and branch behavior. Interpretation must avoid treating tree rules as causal truth.

Compared to linear regression:

Identical pipeline, different gotchas. Linear regression diagnostics often focus on residuals and coefficients. Tree diagnostics focus on structure, split stability, pruning, leaf support, and scenario-slice failures.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 7 - AI Coding Agent Moments

### AI CODING AGENT MOMENT #1: Depth Selection

Why the agent cannot do this alone:

An agent can tune max depth against validation score, but it does not know your safety tolerance, audit requirements, or how much rule complexity your ADAS team can review. A depth-12 tree may win a metric while becoming impossible to validate as a safety artifact.

What an expert tells the agent:

```
We are training a decision tree for ADAS object-risk classification.
Do not optimize only for global accuracy.

Compare max_depth values from 2 to 10 and report:
- false negative rate on path-relevant pedestrian and cyclist scenarios
- nuisance warning / false positive rate
- number of leaves
- minimum and median samples per leaf
- top 10 decision paths by support
- scenario-slice performance for day/night, rain/clear, urban/highway, occlusion/no occlusion

Recommend the shallowest tree that meets the safety recall target.
Explain what operational behavior we lose when depth increases.
```

REALITY CHECK
If you ignore this concept:
- The agent may choose a deep tree that wins validation accuracy but cannot be reviewed by safety engineers.
- The tree may learn route-specific thresholds that disappear in a new city.

Depth is not just a hyperparameter. It is the price of complexity.

### AI CODING AGENT MOMENT #2: Leaf Support and Probability Trust

Why the agent cannot do this alone:

A tree can output probabilities from leaf class proportions, but the agent does not know whether a probability from 8 examples is acceptable for a safety decision. In ADAS, probability trust depends on sample support and scenario coverage.

What an expert tells the agent:

```
For every leaf in the decision tree, produce a leaf reliability audit.

For each leaf, show:
- decision path
- number of training examples
- number of validation examples
- positive class rate
- false negative count
- false positive count
- scenario composition

Flag leaves with fewer than 100 validation examples or any safety-critical false negatives.
Do not treat leaf probabilities as calibrated until calibration curves are checked by scenario slice.
```

REALITY CHECK
If you ignore this concept:
- A leaf with 7 examples can output 0.86 risk and look confident.
- A rare dangerous scenario can be hidden inside a leaf that looks clean on average.

Tree probabilities are only as trustworthy as the data inside the leaf.

### AI CODING AGENT MOMENT #3: Leakage Through Top Splits

Why the agent cannot do this alone:

The agent may see a feature that gives excellent splits and assume it is useful. It may not know that the feature was produced after the prediction moment, corrected by an annotation pipeline, or influenced by planner behavior.

What an expert tells the agent:

```
Before training the decision tree, audit every feature for prediction-time availability.

Flag any feature that might include:
- future trajectory information
- post-processed final object class
- intervention outcome
- manual annotation correction
- downstream planner state
- software-version or route artifact

After training, list the top 20 split features.
For each top split, state whether the feature is available at the exact prediction timestamp.
If not, remove it and retrain.
```

REALITY CHECK
If you ignore this concept:
- The first split may use a leaked feature and make the whole tree look excellent.
- Deployment performance collapses because the feature does not exist in real time.

An interpretable leaked tree is still leaked.

### AI CODING AGENT MOMENT #4: Pruning Against Scenario Slices

Why the agent cannot do this alone:

An agent can prune a tree using validation accuracy, but it does not know which scenario slices carry higher safety meaning. In ADAS, a split that helps rare occluded-pedestrian cases may be worth keeping even if it barely changes global metrics.

What an expert tells the agent:

```
Prune the tree with scenario-aware validation.

For each pruning level, report:
- global accuracy, precision, recall, F1
- pedestrian/cyclist recall
- occlusion-slice recall
- night/rain recall
- nuisance braking proxy rate
- number of leaves and max depth

Do not recommend pruning that improves global accuracy while reducing recall in safety-critical slices.
Provide a final recommendation with the business/safety tradeoff stated explicitly.
```

REALITY CHECK
If you ignore this concept:
- Pruning may remove a branch that protects rare but severe scenarios.
- A smaller tree may look cleaner while silently becoming less safe.

Pruning should simplify the model without deleting the safety logic you actually need.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 8 - Real-World Framing Examples

### Scenario 1: Interpretable Path-Relevant Obstacle Gate

The business question:

Should this detected object be treated as a path-relevant obstacle for continued safety consideration?

The naive framing most people would use:

Train a black-box classifier and optimize global accuracy.

The strategic framing:

A decision tree is useful when the team needs an interpretable gate that can be reviewed against safety rules. The tree can show why it classifies an object as path-relevant: TTC threshold, lane-relative offset, motion toward path, object confidence, and track stability.

What success looks like in business terms:

Reduced missed path-relevant obstacles while keeping nuisance warnings low enough for acceptable driver experience.

The framing trap to avoid:

Treating interpretability as proof of correctness. The tree can be readable and still learn the wrong thresholds.

### Scenario 2: Debuggable Baseline for Emergency Braking Logic

The business question:

Can a simple supervised model approximate expert emergency-braking decisions and reveal where current rules are too conservative or too risky?

The naive framing most people would use:

Jump directly to a complex model and compare AUC.

The strategic framing:

A decision tree can serve as a transparent baseline against expert logic. If the tree discovers rules that match known physics, it validates the feature set. If it discovers surprising rules, those branches become review targets.

What success looks like in business terms:

Better safety-review conversations, faster root-cause analysis, and clearer tradeoffs between missed braking and nuisance braking.

The framing trap to avoid:

Using the tree as the final authority. It should challenge and clarify expert logic, not replace safety engineering judgment.

### Scenario 3: Scenario Triage for Offline Review

The business question:

Which logged driving clips should the safety team review first?

The naive framing most people would use:

Rank clips only by model confidence or intervention frequency.

The strategic framing:

A decision tree can create readable triage buckets: low TTC plus occlusion, cyclist crossing with low confidence, lane-edge pedestrian with unstable track. Each bucket can be assigned to review workflows.

What success looks like in business terms:

Reviewers spend less time on obvious clips and more time on high-value edge cases.

The framing trap to avoid:

Optimizing for easy-to-classify clips. The best review triage model should surface uncertain and severe cases, not just clean positives.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 9 - When It Breaks

Decision trees fail in ways that can look deceptively reasonable.

A tree can produce a clean diagram, simple branches, and high validation accuracy while still being unsafe. The structure creates confidence. But the same structure can hide brittleness.

| Failure mode | What triggers it | What it looks like | Why it's invisible | Production consequence |
|--------------|-----------------|-------------------|-------------------|----------------------|
| Threshold brittleness | True relationship is smooth but tree uses hard cutoffs | Tiny feature change flips the decision | Aggregate metrics hide boundary cases | Unstable behavior near decision thresholds |
| Route artifact split | Training labels correlate with route, city, or software version | Top split separates data well | Split looks meaningful until deployment | Model fails on new geography or release |
| Small-leaf overconfidence | Deep tree with rare scenarios | Leaves show extreme probabilities | Few samples make confidence look clean | Unsafe decisions from weak evidence |
| High-cardinality feature bias | Feature has many possible values | Tree favors ID-like or version-like feature | Validation split shares same artifacts | Memorization instead of generalization |
| Missingness as a false rule | Missing values correlate with collection pipeline | Tree learns "missing means risky" | Works offline because pipeline repeats | Breaks when sensor or logging changes |
| Temporal blindness | Current-frame features omit scene evolution | Tree handles static snapshots well | Metrics pass on easy frames | Misses developing hazards |
| Interpretability misuse | Engineers treat branches as causal | Rules sound plausible | Tree shows correlation, not cause | Wrong safety conclusions |

Case study style example:

An ADAS team trains a decision tree to classify path-relevant obstacles. The tree performs well offline. The top split is object track age. It seems reasonable: stable tracks are more reliable. But later the team discovers that positive examples came mostly from post-processed logs where tracks were retained longer after an intervention. The tree learned the annotation pipeline, not driving risk. In deployment, track age behaves differently and the model misses short-lived but dangerous emerging objects.

**REALITY CHECK**
If you ignore this concept:
- You may trust a tree because you can read it, while the tree is reading your data collection process.
- You may ship brittle thresholds into a safety workflow where smooth uncertainty matters.

A tree's biggest strength, explicit rules, is also its biggest source of false confidence.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 10 - The Comparison Anchor

### Part A - The Comparison Table

| Dimension | Linear Regression | Decision Tree | What the difference teaches |
|-----------|------------------|---------------|----------------------------|
| Hypothesis | y = wx + b, a line or hyperplane | Hierarchy of if-then splits | Some problems need conditional regions, not one global equation |
| Loss function | MSE | Gini, entropy, or variance reduction | Trees optimize local purity, not one smooth global error surface |
| Optimization | Normal equation or gradient descent | Greedy recursive splitting and pruning | Search can be structural, not only numerical |
| Output | Continuous number | Class, probability from leaf proportions, or numeric leaf value | Tree outputs depend on leaf membership |
| Key assumption | Approximate linearity | Useful threshold partitions exist | Different models assume different world shapes |
| Regularization | Ridge, Lasso, Elastic Net | Max depth, min samples leaf, pruning | Simplicity can mean small weights or fewer rules |
| When it breaks | Nonlinearity, outliers, residual violations | Brittle thresholds, small leaves, leakage, unstable splits | Failure modes follow the hypothesis |
| Agent moment | Loss function choice and residual diagnostics | Depth, pruning, leakage, leaf reliability | Human judgment changes with algorithm category |

### Part B - What Is Identical

The project thinking is identical. You still begin with the business decision, define the target, inspect the data, prevent leakage, split correctly, evaluate with business metrics, and compare against a baseline.

The hypothesis-loss-optimization architecture is also identical at a high level. A decision tree still has a shape, an objective, and a search process. It is not outside the ML framework just because it looks like rules.

### Part C - What Is Fundamentally Different and Why It Matters

The deepest difference is that linear regression learns a smooth global relationship, while a decision tree learns a conditional structure. A line says every feature has one consistent directional effect. A tree says the effect of a feature can depend on which branch you are already in.

This difference matters because in production, it means a tree can express operational logic more naturally, but it can also create sudden decision flips, unstable thresholds, and overconfident leaves. You get interpretability, but you must audit what the tree is actually interpreting.

---
Take a moment to read this section.
When you're ready to continue, type: continue
---

## STEP 11 - The 7-Question Algorithm Interrogation

```
THE 7-QUESTION ALGORITHM INTERROGATION: Decision Tree

1. HUMAN PROBLEM: What real-world prediction/decision does this solve?
   It solves decisions where the answer depends on a sequence of conditional questions. In ADAS, this could be whether an object is path-relevant, whether a warning should be issued, whether a clip should be reviewed, or whether a rule-based safety gate is behaving correctly.

2. HYPOTHESIS: What mathematical structure does it assume?
   It assumes the feature space can be divided into useful regions using threshold-based if-then splits. Each leaf represents a local decision region.

3. LOSS FUNCTION: How does it measure badness? Is this right for YOUR problem?
   For classification, it usually uses Gini impurity or entropy to choose splits that make child nodes purer. This is useful, but ADAS teams must ask whether false positives and false negatives have asymmetric safety costs, and whether rare critical scenarios are protected by the evaluation metric.

4. OPTIMIZATION: How does it find best parameters? What are the failure modes?
   It grows greedily by choosing the best local split at each node, then prunes or constrains growth to reduce overfitting. Failure modes include locally good but globally weak splits, unstable top splits, high-cardinality artifact splits, small-leaf overconfidence, and memorization of route or software-version patterns.

5. ASSUMPTIONS: What must be true about the data? How do you check?
   Useful threshold partitions must exist, training and deployment distributions must align, labels must be consistent, and leaf statistics must have enough support. Check validation by drive, route, weather, lighting, object type, occlusion, and software version. Inspect leaf support and split stability across folds.

6. OVERFITTING: When does it overfit? What regularization works?
   It overfits when it grows too deep, creates tiny leaves, exploits leakage, or learns scenario artifacts. Regularization means max depth, minimum samples per split, minimum samples per leaf, minimum impurity decrease, max leaf nodes, and pruning.

7. PRODUCTION GAPS: What breaks between notebook and production?
   Thresholds may drift as sensors or upstream perception change. Leaked features may disappear at prediction time. Leaf probabilities may be uncalibrated. Rare scenario slices may fail despite good global metrics. A readable tree may be mistaken for causal logic. Latency is usually manageable, but feature availability at the decision timestamp is critical.
```

Keep this completed interrogation. The next time you encounter a paper, blog post, or colleague mentioning decision trees, you now have a one-page answer to every question a senior engineer will ask you about it.

When you're ready to build the thinking doc for your next algorithm, run this skill again.

---
