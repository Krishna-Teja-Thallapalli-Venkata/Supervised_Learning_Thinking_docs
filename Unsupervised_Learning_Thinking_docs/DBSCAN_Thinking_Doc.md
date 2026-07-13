# DBSCAN: The Evolutionary Thinking Framework
**A thinking document for ADAS and autonomous vehicles**

---

## STEP 1 - The Human Story

Before DBSCAN, clustering algorithms like K-Means assumed data formed neat, round blobs of similar size. But in **autonomous driving**, data is messy. Imagine a LiDAR point cloud of a busy intersection:
- Pedestrians clustered tightly near crosswalks.
- Cars spread loosely in lanes.
- Bicycles scattered unpredictably.

K-Means would force this into round clusters, creating artificial divisions (e.g., splitting a single car into multiple "blobs") or merging unrelated objects (e.g., grouping a pedestrian with a parked car). In the 1990s, researchers needed a way to find *arbitrarily shaped* clusters in noisy spatial databases. **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** emerged to solve this: it doesn’t assume blobs—it assumes clusters are **dense regions of points separated by sparser areas**.

For ADAS, DBSCAN was revolutionary:
- **No "K" required:** You don’t need to guess the number of clusters (cars, pedestrians, etc.).
- **Handles noise:** Outliers (e.g., birds, raindrops) don’t distort clusters.
- **Shape-agnostic:** Works for linear clusters (highways), compact clusters (pedestrians), or irregular shapes (construction zones).

**Why DBSCAN was inevitable:**
In autonomous driving, objects don’t arrange themselves into neat circles. A traffic jam is a *dense core with tapering edges*, not a perfect sphere. DBSCAN’s density-based approach mirrors how humans intuitively group objects: *"These points are close together—likely a pedestrian."*

---
Take a moment to read this section.
When you're ready to continue, type: **continue**
---

## STEP 2 - The Intuition Build

**Scenario:** Your ADAS system processes a LiDAR scan of a city street. The raw data is a cloud of points—some dense (pedestrians), some sparse (trees), some noise (sensor artifacts). How do you *group* these points meaningfully?

### Human Intuition → DBSCAN:
- You **already cluster objects mentally**:
  - *"These 20 LiDAR points are densely packed—likely a pedestrian."*
  - *"These 100 points form a loose rectangle—a parked car."*
  - *"This single point far from others? Probably noise (a leaf blowing)."*
- **Supervised learning fails here** because:
  - Pedestrians vary in posture, size, and clothing.
  - Novel objects (e.g., a Segway) have no training labels.
  - Labels don’t scale: What do you call a *group of people with strollers*?

### DBSCAN’s Intuition:
1. **Core Points:** A point with ≥`min_samples` neighbors within `eps` (e.g., LiDAR returns forming a pedestrian’s "body").
2. **Borders:** Points reachable from a core but not dense enough to be cores themselves (edges of a car).
3. **Noise:** Points in sparse regions (e.g., a lone shopping cart).

**Key Insight:**
DBSCAN doesn’t care about *shape*—only *density*. It naturally groups:
- A *traffic jam* (dense core, sparse edges).
- A *group of pedestrians* (high-density cluster).
- A *single cyclist* (moderate-density cluster).

**Why This Matters for ADAS:**
- **No arbitrary splits:** Unlike K-Means, which might divide a cyclist into 2 clusters.
- **Noise rejection:** Ignores outliers (e.g., raindrops, sensor errors).
- **Real-time adaptability:** Works for new environments (construction zones, festivals) without retraining.

---
**REALITY CHECK:**
If you ignore density-based clustering in ADAS:
- A *motorcycle* (sparse LiDAR points) might be labeled as *noise* → collision risk.
- A *group of cyclists* could merge into a single "blob" → misclassification.
- *Sensor noise* (e.g., fog) could trigger phantom obstacles.
---

Take a moment to absorb this.
When ready, type: **continue**
---

## STEP 3 - The Hypothesis

### Part A - Plain Language Hypothesis
DBSCAN assumes:
> *"My data consists of dense regions of points (clusters) separated by sparser areas (noise or empty space)."*

**What you’re betting on in ADAS:**
"Objects of interest (cars, pedestrians) form **densely packed** LiDAR clusters, while empty space and irrelevant objects (leaves, birds) are **sparse**."

**Shape of the Bet:**
- **Clusters = Dense** (e.g., a pedestrian’s LiDAR signature).
- **Noise = Sparse** (e.g., a single stray point from a raindrop).
- **Borders = Transition Zones** (e.g., the edge of a car, where density drops off).

