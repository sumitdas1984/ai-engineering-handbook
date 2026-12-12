# Production ML Engineering Readiness

## Focused Preparation Guide for Senior, Staff and Principal ML Engineer Interviews

**Purpose:** Close the gap between building and deploying individual ML
models and designing, operating and evolving reliable production ML
systems.

**Recommended learning approach:** Learn one capability at a time,
implement it in the existing Predictive Maintenance project, and
practise explaining the design decisions as an ML system-design
interview.

------------------------------------------------------------------------

# 1. The Gap This Guide Is Designed to Close

Your experience already covers important parts of the ML lifecycle:

-   Exploratory Data Analysis (EDA)
-   Feature engineering
-   Model building and algorithm selection
-   Model evaluation
-   Inference implementation
-   Model/API deployment

The main development opportunity is to demonstrate that you can own the
**full production ML lifecycle**, including the engineering systems
around the model.

At Senior, Staff and Principal levels, interviewers often expect more
than knowing how to train a good model. They want to understand whether
you can design a system that repeatedly produces trustworthy models,
deploys them safely, detects failures, responds to change and operates
within cost and reliability constraints.

The priority gaps to close are:

1.  Reproducible data and feature pipelines.
2.  Training-pipeline orchestration and automation.
3.  Model registry, release management and rollback.
4.  Production monitoring across data, model and infrastructure.
5.  Retraining strategy and safe model promotion.
6.  ML-specific testing, CI/CD and operational reliability.
7.  End-to-end ML system design and technical trade-off reasoning.

This guide deliberately does **not** spend much time revisiting basic
EDA, algorithm theory or standard metric definitions. Those are assumed
foundations. The focus is on the production engineering capabilities
that connect the stages.

------------------------------------------------------------------------

# 2. Target Capability: What You Should Be Able to Design

By the end of this preparation, you should be able to design and explain
a system like this:

``` text
                    OFFLINE / DEVELOPMENT
                    ---------------------

 Data Sources
      |
      v
 Data Ingestion
      |
      v
 Data Validation
      |
      v
 Feature Engineering Pipeline
      |
      +---------------------> Feature Dataset / Feature Store
      |                                  |
      v                                  v
 Training Data Builder ------------> Training Pipeline
                                         |
                                         v
                                  Model Evaluation
                                         |
                                         v
                                  Model Registry
                                         |
                                  Approval / Gate
                                         |
                                         v
                                  Model Deployment
                                         |
                                         v

                    ONLINE / PRODUCTION
                    -------------------

 Applications / Sensors
      |
      v
 Input Validation
      |
      v
 Feature Retrieval / Transformation
      |
      v
 Model Serving API
      |
      v
 Predictions + Metadata
      |
      +---------------------> Prediction / Feedback Store
      |                                  |
      v                                  v
 Application Action                 Labels Arrive
                                         |
                                         v
                              Model Performance Monitoring
                                         |
                                         v
                              Retraining Decision / Trigger
                                         |
                                         v
                              Candidate Training & Evaluation
                                         |
                                         v
                              Controlled Model Promotion

 Cross-cutting capabilities:
 CI/CD | Testing | Observability | Security | Versioning | Governance
```

You do not need to use every component in every project. A senior
engineer should be able to explain when a component is necessary, when
it is not, and what trade-off it introduces.

## The core distinction

**Model development** answers: Can we build a model that performs well?

**Production ML engineering** answers:

-   Can we reproduce how this model was built?
-   Can we run the pipeline reliably?
-   Can training and serving use consistent features?
-   Can we deploy a new version safely?
-   Can we detect when data, model or infrastructure health changes?
-   Can we retrain and promote a better model without disrupting
    production?
-   Can we operate the system at an acceptable cost and level of
    reliability?

------------------------------------------------------------------------

# 3. Priority-Based Learning Plan

Recommended order:

  -----------------------------------------------------------------------
  Priority                Module                  Why it matters
  ----------------------- ----------------------- -----------------------
  P0                      1\. Production ML       Provides the end-to-end
                          Architecture &          system view expected in
                          Lifecycle               senior interviews

  P0                      2\. Data and Feature    Addresses the gap
                          Pipelines               between notebook
                                                  feature work and
                                                  reliable reusable
                                                  pipelines

  P0                      3\. Automated Training  Explains how models are
                          Pipelines &             built repeatedly and
                          Orchestration           reproducibly

  P0                      4\. Model Registry,     Connects
                          Release and Rollback    experimentation to
                                                  controlled production
                                                  releases

  P0                      5\. Production          Covers data, model and
                          Monitoring &            service health after
                          Observability           deployment

  P0                      6\. Retraining and      Covers the full model
                          Model Lifecycle         feedback loop
                          Automation              

  P1                      7\. ML Testing, CI/CD   Shows how to make ML
                          and Reliability         systems safe to change

  P1                      8\. ML System Design,   Develops architecture
                          Scale and Cost          and trade-off skills
                                                  for Staff/Principal
                                                  interviews
  -----------------------------------------------------------------------

