# Introduction

The Transparent Utah ecosystem consists of:
* A web application connected to the master database, where the web app has two faces: 1) a public face ([transparent.utah.gov](https://www.utah.gov/transparency/)), and 2) an administrative face, which is where government officials log in to upload data.
* Three AWS RDS databases, two of which are mirrors ("slaves") of the master database.
  * The master database is located on the West Coast and the slave databases are on the East Coast.
  * One of the slave databases, called "The Auditor's Copy," is devoted to power users in order to prevent large queries from slowing down the master database.
* The following tables:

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
  * **summary
    * a summary table for each archived year of data** (as of December 2018, years 2009-2013)
  * transaction
    * a transaction table for each archived year of data** (as of December 2018, years 2009-2013)
  * transaction_group
  * vendor
  * vendor_summary

The most useful tables to use when analyzing the Transparency data are: batch, entity, summary tables, transaction tables, transaction_group, vendor, and vendor_summary.

Please note:

* Entities may be missing quarterly expense and revenue reports and annual payroll reports. Please contact the Office of the State Auditor for a copy of the most recent report of entities that are missing a quarterly or annual report.
* Some entities in the Transparent Utah database are no longer active, meaning that they are not receiving or spending public monies. Please contact the Office of the State Auditor for a report of active entities.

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

# Batch_Backup Table

### Table Notes

The batch_backup table has the same fields as the batch table, with the following key differences:

* batch_backup contains the meta-data for each archived batch.
* batch_backup contains only the processed files (e.g., invalid and deleted files are not moved to batch_backup).
* Batches with a "DONTDELETE" status in the batch table also appear in the batch_backup table, but with a status of "PROCESSED" (as a reminder, these are the batches that contain data for archived and non-archived fiscal years). 

# Contact Table

### Table Notes

The Contact Table, due to the field containing email addresses, is the only table that causes Utah Interactive privacy concerns. As such, it may be masked.

# Entity Table

### Table Notes

The most useful variables from this table are: id, name, govt_lvl, and fiscal_period.

### Field Notes

* id: The entity's Transparency ID.
  * Example Value: 623
* name: The entity's name.
  * Example Value: West Bountiful
  * Notes: There are a few nonsense entities in the table (e.g., "zz" and "zzz). These are test entities or records associated with a Transparency ID that is waiting to be recycled.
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

* id: The transaction's Transparency ID.
  * Example Value: 292646217
* vendor_code: The vendor ID, as supplied by the entity submitting the data.
  * Example Value: NA
  * Notes: This field is displayed as NA, as it is a value used internally to summarize data.
* posting_date: Per the *State of Utah Transparency File Layout*, the date the transaction was posted to the entity's general ledger (this variable can be tricky to understand, so read the notes below).
  * Example Value: 2014-06-30
  * Notes: 
    * Local government officials have interpreted the definition of posting_date to mean at least two (and perhaps three) different things. See the section below titled "Understanding posting_date."
* gender: The gender of the employee.
  * Example Value: M
  * Notes: This field is only populated for employee compensation (transaction type = 3) data, and is not required if the employee's information is permanently protected. Regardless of whether the employee's information is protected, however, entities tend to not report the gender of the employee.
* amount: The dollar amount of the transaction.
  * Example Value: 3734.40
  * Notes: Revenues and expenditures are represented as positive numbers, excepting instances where the transaction is a correction, reversal, refund, or reduction.
* batch_id: The Transparency ID for the batch the transaction belongs to.
  * Example Value: 20793
* last_mod_date: The date the transaction was most recently modified.
  * Notes: This field is not used, and has not been used for several years—consider it meaningless.
* last_mod_user: The user who most recently modified the transaction.
  * Notes: This field is not used, and has not been used for several years—consider it meaningless.
* fiscal_year: The fiscal year the transaction belongs to.
  * Example Value: 2014
  * Notes: The fiscal_year value does not always match the fiscal year of the posting_date value. This is usually the result of a local government official copying data from a previous batch and failing to update the fiscal_year value.
* entity_trans_id: The transaction ID, as populated from the entity's general ledger system. 
  * Example Value: 3621
  * Notes: 
    * Duplicate entity_trans_id values are valid, due to the nature of how entities and the accounting systems they use report this information. In some instances, this value is the posting_date value as a number (e.g., posting_date 2019-08-01 becomes entity_trans_id 20190801). Thus, this field may not provide much value.
* description: The transaction description, as provided by the entity.
  * Example Value: INTEREST ON LONG-TERM DEBT
* ref_id: An ID supplied by the entity, indicating transactions that are related to each other (e.g., reversals or corrections).
  * Example Value: NA
  * Notes: This field is optional, and therefore usually not populated.
* type: The transaction type.
  * Example Value: 1
  * Notes: 
    + 1 = expenses (note that for entities on accrual accounting, expenses are not the same thing a cash disbursements)
    + 2 = revenue (note that for entities on accrual accounting, revenues are not the same thing a cash receipts)
    + 3 = employee compensation
    + 4 = stimulus expense
    + 5 = stimulus revenue 
    + 6 = budget 
    + 7 = balance sheet
* contract_name: The contract name (required if the transaction is for payment on a contract).
  * Example Value: NA
  * Notes: This field is usually NA.
* contract_number: The contract number (required if the transaction is for payment on a contract).
  * Example Value: 
  * Notes: This field is usually NA.
* org1 - org10: The organization level.
  * Example Value: 1456541
  * Notes: 
    + This field ties to the id column in the Transaction_Group Table, where you will find the name associated with the ID. org1 should be the next level down from the entity, though that is not always how entities report information (e.g., if Beaver County submitted the data, then org1 should be Animal Control. There is a tendency, however, for entities to submit the entity name as org1 and then the next level in the organization hierarchy as org2).
    + org1 and org2 are usually populated; org3 and org4 rarely; org5-org10 are not used.
* cat1-cat7: The category of the transaction, which further defines the transaction type.
  * Example Value: 1172541
  * Notes: 
    + Similar to org1-org10, this field ties to the id column in the Transaction_Group Table.
    + cat1 is often the same information provided by org1 or org2. cat2 contains information that puts the transaction in a category like "Uniforms" or "Equipment - Supplies & Maintenance."
    + cat1 and cat2 are the most useful fields.
* fund1 - fund4: The fund the transaction belongs to.
  * Example Value: 1002551
  * Notes: 
    + Similar to org1-org10, this field ties to the id column in the Transaction_Group Table. The names of the funds generally match the funds shown in the entity's financial statements (e.g., Water Fund).
    + fund1 and fund2 are the only fields used.
* vendor_id: The payee, customer, or vendor's Transparency ID.
  * Example Value: 5762132
  * Notes: 
    + This field ties to the id column in the vendor table.
* hourly_rate: For employee compensation transactions, the employee's hourly rate.
  * Example Value: NA
  * Notes: Usually not provided.
* program1 - program7: For K-12 entities, the Utah State Board of Education program code.
  * Example Value:
  * Notes:
* function1 - function7: For K-12 entities, the Utah State Board of Education function code.
  * Example Value:
  * Notes:
* account_number: For local governments, values from the Utah Office of the State Auditor's [Uniform Chart of Accounts](https://auditor.utah.gov/local-government-2/publications/uniform-chart-of-accounts/); for school districts and charter schools, the Utah State Board of Education's [Chart of Accounts](https://www.schools.utah.gov/financialoperations/reporting?mid=2159&tid=3); for the State of Utah, values from the State of Utah's chart of accounts.
  * Example Value: 500-300901-40010101
  * Notes: 
    * This account code, when populated correctly and consistently by Utah governments, makes analyzing data across entities easier than it would be otherwise.
    * The Utah State Board of Education's (USBE) Chart of Accounts changes each year. Per USBE, however, a majority of the Chart of Account values are comparable across years.
    * As of 2019-11, Higher Education entities do not report values for `account_number`.
    * The following four Interlocal entities use the USBE CoA rather than UCoA (these four entities were set up to support the associated LEAs and the associated LEAs manage the accounting for these entities): Central Utah Educational Services, Northeastern Utah Educational Services, Southeast Educational Service Center, Southwest Educational Developmental Center).
    * Uintah Basin Technical College uses Alio (the accounting software used by many LEAs). As a result, this entity (a Higher Education entity) uses the USBE CoA. 

### Understanding posting_date

As defined in the State of Utah Transparency File Layout (2013-08-28 revision), posting_date is "the date the financial transaction was posted to the entity's general ledger."

Given differences in accounting systems and how people have interpreted the definition of posting_date, however, posting_date is not consistent across all entities. It may be the transaction date, the posting date, or the general ledger date.

As an example, and from the perspective of someone who is not an accountant, I make sense of this situation in the following way:

Say I get my paycheck on the first day of each month, and so I decide to budget my finances on a month-to-month basis. For the month of June 2018, then, my budget period would have been June 1, 2018 to June 30, 2018.

Let's say that I went grocery shopping on June 29, but that I didn't enter the receipt into my budget until July 1. So, the entry I made in my budget was:

| Budget Category | Amount | Transaction Date | Posting Date |
| --------------- | ------ | ---------------- | ------------ |
| Groceries       | $200   | June 29, 2018    | July 1, 2018 |

After entering that information, however, I realized that July 1 is the beginning of a new budget period. I needed to decide, then, whether to use June or July's budget to pay for the groceries. I decided to use June's budget, and therefore needed a way to remind my future self of the decision I made. Because the purpose of this information is to only remind me which budget period I decided to use to pay for groceries, I decided to use the last day of the budget period. Seeing a date of June 30, 2018, therefore, would remind me that I paid for those groceries with June's budget. I decided to call this date the General Ledger Date.

So, the completed entry I made in my budget was:

| Budget Category | Amount | Transaction Date | Posting Date | General Ledger Date |
| --------------- | ------ | ---------------- | ------------ | ------------------- |
| Groceries       | $200   | June 29, 2018    | July 1, 2018 | June 30, 2018       |

Looking back at that budget entry, I'm able to narrate what happened: I spent $200 on groceries on June 29, 2018 and I paid for those groceries using money from my June 2018 budget, though I didn't record the transaction until July 1, 2018.

As mentioned earlier, the problem with the Transparency posting_date field is that it isn't always the posting date—it may be the transaction date or general ledger date. Therefore, you must be careful in your conclusions when analyzing the data for financial trends for periods smaller than a fiscal year. Unless you have information about what the entity submitted for the posting_date field, for the time period you are analyzing, you should **start with the assumption that the granularity of the Transparency data is annual**.

# Transaction_Group Table

### Table Notes

This table contains the IDs and associated names for the org, cat, fund, program, and function codes provided in the Transaction Tables.

Each unique record gets an ID, including when an entity changes the name of the org, cat, fund, program, or function even slightly (i.e., adding an extra space).

### Field Notes

* id: The org, cat, fund, program, or function Transparency ID.
  * Example Value: 1494413
* name: The name of the org, cat, fund, program, or function.
  * Example Value: Community Education
  * Notes: 
* parent_id: For org2 and lower, cat2 and lower, fund 2, program 2 and lower, and function2 and lower, the id of the classification one level above (e.g., an entity's org2's parent ID would be the ID of org1).
  * Example Value: 1111447
* type: The name of the classification.
  * Example Value: category.

# Vendor

### Table Notes

Though the name of this table is "Vendor," it contains the name of anyone who is a payee, customer, or vendor for a transaction. This table contains all vendors, payees, and customers reported to Transparency, including those that belong to batches that have been deleted. This means that some of the vendors listed in this table are not tied to any transactions in the Transactions Tables. The Vendor_Summary Table contains the data for vendors that have not been deleted, so use Vendor_Summary to filter the data in Vendor.

The name and gender of anyone whose information is private, protected, or controlled are reported as "Not Provided." Entities have the option (as of 2019-12-10) to upload the name of a vendor and indicate the vendor is protected (the Protection Indicator field in the Transparency File Layout). In this instance the load job operated by Utah Interactive will replace the vendor name with "Not Provided" and not import the protected name.

Entities are required to upload the vendor name and the entity vendor ID for payroll transactions, but the entity vendor ID is not required for revenue and expense transactions. Utah Interactive's load job requires the vendor name and the entity vendor ID to match a pre-existing vendor name and entity vendor ID in order to consider the vendor the same. Thus, a vendor may appear as multiple vendors in the database, or two vendors may appear as one vendor. Counting the number of records in the Vendor Table does not correspond to the number of actual vendors.

### Field Notes

* id: The vendor, payee, or customer's Transparency ID.
  * Example Value: 1136592
* name: The name of the vendor, payee, or customer.
  * Example Value: Centracom Interactive
  * Sometime in 2015, the Division of Finance directed all entities to stop reporting all vendors associated with revenue transactions. Instead, entities use "Not Applicable" or "Not Provided."
* entity_id: The entity's Transparency ID.
  * Example Value: 427

# Vendor_Summary Table

### Table Notes

This table is updated as frequently as a new batch is processed.

### Field Notes

* entity_id: The entity's Transparency ID.
  * Example Value: 427
* type: The transaction type.
  * Example Value: 2
* fiscal_year: The fiscal year the data is summarized for.
  * Example Value: 2018
* total: The total dollar amount paid to or received from the vendor, payee, or customer.
  * Example Value: 50942.12
* vendor_id: The vendor's Transparency ID.
  * Example Value: 1920903
* count: The number of records that make up the summary record.
  * Example Value: 8
* id: The vendor_summary record's Transparency ID.
  * Example Value: 92352122