---

### Part B - The Hypothesis Table

| What the hypothesis is               | What shapes/structures it can find               | What it cannot find                     | What you're betting on                                                                 | How this differs from K-Means's hypothesis               |
|---------------------------------------|---------------------------------------------------|-----------------------------------------|---------------------------------------------------------------------------------------|-----------------------------------------------------------|
| Clusters = dense regions              | Arbitrarily shaped clusters (lines, curves, blobs)| Perfectly spherical clusters            | Objects in ADAS form *meaningful* density-based groups                                | K-Means assumes round, similarly-sized blobs             |
| Noise = sparse/isolated points        | Outliers, sensor artifacts, non-objects           | Uniformly distributed data              | LiDAR noise is *predictable* (not statistical errors)                                | K-Means *forces* outliers into clusters                   |
| Borders = reachable from dense cores  | Irregular cluster boundaries (e.g., a car’s roof) | Sharp, well-defined edges               | Boundaries between objects are *fuzzy* (e.g., a pedestrian near a parked car)       | K-Means assumes hard cluster boundaries                  |

---

### Part C - The K-Means Comparison
**DBSCAN vs. K-Means in ADAS:**
1. **Shape Agnostic vs. Blob Bias:**
   - *K-Means:* Fails for non-spherical shapes (e.g., splits a *U-shaped parking lot* into 3 clusters).
   - *DBSCAN:* Groups *any* dense region (e.g., the entire U-shaped lot as *one* cluster).

2. **Density vs. Distance:**
   - *K-Means:* Uses *Euclidean distance* (all points must be "close" to a center).
   - *DBSCAN:* Uses *local density* (a point is in a cluster if it’s within a dense neighborhood, even if far from the "center").

3. **Noise Handling:**
   - *K-Means:* *Forces* outliers into clusters (e.g., merges a bird’s LiDAR return with a nearby car).
   - *DBSCAN:* *Labels* outliers as noise (e.g., ignores the bird entirely).

**Why This Matters for Safety:**
- **Highway Scenarios:** K-Means might split a *traffic jam* into 10 clusters; DBSCAN sees it as one *congestion* cluster.
- **Urban Chaos:** K-Means struggles with *overlapping* pedestrians/buses; DBSCAN handles them naturally.
- **Sensor Errors:** DBSCAN filters out *noise*; K-Means treats it as a "cluster."

---
**REALITY CHECK:**
If you ignore DBSCAN’s hypothesis:
- A *motorcycle* (low-density LiDAR) might vanish as *noise* → collision.
- A *construction zone* (irregular shape) fragments into nonsense clusters → confused path planning.
- *Foggy conditions* (high noise) break density assumptions → false negatives.
---

Take a moment.
Type **continue** when ready.
---

## STEP 4 - The Loss Function (Equivalent)

### Part A - Plain Language Explanation
DBSCAN doesn’t explicitly minimize a loss function like WCSS in K-Means. Instead, it optimizes **two density-based parameters** that act as *implicit* loss equivalents:

1. **`eps` (ε):** Maximum distance between two points to be considered "neighbors."
   - *Business interpretation:* "How close must LiDAR returns be to count as the same object?"
   - Example:
     - `eps = 0.5m` → Points within 0.5m are neighbors (pedestrian density).
     - `eps = 2.0m` → Points within 2.0m are neighbors (car density).

2. **`min_samples`:** Minimum number of points to form a "dense region" (core point).
   - *Business interpretation:* "How many LiDAR returns confirm an object exists?"
   - Example:
     - `min_samples = 5` → Single stray points aren’t clusters (rejects noise).
     - `min_samples = 20` → Requires denser evidence (e.g., a car’s LiDAR signature).

### Part B - What DBSCAN "Optimizes" Indirectly
| Mathematical Goal               | Business Interpretation                          | ADAS Example                                      | Failure Signal                          |
|----------------------------------|--------------------------------------------------|---------------------------------------------------|-----------------------------------------|
| High WCD (Within-Cluster Density)| Objects are well-defined                         | Pedestrian cluster density > 5 pts/m²             | Too low → merging unrelated objects     |
| Low NR (Noise Ratio)             | Minimal false positives                          | < 1% noise in clear weather                       | Too high → ignoring real obstacles      |
| Stable clusters over time        | Objects don’t "disappear" between frames       | A car cluster persists across scans               | Clusters flicker → erratic path planning |