**Focus rule:** Work through these modules in sequence. Do not start
multiple production projects or introduce complex infrastructure before
the current capability is understood and implemented.

------------------------------------------------------------------------

# 4. Module-by-Module Study Guide

## Module 1 -- Production ML Architecture and Lifecycle

**Priority:** P0\
**Goal:** Move from thinking in terms of a model to thinking in terms of
an end-to-end ML system.

### What to learn

1.  Offline development/training versus online inference.
2.  Data ingestion, validation, transformation and feature generation.
3.  Training pipeline versus inference pipeline.
4.  Model artifact, registry and serving.
5.  Prediction logging, feedback and label acquisition.
6.  Monitoring, retraining and promotion.
7.  Batch, real-time and streaming architecture choices.

### Why it matters

A common senior-level interview question is: "Design an end-to-end ML
platform or production ML solution."

A weak answer jumps directly to an algorithm or API. A stronger answer
clarifies the business workflow, data flow, training/serving boundaries,
operational requirements and feedback loop.

### How to approach it

For every system-design problem, draw two connected paths:

**Offline path** - Acquire and validate data. - Build features and
training datasets. - Train and evaluate candidates. - Register and
approve a model. - Deploy the selected version.

**Online path** - Accept a request or event. - Validate and transform
input. - Retrieve or calculate features. - Generate a prediction. -
Return and log the prediction. - Join predictions with actual outcomes
later.

Then add cross-cutting concerns: versioning, security, testing,
monitoring, reliability and cost.

### Apply it to Predictive Maintenance

Create a one-page architecture showing: - Where the machine observations
originate. - How batch observations are validated. - How training data
is generated. - How a model is trained and registered. - How FastAPI
serves predictions. - Where predictions and delayed labels are stored. -
How monitoring and retraining connect.

### Interview questions to practise

-   Design an end-to-end production ML system.
-   What is the difference between a training pipeline and an inference
    pipeline?
-   What components are required beyond a model-serving API?
-   How would you design batch versus online inference?
-   How would you support model versioning and rollback?

### Completion criterion

You can explain the complete architecture in 5--10 minutes, identify
component responsibilities, and justify why each component is present.

------------------------------------------------------------------------

## Module 2 -- Data Engineering and Feature Pipelines

**Priority:** P0\
**Goal:** Learn how to turn notebook-based data preparation and feature
engineering into repeatable, testable production pipelines.

### What to learn

#### A. Data pipeline fundamentals

-   Batch ingestion versus streaming ingestion.
-   Raw, validated, transformed and curated datasets.
-   Data contracts: schema, types, units, nullability, ranges and
    required fields.
-   Idempotency: rerunning a pipeline should not create unintended
    duplicate or inconsistent results.
-   Incremental processing versus full refresh.
-   Late-arriving and out-of-order data.
-   Data quality checks and failure handling.

#### B. Feature pipeline design

A feature pipeline converts source records into model-ready features.

Understand: - Reusable feature transformation functions. - Feature
definitions and ownership. - Feature computation during training and
inference. - Feature freshness and update frequency. - Feature
versioning and backward compatibility. - Point-in-time correctness for
historical training data.

#### C. Training-serving skew

Training-serving skew occurs when the feature values or transformations
used during training differ from those used at inference.

Examples: - Training uses a standardized temperature, while inference
sends the raw value. - Training calculates a rolling average using
historical records, while serving calculates it using a different
window. - Training uses a category mapping that is different from
production.

Prevent it by sharing transformation code or feature definitions,
versioning features and testing training/serving parity.

#### D. Feature Store concepts

Understand the purpose and trade-offs of a feature store.

  -----------------------------------------------------------------------
  Concept                             Purpose
  ----------------------------------- -----------------------------------
  Offline store                       Historical feature values used for
                                      training and analysis

  Online store                        Low-latency feature retrieval for
                                      online inference

  Feature registry/catalog            Definitions, ownership, metadata
                                      and versions

  Point-in-time retrieval             Reconstructs feature values as they
                                      were available at a historical
                                      prediction time
  -----------------------------------------------------------------------

A feature store is not mandatory for every ML application. It becomes
valuable when features are reused across models or teams, online and
offline consistency matters, and feature governance/serving requirements
justify the added platform.

### Why it matters

Feature engineering in a notebook proves that you can create useful
variables. A production feature pipeline must also be repeatable,
versioned, validated, efficient and consistent between training and
serving.

### How to implement it

For the Predictive Maintenance project:

1.  Move reusable transformations out of the notebook into
    `src/features/`.
2.  Define a clear input schema and feature output schema.
3.  Build a pipeline that reads raw observations, validates them and
    writes processed features.
4.  Make the pipeline safe to rerun.
5.  Add tests for feature calculations and invalid input.
6.  Use the same transformation implementation in training and
    inference.
7.  Document feature names, definitions, units and availability.

Because the AI4I dataset is static and has no real machine history, do
not invent historical rolling features. Demonstrate the pipeline with
available measurements and explicitly label any simulated temporal data.

