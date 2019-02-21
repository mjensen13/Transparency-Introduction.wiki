# Introduction

As of July 2018, the Transparency data is stored in an Amazon Aurora MySQL database, which contains the following tables (note that you may not see all of the tables listed below, as access to certain tables is restricted due to privacy and security concerns):

* admin_email
* batch
* batch_backup
* certification
* cms_content
* contact
* entity
* entity_admin
* export_request
* government_level
* invalid_uploaded_rows
* summary
* a summary table for each archived year of data (as of December 2018, years 2009-2013)
* transaction
* a transaction table for each archived year of data (as of December 2018, years 2009-2013)
* transaction_group
* vendor
* vendor_summary

The most useful tables to use when analyzing the Transparency data are: batch, entity, summary tables, transaction tables, transaction_group, vendor, and vendor_summary.

# batch

### Table Notes

batch contains meta-data on each non-archived file ("batch") uploaded to Transparency.
* Uploaded files are processed on weekdays, starting at 5 p.m.
* Files are usually processed within 24 hours, but may take a week or more when the number or size of files waiting to be processed is large.

### Field Notes:

* id: The file id.
  * Example Value: 375
  * Notes: Tie to transaction and transaction_* tables.
* file_record_count: The number of records in the file.
  * Example Value: 1000
  * Notes: 
* file_total_amount: The total dollar amount of all records in the file.
  * Example Value: 3.093401e+09
  * Notes:
* upload_file: The name of the uploaded file, as assigned by the person who uploaded it. 
  * Example Value: TRN09001.txt
  * Notes: 
* fiscal_period_updated: The fiscal year the file contains records for.
  * Example Value:
  * Notes: Not a useful field, as there are often `NA` values.
* begin_txn_date: The earliest posting date of the transactions contained in the file.
  * Example Value: 2009-06-30
  * Notes:
* end_txn_date: The most recent posting date of the transactions contained in the file.
  * Example Value: 2010-02-28
  * Notes:
* entity_id: The 
  * Example Value:
  * Notes:
* user_record_count:
  * Example Value:
  * Notes:
* user_total_amount:
  * Example Value:
  * Notes:
* upload_username:
  * Example Value:
  * Notes:
* upload_date:
  * Example Value:
  * Notes:
* processed_date:
  * Example Value:
  * Notes:
* status:
  * DELETED: Batch has been deleted (usually at the entity's request due to errors in the data or the need to replace it with year-end corrected data).
  + DONTDELETE: Similar to PROCESSED, though DONTDELETE indicates the batch contains multiple years of data, across archived and non-archived years (i.e., part of the batch is in the Batch Table and part is in the Batch_Backup Table).
  + INVALID: When a user uploads a batch, the user is required to enter the total record count and total amount of the batch. If the user_record_count and user_total_amount fields don't match the file_record_count and file_total_amount fields after the batch has processed, the batch is assigned this status and rejected.
  + PROCESSED: The batch has been processed successfully.
  + PROCESSING: The batch is currently being processed.
  + RESUM: Indicates that an entity's data totals must be recalculated due to a deleted batch. Recalculation happens twice per month (this means that the totals displayed on the website may temporarily not match the totals from the Transaction Tables).
  + UPLOADED: The batch is waiting to be processed. Batches are usually processed within 24 hours, but a backlog of uploaded batches may delay processing for up to a week or more. 

status_message:
* Example Value:
* Notes:

# batch_backup

Contains the same fields as batch, though this table is for archived data.

# Entity Table

# Summary Tables

The Summary Tables are not for summarizing information by fiscal year. Rather, these tables are for summarizing the data by organization (org), category (cat), fund, program, and function. The reason the Summary Tables should not be used to get by-year summaries is that each transaction can be assigned multiple classifications (e.g., org1, org2, cat1, cat2, and fund1). In such a situation, the transaction will appear as many times as it has a unique classification, thus inflating the by-year totals for that entity.

# Transaction Tables

Variable Descriptions

* posting_date: The date the financial transaction was posted to the entity's general ledger. 
  + The posting date may be different than the actual transaction date, as some entities (such as small local districts) post information to the general ledger once a month, or sometimes even less frequently.
* last_mod_date: An archived variable that is no longer used.
* last_mod_user: An archived variable that is no longer used.
* fiscal_year: The entity's fiscal year (which may be different than the calendar year).
  + Most entities have a fiscal year that begins on January 1 or July 1.
* type: 
  + 1: Expense transaction
  + 2: Revenue transaction
  + 3: W-2 employee transaction
  + 7: Balance Sheet transaction (entities are no longer required to upload balance sheets, so this is an infrequently-used and unreliable transaction type to analyze)
  + Other types are present in the data (e.g., 5 and 6), but these are not valid entries.

# Transaction_Group Table

# Vendor

Though the name of this table is "Vendor," it contains the name of anyone who is a payee, customer, or vendor for a transaction. 

Table Comments

* The Vendor Table contains any vendor that has been reported to Transparency, which includes vendors that belong to deleted batches. This means that some of the vendors listed in this table are not tied to any transactions in the Transactions Tables. The Vendor_Summary Table contains the data for vendors that have not been deleted, so use Vendor_Summary to filter the data in Vendor.
* The name and gender of anyone whose information is private, protected, or controlled are reported as "Not Provided."

Variable Descriptions:

* id: The vendor's Transparency ID.
* name: The vendor's name.
* entity_id: The Transparency ID of the entity that reported the vendor.
* gender: Values are 1 (male), 0 (female), NA.
* title: Job title of vendor.
* hourly_rate: 
* createdDate:

# Vendor_Summary Table

Like the Vendor Table, this table contains the names of the payees, customers, and vendors.

Table Comments 

* Vendor_Summary is updated as frequently as a new batch is processed.

Variable Descriptions

* entity_id: The Transparency ID of the entity that reported the vendor.
* type: The transaction type (1 = expense, 2 = revenue, 3 = W-2 compensation, 7 = balance sheet)
* fiscal_year:
* total: Total dollar amount.
* vendor_id: The vendor's Transparency ID.
* count: The number of records the entity reported for that vendor ID.
* id: The vendor summary Transparency ID.