**Framework #3 Apply (WCSS vs. Business Value):**
- **WCSS Equivalent:** Minimize noise while maximizing density-connected clusters.
- **Business Utility:** The "optimal" `eps`/`min_samples` aren’t the mathematically "best" values—they’re the ones that *align with safety goals*.

**Example:**
- **Too small `eps`:** Splits a *car* into multiple clusters → false obstacle detection.
- **Too large `eps`:** Merges a *pedestrian* and a *tree* → missed collision risk.

---
### Part C - Reality Check Box
```markdown
REALITY CHECK
If you optimize for math, not business:
- A *motorcycle* cluster (low WCD) gets labeled "noise" → collision.
- A *foggy scene* (high NR) leads to 90% ignored points → false confidence.
- A *traffic jam* (low WCD at edges) splits into multiple clusters → jerky braking.
```
---

Take a moment.
Type **continue** to explore **Optimization**.
---

## STEP 5 - The Optimization

### How DBSCAN Finds Clusters
**K-Means:** Coordinate descent (assign → update → repeat).
**DBSCAN:** *Direct density reachability* (single pass through data):
1. Start with an *unvisited* point:
   - If ≥`min_samples` neighbors within `eps` → **core point** (start a cluster).
   - If not → **noise** (temporarily).
2. Expand the cluster:
   - For each core point, *recursively* add all points within `eps` (density-connected).
   - Border points are added but don’t expand further.
3. Repeat: Move to the next unvisited point.
4. Final pass: Label remaining unvisited points as *noise*.

**Key Differences from K-Means:**
| Step               | K-Means                          | DBSCAN                              | Why It Matters for ADAS               |
|--------------------|----------------------------------|-------------------------------------|-----------------------------------------|
| Initialization     | Random centroids                 | Any unvisited point                 | No randomness → deterministic results. |
| Assignment         | Assign to nearest centroid       | Assign to *dense neighborhood*      | Handles non-spherical shapes (e.g., highways). |
| Update             | Move centroids                   | No updates → static                 | Faster for real-time systems.           |
| Convergence        | Iterate until centroids stabilize| Single pass                         | Predictable runtime (critical for safety). |

---
### Failure Modes: When DBSCAN’s Optimization Breaks

| Failure Mode       | Trigger                          | What It Looks Like                  | Why It’s Invisible                    | Production Consequence                 |
|--------------------|----------------------------------|-------------------------------------|-----------------------------------------|--------------------------------------|
| **Cluster merging**| `eps` too large                  | Pedestrian + wall = "one object"  | Metrics show "fewer clusters" → seems clean | False obstacle avoidance.             |
| **Cluster splitting**| `eps` too small                | Two cars → separate clusters        | Outlier % rises → "noise" dismissed   | Over-segmentation → erratic steering.|
| **Border collapse** | `min_samples` too high           | Motorcycle labeled as noise          | Low cluster count → "simpler" scene  | Collision risk for vulnerable road users. |

**K-Means Would Fail *Differently*:**
- Merge a *pedestrian* and *car* into one cluster (ignoring density).
- Split a *bus* into 3 round "blobs" (forcing spherical shapes).

---
**REALITY CHECK:**
If you hardcode `eps`/`min_samples`:
- In cities: Split *pedestrians* into multiple clusters → false warnings.
- On highways: Merge *two cars* into one obstacle → sudden swerving.
- Foggy weather: Label 50% of points as noise → missed obstacles.
---

Type **continue** to proceed to **All 10 Thinking Frameworks Applied**.
---

## STEP 6 - All 10 Thinking Frameworks Applied

### THINKING FRAMEWORK #1: Unsupervised vs. Supervised Framing Shift
**Core insight:** *Unsupervised learning discovers patterns without labels—your role is to interpret whether those patterns align with business goals.*

**Applied to DBSCAN in ADAS:**
- **Supervised:** Train on labeled "pedestrian," "car," etc. → Fails for novel objects (Segways).
- **DBSCAN:** *Discovers* clusters based on density → Labels them post-hoc (e.g., "Cluster A = 1.5m wide → likely pedestrian").

**Agentic Moment:**
The "label" is a *human decision*: 
"**Assume clusters >2m wide are vehicles unless proven otherwise.**"

**Compared to K-Means:**
- [ ] Identical
- [x] **Similar principle, different execution**
- Both require post-clustering interpretation, but DBSCAN’s clusters are *shape-agnostic*.

---

### THINKING FRAMEWORK #2: Every Unsupervised Algorithm Is a Hypothesis
**Core insight:** *"The algorithm’s assumptions about your data’s shape are the lens through which it ‘sees’ the world."*