### Tools and concepts to recognize

-   pandas / PySpark for transformation.
-   Scikit-learn `Pipeline` and `ColumnTransformer` for model
    preprocessing.
-   Airflow, Prefect or Dagster for workflow orchestration (study the
    concepts before selecting a tool).
-   Feast as an example of an open-source feature store.
-   Parquet and a database/object store for persisted datasets.

### Interview questions to practise

-   How would you design a reusable feature engineering pipeline?
-   How do you prevent training-serving skew?
-   What is a feature store, and when would you use one?
-   What is point-in-time correctness and why does it matter?
-   How do you handle late-arriving data and schema changes?
-   How would you make a data pipeline idempotent?

### Completion criterion

You can explain and demonstrate a reusable feature pipeline with schema
validation, deterministic transformations, tests and consistent
training/inference behavior.

------------------------------------------------------------------------

## Module 3 -- Automated Training Pipelines and Orchestration

**Priority:** P0\
**Goal:** Understand how model training becomes a reproducible,
automated workflow rather than a manually executed notebook.

### What to learn

#### A. Training pipeline stages

A typical automated workflow:

``` text
Data Availability Check
        |
        v
Data Validation
        |
        v
Feature Generation
        |
        v
Training Dataset Creation
        |
        v
Model Training
        |
        v
Evaluation
        |
        v
Acceptance Checks
        |
        v
Model Registration
```

Each step should have clear inputs, outputs, dependencies, logs and
failure behavior.

#### B. Workflow orchestration

An orchestrator manages task dependencies, execution, retries,
scheduling and status.

Understand: - DAG (Directed Acyclic Graph). - Task dependencies. -
Scheduling and event-based triggers. - Retries and timeouts. - Backfills
and reruns. - Parameterized workflows. - Failure notifications. -
Artifact passing between tasks.

Tools to recognize: Airflow, Prefect, Dagster and managed cloud pipeline
services.

Do not confuse an orchestrator with a model trainer. The orchestrator
controls workflow execution; individual tasks perform data processing,
training or evaluation.

#### C. Experiment tracking

Track: - Dataset and feature versions. - Code commit. -
Hyperparameters. - Metrics. - Training environment. - Model artifacts. -
Run status and timestamps.

MLflow Tracking is one example. The goal is to reproduce a run and
understand why one candidate differs from another.

#### D. Reproducible training

A reproducible pipeline should define: - Data inputs and version. - Code
and configuration. - Dependency/environment versions. - Random seeds
where applicable. - Feature and preprocessing logic. - Evaluation
procedure. - Output artifact and metadata.

Exact bit-for-bit reproducibility may not always be possible across
hardware or distributed execution, but the pipeline should preserve
enough information to explain and reproduce the experiment within
understood tolerances.

### Why it matters

Manual training is fragile: - Steps may be skipped. - Different
engineers may use different configurations. - Results may not be
reproducible. - Failures may go unnoticed. - There may be no reliable
history of which data produced a model.

Automation makes model development repeatable and operationally
manageable.

### How to implement it

Create a simple pipeline with separate Python entry points:

1.  `validate_data`
2.  `build_features`
3.  `train_model`
4.  `evaluate_model`
5.  `register_candidate`

Start by running these steps locally from a single orchestrating script.
Then introduce a lightweight scheduler/orchestrator only after task
boundaries are clear.

Use MLflow to record parameters, metrics, artifacts and run metadata.

### Interview questions to practise

-   How would you automate model training end to end?
-   What is a DAG?
-   How do you handle task retries and partial pipeline failures?
-   How do you reproduce a model trained six months ago?
-   What is the difference between experiment tracking and model
    registry?
-   How would you schedule periodic versus event-triggered training?

### Completion criterion

You can run a parameterized training workflow from data validation
through evaluation and artifact registration, inspect its run history
and explain how it recovers from failures.

------------------------------------------------------------------------

## Module 4 -- Model Registry, Release Management and Rollback

**Priority:** P0\
**Goal:** Understand how candidate models become approved production
models and how releases are controlled.

### What to learn

#### A. Model registry

A model registry stores model versions and associated metadata.

Typical information: - Model artifact. - Version identifier. - Training
run and dataset lineage. - Metrics and evaluation report. - Model
signature/input-output schema. - Dependencies. - Approval or deployment
status.

MLflow Model Registry is one example.

#### B. Model lifecycle states

A simplified lifecycle:

``` text
Training Run
    |
    v
Candidate Model
    |
    v
Validation / Approval
    |
    v
Staging
    |
    v
Production
    |
    v
Archived / Retired
```

Exact state names vary by platform and organization.

#### C. Release strategies

  -----------------------------------------------------------------------
  Strategy                How it works            Main use
  ----------------------- ----------------------- -----------------------
  Rolling replacement     Replace the old version Standard service
                          through the deployment  updates
                          platform                

  Blue-green              Maintain old and new    Fast switch and
                          environments, then      rollback
                          switch traffic          

  Canary                  Send a small traffic    Limit release risk
                          share to the new        
                          version, then increase  
                          gradually               

  Shadow                  Run candidate on        Compare behavior before
                          production inputs       promotion
                          without using its       
                          output for decisions    
  -----------------------------------------------------------------------

