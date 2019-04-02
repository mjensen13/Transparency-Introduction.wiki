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

# Batch Table

### Table Notes

batch contains meta-data on each non-archived file ("batch") uploaded to Transparency.
* Uploaded files are processed on weekdays, starting at 5 p.m.
* Files are usually processed within 24 hours, but may take a week or more when the number or size of files waiting to be processed is large.

### Field Notes:

* id: The batch's Transparency id.
  * Example Value: 375
  * Notes: Tie to transaction and transaction_* tables.
* file_record_count: The number of records in the file.
  * Example Value: 1000
  * Notes: The file_record_count value is calculated while the batch is processed. If the file_record_count value does not match the user_record_count value, the batch is rejected and assigned the INVALID batch status.
* file_total_amount: The total dollar amount of all records in the file.
  * Example Value: 3.093401e+09
  * Notes: The file_total_amount value is calculated while the batch is processed. If the file_total_amount value does not match the user_total_amount value, the batch is rejected and assigned the INVALID batch status.
* upload_file: The name of the uploaded file, as assigned by the person who uploaded it. 
  * Example Value: TRN09001.txt
  * Notes: There is no standard for how uploaded files should be named.
* fiscal_period_updated: The fiscal year the file contains records for.
  * Example Value:
  * Notes: Not a useful field, as there are often `NA` values.
* begin_txn_date: The earliest posting date of the transactions contained in the file.
  * Example Value: 2009-06-30
* end_txn_date: The most recent posting date of the transactions contained in the file.
  * Example Value: 2010-02-28
* entity_id: The entity's Transparency ID.
  * Example Value: 623
* user_record_count: The total number of records in the batch, as inputted by the person uploading the batch.
  * Example Value: 1644
  * Notes: This value is used as a quality check on the data in the batch. If the user_record_count value does not match the file_record_count value, the batch is rejected and assigned the INVALID batch status.
* user_total_amount: The total amount represented by the transactions in the batch, as inputted by the person uploading the batch.
  * Example Value: 3057280.6
  * Notes: This value is used as a quality check on the data in the batch. If the user_total_amount value does not match the file_total_amount value, the batch is rejected and assigned the INVALID batch status.
* upload_username: The username of the person uploading the batch to Transparency.
  * Example Value: jeremy3walker
* upload_date: The date the batch was uploaded to Transparency.
  * Example Value: 2012-04-13 15:57:01
* processed_date: The date the batch was most-recently processed.
  * Example Value: 2013-08-26 15:02:28
  * Notes: A batch may be processed more than once, such as when a local government official requests the batch be deleted. This means that a batch's processed date may not make sense when viewed together with the batch's upload date, as the processed date could be a date several years after the batch was uploaded. 
* status: The batch's status. Possible status options are:
  * DELETED: Batch has been deleted (usually at the entity's request due to errors in the data or the need to replace it with year-end corrected data).
  + DONTDELETE: Similar to PROCESSED, though DONTDELETE indicates the batch contains multiple years of data, across archived and non-archived years (e.g., some data is in transaction_2009 and some is in transaction_2010).
  + INVALID: When a user uploads a batch, the user is required to enter the total record count and total amount of the batch. If the user_record_count and user_total_amount fields don't match the file_record_count and file_total_amount fields after the batch has processed, the batch is assigned this status and rejected.
  + PROCESSED: The batch has been processed successfully.
  + PROCESSING: The batch is currently being processed.
  + RESUM: Indicates that an entity's data totals must be recalculated due to a deleted batch. Recalculation happens twice per month (this means that the totals displayed on the website may temporarily not match the totals from the Transaction Tables).
  + UPLOADED: The batch is waiting to be processed. Batches are usually processed within 24 hours, but a backlog of uploaded batches may delay processing for up to a week or more. 
status_message: An explanation for the assigned batch status.
  + Example Value: Found invalid rows
  + Notes: This field is usually `NA`, but if there is a message it is usually tied to an INVALID batch status.

# Entity Table

### Table Notes

The most useful variables from this table are: id, name, govt_lvl, and fiscal_period.

### Field Notes

* id: The entity's Transparency ID.
  * Example Value: 623
* name: The entity's name.
  * Example Value: West Bountiful
* govt_lvl: The entity government type. Possible types are:
  + CITY: Cities and towns
  + COUNTY
  + HIGHER EDUCATION
  + INTERLOCAL
  + K12 EDUCATION
  + LOCAL DISTRICTS
  + SERVICE DISTRICTS
  + STATE
  + INDEPENDENT
  + HOUSING AUTHORITIES
* fiscal_period: The month the entity's fiscal year begins.
  * Example Value: 07
  * Notes: Most governments start their fiscal year on January 1 or July 1.
* payroll_period: The month the entity's payroll fiscal year begins.
  * Example Value: 09
  * Notes: Most governments have the same fiscal year and payroll fiscal year.
* primary_website: The entity's primary website.
  * Example Value: http://www.cachecounty.org
* purchasing_website: The entity's purchasing website.
  * Example Value: https://provo.edu/business-and-finance/
  * Notes: This field is usually not populated.
* primary_contact_id:
  * Example Value: 
  * Notes: 
* technical_contact_id:
  * Example Value: 
  * Notes: 
* functional_contact_id:
  * Example Value: 
  * Notes: 
* content: A description of the entity's purpose.
  * Example Value: Daggett School District creates a learning environment where every student masters the skills and knowledge necessary for meaningful participation in the changing world.
  * Notes: Generally, this field is not populated with meaningful information.

# Summary Tables

### Table Notes

The Summary Tables are not for summarizing entity information by fiscal year. Rather, these tables are for summarizing the data by fiscal year AND by organization (org), category (cat), fund, program, and function. The reason the Summary Tables should not be used to get by-year summaries is that each transaction can be assigned multiple classifications (e.g., org1, org2, cat1, cat2, and fund1). In such a situation, the transaction will appear as many times as it has a unique classification, thus inflating the by-year totals for that entity.

### Field Notes

* id: The summary record's Transparency ID.
  * Example Value: 20504096
* entity_id: 623
  * Example Value: West Bountiful
* trx_type: The transaction type.
  * Example Value: 2
  * Notes: Valid transaction types are: 1 (expense), 2 (revenue), 3 (employee compensation), 7 (balance sheet).
* fiscal_year: The fiscal year of the summary record.
  * Example Value: 2014
* total: The total amount of the summary record.
  * Example Value: 5533400.14
* count: The number of records summarized into the summary record.
  * Example Value: 77
  * Notes: 
* trx_group_id: The transaction group Transparency ID.
  * Example Value: 1460021
  * Notes: Ties to the transaction_group table.

# Transaction Tables

### Table Notes


### Field Notes

* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 
* 
  * Example Value: 
  * Notes: 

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

### Table Notes

### Field Notes

# Vendor

### Table Notes

### Field Notes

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

### Table Notes

### Field Notes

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


* 
  * Example Value: 
  * Notes: 