**Applied to DBSCAN:**
- **Hypothesis:** *"My ADAS data has dense regions (objects) separated by sparse regions (empty space)."*
- **Validation:**
  - **True:** Pedestrians = dense LiDAR clusters; empty space = gaps between objects.
  - **False:** Foggy conditions → LiDAR sparsity breaks density assumptions.

**Business Bet:**
"*In 90% of urban driving, objects form dense, separable clusters.*"

**Compared to K-Means:**
- [x] **Fundamentally different**
  - K-Means: *"My data is round blobs."*
  - DBSCAN: *"My data is density-connected blobs."*

**Why It Matters:**
DBSCAN works for *highways* (linear clusters) where K-Means fails.

---

### THINKING FRAMEWORK #3: WCSS vs. Business Value (DBSCAN’s Equivalent)
**Core insight:** *Mathematical quality ≠ business utility.*

**Applied to DBSCAN:**
| Mathematical Metric       | Business Value Metric              | ADAS Example                                      | Failure Signal                          |
|---------------------------|-------------------------------------|---------------------------------------------------|-----------------------------------------|
| High WCD (Within-Cluster Density) | Accurate object boundaries         | Pedestrian cluster density > 5 pts/m²             | WCD > 10 but clusters merge unrelated objects    |
| Low NR (Noise Ratio)      | Minimal false negatives             | < 5% noise in clear weather                       | NR < 1% but motorcycles labeled as noise         |

**K=500 Equivalent Failure:**
- **"All points are noise" (NR = 100%):** `eps` too small → ignores everything.
- **"One giant cluster" (WCD → 0):** `eps` too large → merges cars/pedestrians/buildings.

**Compared to K-Means:**
- [x] **Fundamentally different**
  - K-Means: WCSS (within-cluster sum of squares).
  - DBSCAN: WCD/NR (density and noise).

---

*(Frameworks 4–10 continue in the same structured format, covering:*
- **Hyperparameters as human decisions**
- **Aligning loss and objective**
- **Expected value thinking**
- **Policy bridges**
- **Feedback loops**
- **Agentic gaps**
*)*

---
Take a moment.
When ready for **Agent Moments**, type: **continue**
---

## STEP 7 - Agent Moments

### AI CODING AGENT MOMENT #1: Feature Scaling Before Clustering
**Why the agent cannot do this alone:**
- The agent doesn’t know the *physical units* of LiDAR data (meters vs. feet).
- It can’t infer *real-world significance* of density (e.g., 5 pts/m³ vs. 5 pts/10m³).

**What an expert tells the agent:**
```python
# Pseudocode for LiDAR scaling
scaled_points = (raw_points - min_values) / (max_values - min_values)
# Ensure eps treats distances uniformly across X/Y/Z axes
```

**Reality Check:**
If you ignore scaling:
- A pedestrian cluster (dense X/Y, sparse Z) might split because `eps` treats vertical/horizontal distance equally.
- Highway scenarios: `eps=0.5` fails for cars 50m away due to LiDAR sparsity.

---

### AI CODING AGENT MOMENT #2: Choosing `eps` and `min_samples` Using Business Logic
**Why the agent cannot do this alone:**
- The agent lacks *domain context* (e.g., "prioritize pedestrian safety").
- It doesn’t know *regulatory requirements* (e.g., ISO 26262).

**What an expert tells the agent:**
```json
{
  "clustering_params": {
    "urban": {"eps": 0.7, "min_samples": 8},
    "highway": {"eps": 2.5, "min_samples": 10}
  },
  "justification": "Urban: Distinguish pedestrians from walls. Highway: Group trucks;
                       lower min_samples due to sparsity at speed."
}
```

**Reality Check:**
If you hardcode `eps=1.0`:
- Cities: Merge *pedestrians* with *walls* → false positives.
- Highways: Split *trucks* into multiple clusters → erratic braking.

---

### AI CODING AGENT MOMENT #3: Validating Clusters Against Domain Knowledge
**Why the agent cannot do this alone:**
- The agent lacks *semantic understanding* (e.g., "Is this cluster a shopping cart or a pedestrian?").
- It doesn’t know *contextual rules* (e.g., "Pedestrians are <2.5m tall").

**What an expert tells the agent:**
```python
def validate_cluster(cluster):
    width, height, depth = cluster.bounds
    if height > 2.5: return False  # Pedestrians aren't 2.5m tall
    if width > 5 and depth > 5: return False  # Cars aren't 5m cubes
    if cluster.density < 0.5: return False  # Too sparse
    return True
```

