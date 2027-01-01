# KNIME Workflow Container Color Scheme

This document defines the standard color-coding taxonomy for workflow container boxes and annotation boundaries within the H&M diagnostic suite and academic data pipelines. Utilizing a consistent color scheme enhances visual readability, separates data phases logically, and ensures presentation-grade execution.

## Palette and functional taxonomy

### Row 1: Neutrals and structural baselines

- **No color / default outline**
  Function: Standard scratchpads, non-executed utility blocks, or unstructured helper nodes.
- **Light Gray (#D1D5DB)**
  Function: Documentation blocks, metadata notes, or background context wrappers that are strictly informational.
- **Dark Slate Gray (#4B5563)**
  Function: Infrastructure settings, environmental parameters, or pre-processing configuration scripts.
- **Teal / Cyan (#0E7490)**
  Function: Secondary data lookups, auxiliary streams, or supplementary database connectors (e.g., secondary product catalog feeds).
- **Deep Navy Blue (#1E3A8A)**
  Function: Core ingestion pipelines, raw data loading, and foundational joins (e.g., 01_extract).

### Row 2: Operational flow and execution states

- **Yellow (#FACC15, default accent)**
  Function: Primary data transformation, standard feature engineering, MICE imputation steps, and primary processing loops (matches standard KNIME group box standards).
- **Amber / Orange (#F97316)**
  Function: Intermediate validation checkpoints, feature filtering, or decision boundary splitting (e.g., training vs. test sets).
- **Coral Red (#EF4444)**
  Function: Error-handling branches, fallback data routines, exception flags, or deprecated legacy blocks requiring special review.
- **Lime / Chartreuse (#84CC16)**
  Function: Performance metric calculation, model evaluation loops, decision tree learners, and accuracy scoring.
- **Emerald Green (#22C55E)**
  Function: Final data output generation, model pooling, majority voting aggregation, and CSV writing steps.

### Row 3: Domain and contextual subgroups

- **Pale Sage Green (#C7D2FE / Light Neutral)**
  Function: Minor helper subroutines, auxiliary feature engineering, or secondary metrics tracking.
- **Muted Teal / Seafoam (#2DD4BF / #14B8A6)**
  Function: Customer segmentation layers, frequency mapping, and transaction aggregation groupings.
- **Dark Forest Teal (#134E4A)**
  Function: Deep historical data transformation, temporal feature cuts, and churn boundary partitions (e.g., pre-2020-06-24 cutoff rules).
- **Warm Beige / Tan (#D4B2A7)**
  Function: Descriptive statistics tracking, missingness pattern checks, and diagnostic log containers.
- **Earth Brown (#78350F)**
  Function: Raw file storage validation, backup checkpoints, or archival data dumps.

## Implementation guidelines

- **Consistency:** Never mix operational color meanings across different workflow files. If a container represents model training, it must remain Lime/Chartreuse or Yellow consistently.
- **Naming convention:** Always place a clear title in the top-left corner of each container box using the established taxonomy.
- **Bounding box padding:** Ensure multi-line node descriptions maintain a minimum 40px internal clearance from any colored border to prevent text clipping.

## Box colors used in the saved workflows

KNIME stores the border color as one integer (0xRRGGBB).

- 00_check: all three boxes (counts of the raw files) = Warm Beige / Tan.
- 01_extract: sampling box and join box = Deep Navy Blue.
- 02_mice:
  - "Insert our dataset" = Deep Navy Blue;
  - "Create 5 complete datasets using the R package mice" = Yellow;
  - "Missingness checks before mice" = Warm Beige / Tan;
  - "Recoverability check" = Lime / Chartreuse.
- 03_clean:
  - "Insert our dataset" = Deep Navy Blue;
  - checks box and the club status comparison box = Warm Beige / Tan;
  - Channel, orders and price factor box = Yellow;
  - Category and clean items box = Emerald Green;
  - orders, customers and churn box = Dark Forest Teal;
  - newsletter, assignment names, outliers and store proxy box = Yellow;
  - final clean orders box = Emerald Green.
- "How to read the labels" box in every workflow = Light Gray.
- 05_churn:
  - "Pre-cutoff purchase history" and "Post-cutoff customer activity" = Dark Forest Teal;
  - "Churn label and data preparation" = Yellow;
  - "Class distribution", "Segment-level churn analysis", "Priority segment analysis" and "One-time buyer analysis" = Warm Beige / Tan;
  - "Decision tree and model evaluation" = Lime / Chartreuse;
  - "RFM segmentation" (training data) and "RFM assignment" (test data) = Muted Teal / Seafoam (#14B8A6).
- 06_channel:
  - "Overall channel comparison" (all orders) = Warm Beige / Tan;
  - "Sensitivity check" (excluding outliers) and "Pre-COVID channel comparison" = Amber / Orange;
  - "Monthly Channel development / COVID" = Dark Forest Teal;
  - "Purchase frequency per customer and channel" and "Customer channel usage" (online, physical or both) = Muted Teal / Seafoam (#14B8A6).
- Boxes added so that every node sits in a box:
  - 04_Segmentation: "Filters one scenario" (04_J3.c1) = Amber / Orange; the "Join Clean Data with Imputed_Mi" box widened to hold 04_J2;
  - 05_churn: "Reads clean_orders.csv" (05_R1, 05_R1.1) = Deep Navy Blue; "Train/test split" (05_RE1.a1) = Amber / Orange; "How to read the labels" legend = Light Gray;
  - 06_channel: "Reads clean_orders.csv and labels each order Online or Physical" (06_R1, 06_RE1) = Deep Navy Blue; "How to read the labels" legend = Light Gray.