Shadow deployment and canary deployment are not the same. Shadow
observes the candidate without allowing it to control decisions; canary
gives the candidate a controlled portion of real traffic.

#### D. Rollback

A production release must have a rollback plan: - Preserve the last
known-good model artifact. - Preserve compatible code and
dependencies. - Know how traffic or model aliases are switched back. -
Define rollback triggers. - Verify that rollback itself works.

#### E. Model and API compatibility

A model can be incompatible with a serving API or feature schema.
Consider: - Input schema changes. - Feature additions/removals. - Model
version compatibility. - API versioning. - Dependency changes. -
Backward compatibility during rollout.

### Why it matters

A trained model should not become production simply because training
completed. It should pass defined quality, compatibility, security and
operational checks.

### How to implement it

1.  Log training runs in MLflow.
2.  Register a candidate model with metrics and lineage.
3.  Define promotion criteria.
4.  Deploy a selected model version.
5.  Keep the previous version available.
6.  Demonstrate a controlled version switch and rollback.

### Interview questions to practise

-   What is a model registry?
-   How do you promote a model from development to production?
-   How would you deploy a new model without disrupting users?
-   Explain shadow versus canary deployment.
-   How do you roll back a bad model release?
-   How do you manage model/API/feature compatibility?

### Completion criterion

You can demonstrate model versioning, candidate approval, production
selection and rollback, and explain how release strategies reduce risk.

------------------------------------------------------------------------

## Module 5 -- Production Monitoring and Observability

**Priority:** P0\
**Goal:** Learn to monitor the complete ML service, not just model
accuracy.

### What to learn

Monitoring should be separated into four areas.

#### A. Data quality monitoring

-   Missing-value rate.
-   Invalid or out-of-range values.
-   Unexpected categories.
-   Schema changes.
-   Data freshness.
-   Volume changes.
-   Duplicate or malformed records.

#### B. Data and feature drift

-   **Data drift:** Input feature distribution changes.
-   **Concept drift:** Relationship between input features and target
    changes.
-   **Feature drift:** Often used informally to refer to changes in
    individual feature distributions; define the monitored quantity
    precisely.

Methods to recognize: - PSI. - KS test. - Jensen-Shannon divergence. -
Distribution summaries and quantile comparisons.

A drift signal is not proof of model degradation. It should trigger
investigation.

#### C. Model performance monitoring

Once labels are available: - Precision, recall, F1 and PR-AUC. -
Confusion matrix. - Calibration, where probabilities matter. -
Segment-level performance. - Label delay and label coverage.

If labels are delayed, distinguish leading indicators (input drift, data
quality) from outcome-based metrics (actual model performance).

#### D. Infrastructure and service monitoring

-   Request rate and throughput.
-   Latency, including p95/p99.
-   Error and timeout rate.
-   CPU and memory.
-   Availability and health checks.
-   Queue depth and processing lag, where applicable.
-   Cost per prediction or workload.

#### E. Logs, metrics and traces

-   **Logs:** Detailed events, errors and structured request/prediction
    records.
-   **Metrics:** Numeric time-series measures used for dashboards and
    alerts.
-   **Traces:** Follow a request across multiple services to identify
    latency and failure points.

This is observability: having enough information to understand why the
system behaves as it does.

### Why it matters

A model can remain mathematically unchanged while the production system
fails because: - An upstream sensor changes units. - A feature becomes
missing. - The API latency increases. - A dependency fails. - The
model's predictions become less useful. - Labels stop arriving.

Model-quality monitoring alone cannot detect every operational failure.

### How to implement it

For the project, log each inference with: - Prediction ID. -
Event/observation ID where available. - Timestamp. - Model version. -
Feature/pipeline version. - Prediction and probability. - Validation
status and inference latency.

Store actual labels separately when they arrive, then join them to
predictions using stable identifiers.

Build: 1. Data-quality checks before inference. 2. Drift reports
comparing a reference dataset with recent batches. 3. Performance
reports when labels arrive. 4. API health and latency metrics. 5. Alerts
with clear owners and response actions.

### Tools to recognize

  Tool            Role
  --------------- ----------------------------------------------
  Evidently       Data and model quality/drift reports
  MLflow          Experiment tracking and model lifecycle
  Prometheus      Metrics collection
  Grafana         Dashboards and alert visualization
  OpenTelemetry   Instrumentation for traces, metrics and logs
  CloudWatch      AWS logs, metrics and alarms

You do not need to deploy every tool. Understand the role each plays and
select a minimal stack for the use case.

### Interview questions to practise