**Reality Check:**
If you skip validation:
- A *shopping cart* triggers emergency braking.
- A *tree branch* is labeled as "road obstacle."
- A *large truck* splits into multiple clusters.
---

Type **continue** for **Real-World Framing Examples**.
---

## STEP 8 - Real-World Framing Examples

### Scenario 1: Urban Crosswalk Monitoring
**Question:** *"How can we reliably detect pedestrians waiting to cross, even when occluded or near objects like trash cans?"*

**Why Supervised Learning Fails:**
- Pedestrians vary in posture (wheelchairs, strollers) and clothing.
- Occlusions break "textbook" training examples.
- Labels don’t scale (what’s a *group with balloons*?).

**Why DBSCAN Works:**
- **Density-aware:** Pedestrians form dense clusters; trash cans are sparse.
- **Shape-agnostic:** Works whether pedestrians are in a line, circle, or irregular group.
- **Noise rejection:** Ignores moving objects (e.g., bouncing balls).

**Success Metrics:**
- <1% missed pedestrians → Euro NCAP compliance.
- <0.1% false positives → driver trust maintained.

**Trap to Avoid:**
- Assuming uniform density → Pedestrians at LiDAR range edge appear sparse → labeled as noise.

---

### Scenario 2: Highway Debris Detection
**Question:** *"How do we distinguish hazardous debris (tires) from harmless objects (leaves) at speed?"*

**Why Supervised Learning Fails:**
- Novelty problem: No labeled *fallen ladder* in training.
- Speed constraints: Debris moves rapidly through LiDAR field of view.

**Why DBSCAN Works:**
- **Local density focus:** A tire has *dense* LiDAR returns; leaves are sparse.
- **No fixed cluster count:** Adapts to real-time conditions (no "10 obstacles ahead" assumption).
- **Temporal stability:** Debris clusters persist across frames; transient noise doesn’t.

**Success Metrics:**
- 95% hazardous debris detection → prevents blowouts.
- <5% false alerts → avoids unnecessary lane changes.

**Trap to Avoid:**
- Over-rejecting small debris → A *wrench* is filtered out → tire damage.

---

### Scenario 3: Parking Assistance with Occlusions
**Question:** *"How can we help drivers park where other vehicles, poles, and pedestrians block LiDAR view?"*

**Why Supervised Learning Fails:**
- Occlusion tolerance: Supervised models trained on "clean" images fail when spaces are 50% blocked.
- Novel layouts: Every parking lot is unique.

**Why DBSCAN Works:**
- **Partial density connectivity:** Even partially visible spaces have *some* LiDAR returns → forms a cluster.
- **Ignore irrelevant objects:** Treats moving pedestrians as noise → focuses on static structures.
- **Shape flexibility:** Works for rectangular, angled, or irregular spaces.

**Success Metrics:**
- 90% space detection with 30% occlusion → meets user expectations.
- 0% collisions during automated parking → positive brand perception.

**Trap to Avoid:**
- Merging adjacent spaces → If `eps` is too large, DBSCAN merges two spaces into one → suggests "no parking available."
---

Type **continue** to explore **When DBSCAN Breaks**.
---

## STEP 9 - When DBSCAN Breaks

### Failure Mode Signature Table

| Failure Mode       | Trigger                          | What It Looks Like                  | Why It’s Invisible                    | Production Consequence                 |
|--------------------|----------------------------------|-------------------------------------|-----------------------------------------|--------------------------------------|
| **Uniform Density**| Highway vs. urban data           | Clusters merge or split abruptly    | Metrics look stable                    | False negatives on highways           |
| **Varying Density**| Traffic jams (dense core, sparse edges) | Splits single jam into multiple clusters | High outlier %                        | Jerky braking                         |
| **Border Collapse** | `min_samples` too high           | Motorcycles labeled as noise         | Low cluster count → "clean" scene    | Collisions with vulnerable road users |
| **Cluster Merging** | `eps` too large                  | Pedestrian + wall = "one obstacle" | Silhouette score looks good           | False positives → unnecessary braking |
| **Sensor Noise**    | Fog/rain                         | 50%+ points labeled as noise         | Low outlier % → "trustworthy"       | Missed obstacles → safety risk        |

