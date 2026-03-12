Sprint 0: setup

create one Google Cloud project

use one region only

keep one BigQuery dataset family: raw, curated, features, ml

use on-demand BigQuery pricing, not reservations

set cost alerts immediately

BigQuery’s cost-control guidance specifically recommends estimating usage and using cost controls; on-demand is the right fit for a tiny, irregular portfolio workload.

Sprint 1: synthetic raw data

Generate these raw tables locally and load them to BigQuery:

raw_customer

raw_product

raw_order

raw_web_event

raw_campaign_event

Target size:

25k–50k customers

100k–300k orders/events total

That is enough to look real but still stay well under the free tier if you partition and query carefully. BigQuery’s free tier is 10 GiB storage and 1 TiB query processing per month.

Sprint 2: curated warehouse

Create:

dim_customer

dim_product

fact_order

fact_web_session

fact_campaign_response

Use partitioning and clustering conservatively so your scans stay small. BigQuery’s docs emphasize cost is driven mainly by compute for query processing and storage, so keeping scans small matters.

Sprint 3: features + labels

Build:

features.feat_customer_30d

features.feat_customer_90d

features.label_purchase_30d

Example features:

orders in last 30 days

avg order value

product views in last 7 days

campaign clicks in last 30 days

days since last purchase

Sprint 4: first model

Train one cheap baseline model in BigQuery ML:

logistic regression first

boosted tree second, only if needed

This is the right MVP because it is simple, fast, SQL-native, and portfolio-friendly. BigQuery ML’s docs specifically support logistic regression and boosted tree classification models.

Sprint 5: scoring + reporting

Create:

ml.score_purchase_propensity_daily

decile analysis

top customer segments by score

conversion simulation

At this point, you already have a complete portfolio project.

Cheapest optional production-style upgrade

If you want a “real-time architecture” slide without paying much, do this instead of deploying everything:

keep the real system batch-only

add a diagram showing future evolution to Vertex AI Feature Store + Bigtable

optionally deploy a short-lived demo endpoint once, capture screenshots, then undeploy it

If you need a lightweight API later, prefer Cloud Run over a VM because Cloud Run charges only for the resources used and applies a free tier.

Decision

So the starting architecture is:

Start now with:
BigQuery + BigQuery ML + optional Dataform

Delay until later:
Vertex AI endpoints, Bigtable, real-time serving

That is the cheapest path that still looks strong in interviews.

First thing I want you to build

Create these four datasets:

raw

curated

features

ml

Then generate and load the first three tables:

raw_customer

raw_order

raw_web_event