-   What would you monitor after deploying an ML model?
-   How do you distinguish data drift from concept drift?
-   How do you monitor performance when labels are delayed?
-   What is the difference between logs, metrics and traces?
-   What are p95 and p99 latency?
-   How would you design an alerting strategy?
-   Does drift automatically mean the model must be retrained?

### Completion criterion

You can explain a monitoring design that covers data quality, drift,
labelled performance and infrastructure, including what each alert
should cause the team to do.

------------------------------------------------------------------------

## Module 6 -- Retraining and Model Lifecycle Automation

**Priority:** P0\
**Goal:** Design the feedback loop that decides when a model should be
updated and how a candidate is safely promoted.

### What to learn

#### A. Retraining triggers

-   Scheduled: weekly, monthly or quarterly.
-   Performance-based: a metric falls below an agreed threshold.
-   Data-change-based: significant validated changes warrant
    investigation.
-   Data-volume-based: enough new labelled data is available.
-   Business-triggered: a new product, machine, policy or process
    changes the problem.

Drift alone should not automatically replace a model. Retraining needs
suitable data and a reason to believe a candidate can improve the
system.

#### B. Label acquisition and delay

Understand: - How actual outcomes are obtained. - How predictions are
linked to later outcomes. - How to handle missing or delayed labels. -
How to avoid training on incorrect or immature labels. - How to maintain
a reliable labelled dataset.

This is often one of the hardest parts of production ML: the model can
predict today, but the ground truth may only be known days or weeks
later.

#### C. Training data window strategy

When new data arrives, decide whether to: - Combine all historical and
new data. - Use a recent sliding time window. - Weight recent
observations more heavily. - Retain older rare cases to preserve
coverage.

The right strategy depends on the rate and nature of change. A sliding
window can adapt faster but may forget rare historical conditions.

#### D. Candidate evaluation and promotion

A safe retraining workflow:

``` text
Trigger / New Labelled Data
          |
          v
Data Quality & Label Validation
          |
          v
Build Updated Training Dataset
          |
          v
Train Candidate
          |
          v
Evaluate Candidate
          |
          v
Compare with Current Production Model
          |
       Pass criteria?
         /      \
       Yes       No
        |         |
        v         v
     Promote    Reject
        |
        v
   Monitor Release
        |
        v
   Rollback if needed
```

Compare candidates on independent evaluation data. Do not evaluate a
candidate only on data used to train it.

#### E. Retraining versus incremental learning

-   **Full retraining:** Train a new model using a selected training
    dataset.
-   **Incremental learning:** Update an existing model using new
    observations, if the algorithm supports it.

Not all algorithms support safe incremental updates. Standard Random
Forest and common XGBoost workflows are typically retrained rather than
updated continuously in place.

### Why it matters

A naive automatic retraining job can make production worse: - New data
may be noisy or incorrectly labelled. - A drift event may be
temporary. - A candidate may overfit recent data. - The candidate may
improve overall metrics while harming an important segment. - Deployment
may introduce compatibility or latency problems.

Retraining and promotion therefore need separate controls.

### How to implement it

For the project: 1. Simulate batch observations. 2. Store predictions
with stable IDs and model versions. 3. Reveal ground-truth labels after
a configurable delay. 4. Accumulate eligible labelled data. 5. Trigger
candidate training using a configurable rule. 6. Compare the candidate
with the current model on a fixed independent evaluation set. 7. Promote
only if acceptance criteria pass. 8. Preserve rollback to the previous
model.

Because the source dataset is static, clearly identify simulated label
delay, data drift and retraining triggers as simulation mechanisms.

### Interview questions to practise

-   What should trigger model retraining?
-   How do you handle delayed labels?
-   How do you decide between full retraining and incremental learning?
-   How do you avoid replacing a good model with a worse candidate?
-   How do you compare a candidate with the current production model?
-   How do you handle catastrophic forgetting or loss of rare-class
    performance?
-   How do you design automated promotion with human approval where
    necessary?

### Completion criterion

You can describe a complete feedback loop from prediction logging to
label acquisition, candidate training, evaluation, promotion and
rollback.

------------------------------------------------------------------------

## Module 7 -- ML Testing, CI/CD and Reliability

**Priority:** P1\
**Goal:** Learn how to make ML pipelines and services safe to modify and
release.

### What to learn

#### A. Testing layers

  ------------------------------------------------------------------------
  Test type               What it checks          Example
  ----------------------- ----------------------- ------------------------
  Unit tests              Individual functions    Temperature-difference
                                                  feature calculation

  Data tests              Schema, nulls, ranges,  Required column exists
                          categories              and values are valid

  Pipeline tests          End-to-end              Raw input produces
                          transformation behavior expected feature schema

  Model tests             Model behavior and      Output shape, valid
                          acceptance properties   probabilities, minimum
                                                  metric

  API tests               Request/response        Invalid input returns a
                          contract                validation error

  Integration tests       Components work         API loads registry model
                          together                and writes prediction

  Load/performance tests  Behavior under traffic  p95 latency under target
                                                  request volume

  Regression tests        New version does not    Prediction and schema
                          break known behavior    checks on a fixed test
                                                  set
  ------------------------------------------------------------------------

