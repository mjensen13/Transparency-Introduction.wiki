# Introduction

As of July 2018, the Transparency data is stored in an Amazon Aurora MySQL database, which contains the following tables (note that access to certain tables is restricted due to privacy and security concerns, which means you may not see all of the tables listed below):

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
* a transaction table for each archived year of data (as of December 208, years 2009-2013)
* transaction_group
* vendor
* vendor_summary

The most useful tables to use when analyzing the Transparency data are: batch, entity, summary tables, transaction tables, transaction_group, vendor, and vendor_summary.

# Batch Table



# Entity Table

# Summary Tables

# Transaction Tables

## Variable Descriptions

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

# Transaction_Group Table

# Vendor

# Vendor_Summary Table

Table Comments:

* Vendor_Summary is updated as frequently as a new batch is processed.

## Variable Descriptions