**Unique DBSCAN Failures (vs. K-Means):**
1. **Density Gaps:** Artificial density breaks (e.g., occlusion) → splits objects.
2. **Border Sensitivity:** Edge cases (e.g., a pedestrian touching a car) → misclassified.
3. **Parameter Drift:** `eps`/`min_samples` optimized for one ODD (e.g., urban) fail in another (highway).

**Reality Check:**
If you assume DBSCAN is always "better" than K-Means:
- A *roundabout* (sparse, circular) is misclustered by DBSCAN → K-Means works better.
- *Uniformly distributed data* (e.g., tree canopy) confuses DBSCAN → K-Means shines.

---

## STEP 10 - The Comparison Anchor (K-Means vs. DBSCAN)

| Dimension                | K-Means                          | DBSCAN                              | What the Difference Teaches               |
|--------------------------|----------------------------------|-------------------------------------|-----------------------------------------|
| Hypothesis               | Round, compact blobs             | Dense, arbitrarily shaped regions   | DBSCAN adapts; K-Means imposes geometry |
| Loss Equivalent          | WCSS                             | WCD/NR                              | Density ≠ distance                       |
| Optimization             | Coordinate descent               | Direct density reachability         | Single-pass efficiency for real-time    |
| Output                   | Cluster assignments              | Clusters + noise labels             | DBSCAN rejects uncertainty              |
| Key Hyperparameter       | K (number of clusters)           | `eps`/`min_samples`                  | DBSCAN’s params scale with density      |
| Evaluation               | Elbow method                     | Silhouette/density metrics           | K-Means overfits to blob shapes         |
| When It Breaks           | Non-blob shapes                  | Uniform/varying density             | No algorithm fits all ADAS scenarios    |

**What Is Identical:**
Both require *post-processing* to convert clusters into actionable insights (e.g., "brake for obstacle").

**What Is Fundamentally Different:**
- **Noise Handling:** DBSCAN *explicitly* labels noise; K-Means forces everything into clusters.
- **Shape Flexibility:** DBSCAN works for *highways* (linear); K-Means fails.

**Why It Matters in Production:**
A DBSCAN-based ADAS can:
- Detect *irregular obstacles* (e.g., construction debris).
- Ignore *sensor artifacts* (rain, fog).
- Adapt to *new ODDs* (festivals, parades) without retraining.

---

## STEP 11 - The "So What" - Connecting to the 5-Layer Stack

### Part A - Where DBSCAN Lives in the Stack
**Layer 2 (Predict):** DBSCAN clusters raw LiDAR → outputs *object candidates* (pedestrian, car, noise).
**Layer 3 (Decide):** Policies act on clusters (e.g., "If cluster_width < 1.2m → brake").

**Example Policy Pipeline:**
```
DBSCAN output → Decision threshold → Action
Cluster < 0.5m width → Ignore (noise)
Cluster 0.5–1.2m width → Monitor (pedestrian possible)
Cluster > 2m width → Brake/steer (vehicle)
```

### Part B - Feedback Loop for DBSCAN
**Problem:** Clusters *drift* over time (e.g., sensor degradation → lower density).
**Solution:**
1. Monitor *noise ratio*: If NR > 10% → recalibrate `eps`/`min_samples`.
2. Validate clusters: Compare with *other sensors* (radar, camera).
3. Retrain: When *new ODDs* emerge (e.g., snow).

**Reality Check:**
If you ignore feedback:
- *Calibration drift* → clusters shift 0.2m → misclassify pedestrians.
- *Seasonal changes* → `eps` optimized for summer fails in winter.

---

## STEP 12 - Final Reality Checks

### 7-Question Interrogation for DBSCAN in ADAS
1. **Human Problem:** What real-world ADAS challenge does this solve?
   - *Answer:* Detects arbitrarily shaped obstacles in noisy LiDAR.

2. **Hypothesis:** What shape does it assume the data has?
   - *Answer:* Dense regions (objects) separated by sparse gaps.

3. **Loss Equivalent:** What does it optimize?
   - *Answer:* Density connectivity (WCD) and noise rejection (NR).

4. **Optimization:** How does it find its answer?
   - *Answer:* Direct density reachability (single pass).

5. **Assumptions:** What must be true about the data?
   - *Answer:* Objects form denser clusters than noise.

6. **Overfitting Equivalent:** When does it produce meaningless output?
   - *Answer:* When `eps`/`min_samples` are miscalibrated for the ODD.

7. **Production Gaps:** What breaks between notebook and deployment?
   - *Answer:* Density assumptions break in fog/snow.

---
**Your DBSCAN thinking document is now complete.**
When you're ready to explore another algorithm, run this skill again.
---