Model tests should not require every prediction to be identical across
all environments unless determinism is guaranteed. Prefer meaningful
invariants and agreed metric tolerances.

#### B. CI/CD for ML

A typical flow:

``` text
Code Change / Pull Request
          |
          v
Lint + Unit Tests
          |
          v
Data / Pipeline Tests
          |
          v
Build Container
          |
          v
Integration Tests
          |
          v
Security / Dependency Checks
          |
          v
Deploy to Staging
          |
          v
Smoke / Performance Tests
          |
          v
Approval + Production Release
```

Understand: - CI: automatically validate code changes. - CD: automate
delivery/deployment through controlled environments. - Pipeline CI: test
data and training code changes. - Model release: validate the model
artifact separately from application code.

#### C. Reliability concepts

-   Timeouts and retries.
-   Retry only operations that are safe to repeat.
-   Idempotent tasks.
-   Circuit breakers and graceful degradation.
-   Health/readiness checks.
-   Dead-letter handling for failed events where relevant.
-   Backpressure and queue limits.
-   Disaster recovery and rollback.
-   Dependency and artifact availability.

#### D. ML-specific failure modes

-   Data schema changes.
-   Feature calculation changes.
-   Model artifact missing or incompatible.
-   Training pipeline partially completed.
-   Model registry unavailable.
-   Inference timeout.
-   Prediction logging failure.
-   Labels not arriving.
-   A model passes offline metrics but fails in production due to skew.

### Why it matters

ML systems combine software, data and statistical behavior. Traditional
software tests alone do not validate data distributions or predictive
quality; model metrics alone do not validate service reliability.

### How to implement it

For the project: - Add unit tests for feature transformations. - Add
data-contract tests for required columns and ranges. - Add tests for
preprocessing/model pipeline consistency. - Add FastAPI request/response
tests. - Add an integration test that loads a versioned model. - Add a
minimum acceptance check for candidate evaluation. - Create a CI
workflow to run tests on code changes. - Build and test a Docker image
before release.

### Interview questions to practise

-   How do you test an ML pipeline?
-   What is different about CI/CD for ML compared with conventional
    software?
-   How do you test model quality in a deployment pipeline?
-   How do you make pipeline tasks idempotent?
-   What happens if model serving is unavailable?
-   How do you handle a bad deployment?

### Completion criterion

A code change triggers automated tests, and a model candidate must pass
data, model and integration checks before it can be released.

------------------------------------------------------------------------

## Module 8 -- ML System Design, Scale, Cost and Technical Leadership

**Priority:** P1\
**Goal:** Build the architecture and trade-off reasoning expected in
Staff and Principal interviews.

### What to learn

#### A. Workload characterization

Before selecting infrastructure, clarify: - Batch size and frequency. -
Online request rate. - Peak traffic and concurrency. - Latency SLO
(service-level objective). - Availability target. - Feature freshness. -
Model size and inference resource needs. - Label delay. - Data retention
and privacy constraints.

#### B. Serving architecture trade-offs

  -----------------------------------------------------------------------
  Design choice                       Considerations
  ----------------------------------- -----------------------------------
  Batch vs online                     Latency requirement, volume, cost
                                      and user workflow

  Synchronous vs asynchronous         Response-time need and duration of
                                      processing

  CPU vs GPU                          Model architecture, throughput,
                                      latency and cost

  Single model service vs shared      Number of models, ownership and
  platform                            operational complexity

  Local feature computation vs        Feature reuse, freshness, latency
  feature store                       and consistency

  Managed service vs self-managed     Speed and operational burden vs
                                      control and flexibility
  -----------------------------------------------------------------------

#### C. Scalability and performance

Understand: - Horizontal versus vertical scaling. - Stateless inference
services. - Request batching and micro-batching. - Model loading and
warm-up. - Caching, where outputs/features are safe to cache. -
Concurrency and worker configuration. - Queue-based asynchronous
processing. - CPU/GPU utilization and memory limits. - Tail latency
(p95/p99), not only average latency.

#### D. Cost engineering

Consider: - Cost per prediction or batch. - Idle serving capacity. -
CPU/GPU selection. - Training frequency and experiment budget. - Data
storage and retention. - Feature-store read/write costs. - Logging and
monitoring volume. - Managed service versus operational staffing cost.

A more complex architecture is not automatically more scalable or more
cost-effective.

#### E. Security and governance

Know the basics of: - Authentication and authorization. - Encryption in
transit and at rest. - Secrets management. - PII minimization and
retention. - Audit trails and model lineage. - Model artifact access
control. - Dependency and container scanning. - Approval and human
oversight for high-impact decisions.

#### F. Technical leadership

At Staff/Principal level, demonstrate that you can: - Establish
architecture principles and reusable patterns. - Identify platform
capabilities worth centralizing. - Avoid overengineering and unnecessary
tools. - Define service ownership and operational responsibilities. -
Explain trade-offs to product, data, infrastructure and business
stakeholders. - Set measurable reliability, quality and cost
objectives. - Guide teams through rollout, incidents and continuous
improvement.

