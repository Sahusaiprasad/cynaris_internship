Data Quality Scorecard — Sales Orders
Dataset Overview
Dataset: sales.csv
Records: 10
Columns: 6
Consumer: BI dashboard
DAMA Data Quality Assessment
Dimension	Assessment	Recommendation
Completeness	Tested required IDs and emails for missing values	Reject records with missing required fields
Accuracy	Tested age range 18–100 and non-negative amounts	Investigate invalid values
Consistency	Basic date validity checked; cross-table consistency not tested	Add cross-table and date relationship checks
Timeliness	SLA set to 2 hours; actual arrival time not measured	Record ingestion timestamps
Uniqueness	Duplicate order IDs tested	Enforce unique order IDs
Validity	Email format and age range tested	Validate all fields against schema rules
Intentional Error Test
Three errors were introduced into sales_with_errors.csv:

Missing customer_id
Duplicate order_id
Age value of 150
These errors should fail their corresponding validation checks.

PII Classification
customer_email: Confidential PII; mask before dashboard display.
customer_id: Internal identifier; restrict access where appropriate.
Improvement Recommendations
Run automated validation before dashboard refresh.
Alert the data owner when checks fail.
Mask customer emails in reporting outputs.
Measure freshness using actual ingestion timestamps.
Retain validation results for audit purposes.
Note: Confirm the final results from gx_validation.py before claiming all tests passed.