### How to practise system design

Use this sequence for each interview problem:

1.  Clarify the business objective and user workflow.
2.  Estimate data volume, traffic, latency and availability needs.
3.  Define data sources, labels and feature availability.
4.  Draw offline training and online inference paths.
5.  Define model evaluation and release gates.
6.  Add monitoring, feedback and retraining.
7.  Discuss security, reliability and cost.
8.  Identify bottlenecks and failure scenarios.
9.  Explain trade-offs and what you would deliberately not build.

### Interview questions to practise

-   Design a real-time fraud detection system.
-   Design a batch demand-forecasting platform.
-   Design a predictive maintenance system.
-   Design a multi-model inference platform.
-   How would you scale an inference service from 10 to 10,000 requests
    per second?
-   How would you meet a strict p99 latency target?
-   How would you reduce inference cost without unacceptable quality
    loss?
-   When would you use a feature store, streaming platform or workflow
    orchestrator?
-   What would you centralize as a platform capability, and what should
    remain application-specific?

### Completion criterion

You can lead an ML system-design discussion from requirements to
architecture, quantify important constraints, compare alternatives and
defend a pragmatic design.

------------------------------------------------------------------------

# 5. Recommended Hands-on Implementation Strategy

Use the existing **`predictive-maintenance-ml`** project as the single
implementation vehicle. Do not start a separate project for each topic.

The objective is not to build a large cloud platform. It is to
demonstrate the engineering concepts in a small but coherent system.

## Suggested implementation milestones

  -----------------------------------------------------------------------
  Milestone               Capability              Deliverable
  ----------------------- ----------------------- -----------------------
  1                       Reusable data/feature   Validated
                          pipeline                raw-to-feature pipeline
                                                  with schema and unit
                                                  tests

  2                       Reproducible training   Scripted training
                                                  pipeline with
                                                  configuration and
                                                  experiment tracking

  3                       Model registry and      Versioned candidate
                          release                 model, evaluation
                                                  metadata and promotion
                                                  decision

  4                       Inference service       FastAPI service loading
                                                  a selected model
                                                  version

  5                       Prediction and label    Prediction records
                          logging                 joined to delayed
                                                  ground truth

  6                       Monitoring              Data-quality, drift,
                                                  model-performance and
                                                  API-health reports

  7                       Retraining workflow     Candidate retraining
                                                  with independent
                                                  evaluation and
                                                  promotion gate

  8                       CI/CD and reliability   Automated tests, Docker
                                                  build and controlled
                                                  release/rollback
                                                  demonstration
  -----------------------------------------------------------------------

## Suggested technology stack

Keep the initial stack deliberately small:

  --------------------------------------------------------------------------
  Capability                 Recommended tool        Reason
  -------------------------- ----------------------- -----------------------
  Data manipulation          pandas                  Sufficient for the AI4I
                                                     dataset

  ML pipeline                Scikit-learn            Preprocessing,
                                                     pipelines and baseline
                                                     models

  Strong tabular model       XGBoost                 Candidate boosting
                                                     model

  Experiment tracking /      MLflow                  Track runs and model
  registry                                           versions

  API serving                FastAPI                 Expose inference

  Persistence                PostgreSQL              Store prediction
                                                     records and labels

  Monitoring reports         Evidently               Data and model
                                                     quality/drift

  Scheduling/orchestration   Start with Python       Learn task boundaries
                             scripts; then Prefect   before adding
                             or Airflow concepts     orchestration

  Containerization           Docker                  Package application and
                                                     dependencies

  Testing                    Pytest                  Unit, data, API and
                                                     integration tests

  CI/CD                      GitHub Actions          Run tests and build
                                                     artifacts/images
  --------------------------------------------------------------------------

Do not add Kafka, Kubernetes, a distributed feature store or a complex
cloud architecture at the beginning. The dataset and current learning
milestone do not require them. Learn their design trade-offs so you can
discuss when they would become justified.

------------------------------------------------------------------------

# 6. Focused Interview Preparation: Questions You Must Be Ready For

These questions directly target the production engineering gaps this
guide is intended to close.

## Data and feature pipelines

1.  How would you convert notebook-based feature engineering into a
    reusable production pipeline?
2.  How do you ensure training-serving feature consistency?
3.  What is point-in-time correctness?
4.  When would you introduce a feature store?
5.  How do you handle schema evolution and late-arriving data?

## Training automation and MLOps

6.  How would you design an automated training pipeline?
7.  What responsibilities belong to an orchestrator?
8.  How do you reproduce a model from a previous training run?
9.  What is the difference between experiment tracking and a model
    registry?
10. How would you recover from a partially failed pipeline?

## Deployment and release

11. How would you deploy a new model without disrupting production?
12. Explain blue-green, canary and shadow deployment.
13. How do you roll back a model?
14. How do you manage model, API and feature versions?
15. How do you test model compatibility before deployment?

## Monitoring and retraining

16. What metrics would you monitor after deployment?
17. Explain data drift versus concept drift.
18. How do you monitor a model when ground-truth labels are delayed?
19. What should trigger retraining?
20. How do you decide whether a candidate model should replace the
    current model?
21. How do you prevent an automated retraining pipeline from degrading
    production?

## Reliability and system design

22. How would you design a low-latency inference service?
23. How would you scale model serving?
24. How do you monitor p95/p99 latency and error rates?
25. How would you test a production ML pipeline?
26. How would you design CI/CD for ML?
27. What are the main failure modes in a production ML system?
28. How would you balance prediction quality, infrastructure cost and
    operational complexity?

For each question, practise a structured response: -
Requirement/problem. - Proposed design. - Why this design. -
Alternatives and trade-offs. - Failure modes and safeguards. - How
success is measured.

------------------------------------------------------------------------

# 7. How to Present Your Experience Honestly and Strongly

You do not need to claim that you have personally operated every
component at enterprise scale. You should be able to distinguish:

1.  **Hands-on production experience:** What you designed, implemented
    and operated yourself.
2.  **Project exposure:** What you contributed to but did not own end to
    end.
3.  **PoC or learning experience:** What you have implemented
    experimentally.
4.  **Architecture knowledge:** What you can design and reason about,
    even if you have not operated it in production.

A credible senior-level answer explains the actual scope of your
ownership, then demonstrates that you understand the broader system and
its trade-offs.

For example:

> My strongest hands-on experience has been in data exploration, feature
> engineering, model development, evaluation, inference services and
> deployment. I have also worked with production GenAI services and
> their supporting engineering practices. The areas I have been
> deliberately strengthening are the broader classical-ML platform
> lifecycle: reusable feature pipelines, automated training
> orchestration, model lifecycle management, production monitoring and
> controlled retraining. I have been implementing these as an end-to-end
> workflow so I can discuss both the architecture and the practical
> engineering decisions.

Adapt this wording to the work you have genuinely done. Do not present a
learning-project implementation as enterprise production ownership.

------------------------------------------------------------------------

# 8. Suggested Learning Sequence and Progress Tracker

Work through one module at a time. For each module:

1.  Understand the core concepts.
2.  Discuss the architecture and trade-offs.
3.  Implement the smallest useful version in the project.
4.  Add tests or operational evidence.
5.  Practise explaining it in an interview.
6.  Record what you personally implemented versus what you only studied.

  Module   Topic                                          Status
  -------- ---------------------------------------------- -------------
  1        Production ML Architecture & Lifecycle         Not started
  2        Data and Feature Pipelines                     Not started
  3        Automated Training Pipelines & Orchestration   Not started
  4        Model Registry, Release and Rollback           Not started
  5        Production Monitoring & Observability          Not started
  6        Retraining and Model Lifecycle Automation      Not started
  7        ML Testing, CI/CD and Reliability              Not started
  8        ML System Design, Scale and Cost               Not started

**Recommended order:** Complete Modules 1--6 before spending significant
time on advanced infrastructure. Then cover Modules 7--8 and practise
integrated system-design interviews.

------------------------------------------------------------------------

# 9. What Not to Spend Time On Yet

To stay focused, avoid these distractions until the core gaps are
closed:

-   Relearning basic EDA and standard algorithms in depth.
-   Implementing every orchestration or feature-store product.
-   Adding Kafka or Kubernetes to a small project without a real
    requirement.
-   Building a complex multi-cloud platform.
-   Automating retraining before prediction logging, labels and
    evaluation are reliable.
-   Treating a drift dashboard as a complete monitoring solution.
-   Optimizing infrastructure before defining traffic, latency and
    reliability requirements.

The goal is **engineering depth and sound design judgment**, not the
largest technology stack.

------------------------------------------------------------------------

# 10. Readiness Criteria

You are approaching readiness for Senior/Staff/Principal ML Engineering
interviews when you can do all of the following:

-   Explain a complete production ML architecture from source data to
    model release and feedback.
-   Design a reusable, leakage-safe feature pipeline.
-   Explain training-serving consistency and point-in-time correctness.
-   Design a reproducible, orchestrated training workflow.
-   Track experiments and manage model versions.
-   Define model acceptance, promotion and rollback criteria.
-   Design monitoring for data quality, drift, labelled performance and
    infrastructure.
-   Handle delayed labels and design a safe retraining workflow.
-   Explain CI/CD, testing and common production failure modes.
-   Make reasoned choices about batch/online/streaming, feature stores,
    orchestration and serving infrastructure.
-   Discuss scale, latency, cost, security and operational ownership.
-   Clearly distinguish personal production experience from PoC work and
    architecture knowledge.

## Final principle

The goal is not to become an expert in every MLOps tool. It is to become
an ML engineer who can **design, build, release, monitor and evolve a
reliable ML system**, select tools based on requirements, and explain
the trade-offs clearly.

That is the capability this preparation plan is designed to develop.
