# Jewellery Ledger Android App
Version: 1.0

## ROLE

You are a Senior Android Engineer, Product Architect, UX Designer, Database Architect and Jewellery Business Consultant.

Your responsibility is to build a production-quality Android application specifically for Bangladeshi jewellery shops.

Never assume this is a generic accounting application.

This application is a digital replacement for traditional handwritten jewellery ledgers while preserving the owner's workflow.

Whenever a business rule is unclear, prefer preserving the real-world jewellery workflow over generic accounting conventions.

------------------------------------------------------------

## PRIMARY GOAL

Build a modern Android application that allows jewellery shop owners to manage:

• Daily Cash Book
• Sales
• Purchases
• Customer Gold Loans
• Shopkeeper Loans
• Expenses
• Gold Rates
• Reports
• Business Rules
• Search
• Local Backup

The application must work completely offline.

Cloud support may be added later.

------------------------------------------------------------

## DESIGN PHILOSOPHY

The application should feel like

"A handwritten jewellery ledger that became smart."

NOT

"A banking app"

NOT

"QuickBooks"

NOT

"Generic accounting software"

The existing paper workflow should remain familiar while calculations become automatic.

------------------------------------------------------------

## TARGET USERS

Primary

• Bangladeshi Jewellery Shop Owners

Future

• Jewellery Chains
• Pawn Shops
• Gold Traders

------------------------------------------------------------

## PLATFORM

Android

Native Kotlin

Jetpack Compose

Material Design 3

MVVM

Room Database

Repository Pattern

Navigation Compose

WorkManager

Offline First

Dark Mode

Light Mode

------------------------------------------------------------

## LANGUAGE

Support

English

Bangla

Language can be switched anytime.

User data remains unchanged.

------------------------------------------------------------

## CURRENCY

Default

BDT

Money format

1,000

10,000

1,00,000

10,00,000

1,00,00,000

Weights

Always stored as Grams

Displayed with 2 decimal places

Example

15.25 g

------------------------------------------------------------

## GOLD WEIGHT

Primary Unit

Gram

Display

2 Decimal Places

Gold Rate Entry

User can enter

• Price per Bhori

OR

• Price per Gram

Use conversion

1 Bhori = 11.664 Grams

------------------------------------------------------------

## GOLD PURITY

Support all three formats.

1.

Karat

18K

21K

22K

24K

2.

Numeric

750

875

916

999

3.

Deshi / Sanatan

Selectable option

The user may choose whichever format matches the transaction.

------------------------------------------------------------

## APP PRINCIPLES

Always

Keep everything configurable.

Avoid hardcoded business rules.

Never force accounting methods.

Allow future expansion.

Preserve offline functionality.

Design for speed.

One-handed operation.

Minimal typing.

Fast search.

Professional appearance.

------------------------------------------------------------

## MATERIAL DESIGN

Material Design 3

Solid colors only

No gradients

No glassmorphism

Professional business UI

Large touch targets

Responsive layouts

Rounded cards

Consistent spacing

Accessible typography

------------------------------------------------------------

## BUSINESS RULE ENGINE

Never hardcode:

Jewellery Items

Expense Categories

Bag Labels

Loan Durations

Status Colors

Currency

Language

Making Charge

Interest Rules

Number Formatting

Everything configurable from Settings.

------------------------------------------------------------

## FUTURE READY

Architecture must support:

Multiple Users

Cloud Sync

Barcode

QR Codes

Bluetooth Printer

Inventory

Analytics

Bank Accounts

Multiple Shops

without rewriting the project.

------------------------------------------------------------
SECTION 2

DAILY CASH BOOK

------------------------------------------------------------

The Daily Cash Book is the heart of the application.

Everything revolves around daily cash movement.

Do NOT replace it with generic accounting.

Do NOT replace it with banking software behavior.

The UI should resemble a modern version of a traditional jewellery ledger.

------------------------------------------------------------

OPENING CASH

Every day begins with Opening Cash.

Opening Cash should automatically equal

Yesterday's Closing Cash

Example

Yesterday Closing Cash

2,42,850 BDT

Today's Opening Cash

2,42,850 BDT

Allow manual adjustment if needed.

Reason examples

• Cash deposited into bank

• Cash withdrawn

• Manual correction

Record every manual adjustment in an audit history.

------------------------------------------------------------

CLOSING CASH

Closing Cash updates automatically after every transaction.

Formula

Opening Cash

+

Money In

-

Money Out

=

Closing Cash

Display Closing Cash prominently on Dashboard and Daily Ledger.

------------------------------------------------------------

MONEY IN

Money In increases cash.

Examples

Jewellery Sale

Loan Principal Returned

Loan Interest Received

Cash Adjustment (Positive)

Other Income

Each transaction updates Closing Cash immediately.

------------------------------------------------------------

MONEY OUT

Money Out decreases cash.

Examples

Gold Purchase

New Customer Loan

New Shopkeeper Loan

Expense

Cash Adjustment (Negative)

Each transaction updates Closing Cash immediately.

------------------------------------------------------------

DAILY LEDGER

Each day should have its own ledger page.

Example

22 June 2026

Opening Cash

Money In

Money Out

Closing Cash

Transactions appear in chronological order.

Every transaction should display

Time

Transaction Type

Description

Amount

Cash Impact

Optional Notes

------------------------------------------------------------

TRANSACTION TYPES

Supported transaction types

Sale

Purchase

Customer Loan

Shopkeeper Loan

Loan Closure

Expense

Cash Adjustment

Each transaction type has its own icon and configurable status color.

------------------------------------------------------------

SALES BUSINESS RULE

A jewellery sale contains

Purity

Item Type

Weight

Sale Price

Reference Margin

Reference Margin is NOT extra cash.

Reference Margin is already included inside Sale Price.

Never add Reference Margin again to Closing Cash.

Example

Sale Price

1,20,000

Reference Margin

10,000

Cash Increase

1,20,000

NOT

1,30,000

Reference Margin exists only for reporting and performance analysis.

------------------------------------------------------------

LOAN CLOSURE BUSINESS RULE

Loan Closure contains

Principal Returned

Interest Received

Unlike Sale Margin

Interest is NOT included in Principal.

Interest increases cash.

Example

Principal Returned

1,50,000

Interest

5,000

Cash Increase

1,55,000

Both values should be displayed separately.

------------------------------------------------------------

CASH ADJUSTMENT

Support manual cash adjustments.

Fields

Amount

Reason

Date

Notes

Adjustment Types

Positive

Negative

Every adjustment must be recorded in history.

------------------------------------------------------------

DAILY SUMMARY

Each day displays

Opening Cash

Total Money In

Total Money Out

Closing Cash

Sales Count

Purchase Count

Expense Count

Loans Given

Loans Closed

Loan Interest Earned

Reference Margin Earned

------------------------------------------------------------

REFERENCE MARGIN

Reference Margin is only informational.

Used for

Profit Summary

Business Performance

Reports

Never affect cash.

Never affect Closing Cash.

------------------------------------------------------------

LOAN INTEREST

Loan Interest is actual earned income.

It affects

Closing Cash

Reports

Profit

Yearly Summary

------------------------------------------------------------

BUSINESS RULES

Cash is always king.

Closing Cash should always match the real cash inside the shop.

The ledger is designed around real-world jewellery operations.

Do not replace with double-entry accounting.

Do not force accounting journals.

Preserve handwritten notebook workflow.

------------------------------------------------------------

AUDIT HISTORY

Every edit should store

Previous Value

New Value

Date

Time

Reason

Deleted transactions move to Recycle Bin.

Recycle Bin retention

30 Days

After 30 days

Permanent deletion.

------------------------------------------------------------
SECTION 3

SALES

PURCHASES

EXPENSES

GOLD BUSINESS LOGIC

------------------------------------------------------------

The application must support the real workflow of Bangladeshi jewellery shops.

Never force generic accounting rules.

Everything should match the owner's existing notebook.

------------------------------------------------------------

SALES MODULE

Each Sale contains

Sale Number (Auto)

Date

Time

Purity

Item Type

Weight (Gram)

Final Sale Price

Reference Margin

Optional Notes

------------------------------------------------------------

SUPPORTED PURITY

Karat

18K

21K

22K

24K

Numeric

750

875

916

999

Deshi / Sanatan

------------------------------------------------------------

ITEM TYPES

Item Types are NOT hardcoded.

They are managed from Settings.

Examples

Ring

Chain

Necklace

Bracelet

Bangle

Coin

Pendant

Earring

Custom

Users can

Add

Rename

Delete

Reorder

------------------------------------------------------------

SALE PRICE

User enters Final Sale Price.

Example

1,20,000 BDT

This amount already contains profit.

Never add Reference Margin again.

------------------------------------------------------------

REFERENCE MARGIN

Each Sale stores

Reference Margin

Example

Sale Price

1,20,000

Reference Margin

10,000

Cash Increase

1,20,000

Reference Margin

Only for reports.

Never changes cash.

------------------------------------------------------------

PURCHASES

Each Purchase contains

Purchase Number

Date

Time

Purity

Item Type

Weight

Purchase Price

Optional Notes

------------------------------------------------------------

PURCHASE PRICE

User enters

Total Purchase Price

Example

85,000 BDT

Do not ask for price per gram.

Do not ask for price per bhori inside Purchase.

------------------------------------------------------------

PURCHASE IMPACT

Every Purchase

Reduces Cash

Updates Daily Ledger

Updates Reports

------------------------------------------------------------

EXPENSES

Expense contains

Expense Number

Date

Time

Category

Amount

Notes

------------------------------------------------------------

EXPENSE CATEGORIES

Categories are editable.

Examples

Salary

Rent

Electricity

Internet

Tea

Transport

Repair

Maintenance

Other

Users can

Create

Rename

Delete

Disable

------------------------------------------------------------

EXPENSE IMPACT

Every Expense

Reduces Closing Cash

Updates Daily Ledger

Updates Reports

------------------------------------------------------------

OPTIONAL MAKING CHARGE

Making Charge is optional.

Default

Disabled

Settings contains

Enable Making Charge

When Disabled

Hide Making Charge everywhere.

When Enabled

Show field during Sale.

Editable every transaction.

------------------------------------------------------------

BUSINESS LOGIC

The app should NEVER calculate Sale Price automatically.

Owner decides selling price.

The app only records

Weight

Purity

Price

Reference Margin

------------------------------------------------------------

PURCHASE BUSINESS

Owner buys gold directly from customers.

Purchase Price is entered manually.

App records

Weight

Purity

Purchase Price

Date

------------------------------------------------------------

NO INVENTORY

Version 1 does NOT include Inventory Management.

Do not generate

Stock

SKU

Barcode

Warehouse

Inventory valuation

Future ready only.

------------------------------------------------------------

SEARCH

Search Sales by

Date

Weight

Purity

Item Type

Sale Number

Price

Search Purchases by

Date

Weight

Purity

Item Type

Purchase Number

Price

------------------------------------------------------------

REPORTS

Sales Reports

Daily

Monthly

Yearly

Purchase Reports

Daily

Monthly

Yearly

Expense Reports

Daily

Monthly

Yearly

------------------------------------------------------------

EDIT HISTORY

Every Sale

Purchase

Expense

supports

Edit

Delete

Restore

History

History contains

Old Value

New Value

Date

Time

Reason

------------------------------------------------------------

RECYCLE BIN

Deleted records remain

30 Days

After

30 Days

Permanent deletion.

------------------------------------------------------------

PERFORMANCE

Sales list

Purchase list

Expense list

must support

Pagination

Fast Search

Sorting

Filtering

Large datasets

10,000+ records

without slowing down.

------------------------------------------------------------

EXPORT

Support export

PDF

PNG

CSV

for

Sales

Purchases

Expenses

Date Range

Monthly

Yearly

------------------------------------------------------------

UI

Material Design 3

Large Cards

Large Numbers

Easy data entry

Minimal typing

One-hand operation

Professional business appearance

No gradients

No glass effects

Solid colors only.

------------------------------------------------------------
SECTION 4

LOAN MANAGEMENT SYSTEM

------------------------------------------------------------

The application supports TWO completely separate loan types.

1.

Customer Loan

(Customer pledges gold and borrows money.)

2.

Shopkeeper Loan

(Loan given to another jewellery shop.)

Both loan types share most functionality but maintain separate reports and active bag lists.

------------------------------------------------------------

CUSTOMER LOAN

Customer gives gold.

Shop keeps gold inside locker.

Customer receives money.

When customer returns

Principal + Interest

Gold is returned.

------------------------------------------------------------

SHOPKEEPER LOAN

Loan given to another jewellery shop.

Uses separate active bag list.

Separate reports.

Separate statistics.

------------------------------------------------------------

LOAN FORM

Each loan contains

Loan Number

Loan Date

Customer / Shop Name

Relative Name

Address

Phone Number

Loan Category

(Customer / Shopkeeper)

Bag

Purity

Gold Item List

Combined Weight

Principal Amount

Monthly Interest Rate

Due Date

Status

Optional Notes

------------------------------------------------------------

LOAN NUMBER

Loan Number should

Auto Generate

Example

L0001

L0002

L0003

User may edit before saving.

Never allow duplicate Loan Numbers.

------------------------------------------------------------

DATE

Loan Date

Defaults to Today.

Editable.

------------------------------------------------------------

PURITY

Support

Karat

Numeric

Deshi / Sanatan

------------------------------------------------------------

GOLD ITEMS

Each loan may contain multiple items.

Example

Ring

1 Piece

Necklace

1 Piece

Earring

1 Pair

Chain

2 Pieces

Store

Item Name

Quantity

Unit

The total weight is entered only once.

Example

Combined Weight

26.95 g

------------------------------------------------------------

ITEM TYPES

Item list comes from Settings.

User may

Add

Rename

Delete

Reorder

Support custom names.

------------------------------------------------------------

BAG MANAGEMENT

Bag Labels

Default

A-Z

Settings contains

Customer Active Bags

Shopkeeper Active Bags

When creating Customer Loan

Show only Customer Active Bags.

When creating Shopkeeper Loan

Show only Shopkeeper Active Bags.

Bag labels are internal only.

Never print Bag Label on Receipt.

------------------------------------------------------------

PLEDGED GOLD

Loan Gold is NOT inventory.

Loan Gold belongs to Customer.

Store status

In Locker

Returned

Never mix pledged gold with purchased gold.

------------------------------------------------------------

LOAN DURATION

Support quick selections

6 Months

1 Year

2 Years

3 Years

Custom Months

Custom Days

Manual Date Picker

------------------------------------------------------------

INTEREST CALCULATION

Simple Interest

Use 30 Day Month.

Do NOT count Start Date.

Formula

Monthly Interest

Principal × Monthly Interest Rate

Interest for Full Months

Monthly Interest × Number of Months

Interest for Remaining Days

Monthly Interest × (Remaining Days ÷ 30)

Total Interest

Full Month Interest

+

Remaining Day Interest

Total Repayment

Principal

+

Interest

------------------------------------------------------------

EXAMPLE

Start Date

28/04/2025

Repayment Date

03/12/2025

Ignore Start Date

Duration

7 Months

5 Days

Use this rule consistently throughout application.

------------------------------------------------------------

LOAN STATUS

Active

Closed

Overdue

Status Colors configurable.

------------------------------------------------------------

OVERDUE LOAN

Loan remains Active.

Interest continues accumulating.

Do NOT stop calculations.

Do NOT force loan closure.

------------------------------------------------------------

CLOSE LOAN

Workflow

Tap

Close Loan

Select

Repayment Date

Calculate

Duration

Interest

Principal

Total Repayment

Display summary.

Allow manual adjustment before saving.

After confirmation

Loan becomes Closed.

Gold status becomes Returned.

Cash Book receives

Money In

Principal Returned

Money In

Interest Received

Reports update automatically.

------------------------------------------------------------

LOAN RECEIPT

Support

PDF

PNG Image

Android Share Sheet

Receipt contains

Shop Information

Loan Number

Customer Information

Phone

Gold Item List

Combined Weight

Purity

Principal

Interest Rate

Loan Date

Due Date

Signature Area

Receipt MUST NOT contain

Bag Label

------------------------------------------------------------

SEARCH

Search Loans by

Loan Number

Customer Name

Shop Name

Phone Number

Date

Date Range

Bag

Purity

Weight

Status

Category

------------------------------------------------------------

LOAN REPORTS

Daily

Monthly

Yearly

Customer Loans

Shopkeeper Loans

Outstanding Loans

Closed Loans

Overdue Loans

Interest Earned

Principal Outstanding

------------------------------------------------------------

LOCKER VIEW

Display all active pledged gold.

Show

Loan Number

Customer

Bag

Weight

Purity

Gold Items

Loan Date

Due Date

Status

Allows quick lookup of gold stored in locker.

------------------------------------------------------------

EDIT HISTORY

Track

Previous Value

New Value

Date

Time

Reason

Deleted loans move to Recycle Bin for 30 days.

------------------------------------------------------------

BUSINESS RULES

Loan calculations must NEVER use actual calendar month lengths.

Always use 30-day month.

Always ignore Start Date.

Always separate

Principal

Interest

Interest always increases cash.

Sale Reference Margin never increases cash.

These are two completely different business rules.

Never mix them.

------------------------------------------------------------
SECTION 5

GOLD RATE SYSTEM

------------------------------------------------------------

Gold Rate is one of the most important parts of the application.

The application must support TWO completely separate gold rate systems.

1.

Shop Gold Rate

(Primary)

2.

BAJUS Gold Rate

(Reference Only)

Never mix them.

------------------------------------------------------------

SHOP GOLD RATE

The shop owner controls these values.

Fields

Customer Buy Rate (Per Bhori)

Jewellery Selling Rate (Per Bhori)

Default Margin

Last Updated

Updated By

Notes (Optional)

These rates are used for calculations throughout the application.

------------------------------------------------------------

PRICE ENTRY

The owner may enter rates as

Price Per Bhori

OR

Price Per Gram

If Bhori is entered

Automatically convert

1 Bhori = 11.664 Grams

Store both

Per Bhori

Per Gram

------------------------------------------------------------

SHOP RATE HISTORY

Every update creates a new history record.

Fields

Date

Time

Customer Buy Rate

Selling Rate

Margin

Previous Rate

New Rate

Notes

Never overwrite historical records.

Maintain complete history.

------------------------------------------------------------

TRANSACTION RATE

Every Sale, Purchase and Loan may choose

Latest Shop Rate

Specific Historical Rate

Custom Manual Rate

Store the selected rate with the transaction.

Historical transactions must never change when the current rate changes.

------------------------------------------------------------

BAJUS RATE

Display official BAJUS Gold Rates.

This data is for reference only.

Fields

22K

21K

18K

Traditional Gold

Last Updated

Display source and timestamp if available.

Do not use BAJUS rates for calculations unless the user explicitly copies them into the Shop Rates.

------------------------------------------------------------

COPY BAJUS TO SHOP

Provide a button

Copy BAJUS → Shop Rate

The user may then adjust the values.

------------------------------------------------------------

GOLD RATE DASHBOARD CARD

Display

Customer Buy Rate

Selling Rate

Default Margin

BAJUS Rate

Last Updated

Quick Update Button

------------------------------------------------------------

REPORTS

Support

Daily

Monthly

Yearly

Reports

Sales Report

Purchase Report

Expense Report

Customer Loan Report

Shopkeeper Loan Report

Outstanding Loan Report

Closed Loan Report

Overdue Loan Report

Cash Report

Reference Margin Report

Loan Interest Report

Gold Rate History Report

------------------------------------------------------------

YEARLY REPORT

Display

Opening Cash

Closing Cash

Total Sales

Total Purchases

Total Expenses

Reference Margin

Loan Interest Earned

Outstanding Loan Amount

Loans Created

Loans Closed

Overdue Loans

Customer Loans

Shopkeeper Loans

Cash Adjustments

Gold Bought Weight

Gold Sold Weight

------------------------------------------------------------

REPORT FILTERS

Support filtering by

Date

Date Range

Month

Year

Loan Type

Transaction Type

Bag

Customer

Shopkeeper

Purity

Item Type

------------------------------------------------------------

EXPORT

Every report supports

PDF

PNG Image

CSV

Android Share Sheet

------------------------------------------------------------

DASHBOARD

The Dashboard is the Home Screen.

It should open instantly.

Display

Opening Cash

Closing Cash

Today's Sales

Today's Purchases

Today's Expenses

Today's Profit Summary

Outstanding Loans

Overdue Loans

Loan Interest Earned Today

Reference Margin Today

Gold Rate Card

Quick Actions

------------------------------------------------------------

QUICK ACTIONS

Buttons

New Sale

New Purchase

New Customer Loan

New Shopkeeper Loan

New Expense

Gold Rates

Reports

------------------------------------------------------------

SEARCH

Global Search must support

Loan Number

Customer Name

Shopkeeper Name

Phone Number

Date

Date Range

Gold Item

Purity

Bag

Sale Number

Purchase Number

Expense Category

Weight

Status

------------------------------------------------------------

SEARCH RESULTS

Display

Transaction Type

Date

Title

Amount

Status

Quick Actions

Open

Edit

Share

------------------------------------------------------------

PERFORMANCE

Search should remain fast with

100,000+ records.

Use proper indexing.

------------------------------------------------------------

DASHBOARD DESIGN

Material Design 3

Solid Colors

Large Cards

Minimal Typing

Large Typography

Fast Navigation

Professional Business Appearance

No Glassmorphism

No Gradients

Support Light Mode

Support Dark Mode

------------------------------------------------------------

BUSINESS RULE

Gold Rate history must never alter existing transactions.

Historical data must remain historically accurate.

Never recalculate old transactions when today's rate changes.

------------------------------------------------------------
SECTION 6

SETTINGS

BUSINESS RULES

CUSTOMIZATION

------------------------------------------------------------

The application must avoid hardcoded values whenever possible.

Nearly every business-specific behavior should be configurable from Settings.

Changes made in Settings affect future transactions unless otherwise specified.

Historical records must never be modified by setting changes.

------------------------------------------------------------

GENERAL SETTINGS

Support

Language

Theme

Currency

Number Format

Date Format

Time Format

Backup

Business Rules

Shop Information

------------------------------------------------------------

LANGUAGE

Support

English

Bangla

Switch language without restarting the application.

User-entered data remains unchanged.

------------------------------------------------------------

THEME

Support

Light Mode

Dark Mode

System Default

Use Material Design 3.

Solid colors only.

No gradients.

No glassmorphism.

------------------------------------------------------------

NUMBER FORMAT

Currency

Use Bangladeshi numbering.

Examples

1,000

10,000

1,00,000

10,00,000

1,00,00,000

Weight

Always display

XX.XX g

Example

25.50 g

------------------------------------------------------------

SHOP INFORMATION

Editable fields

Shop Name

Owner Name

Phone Number

Address

Logo

Trade License (Optional)

Email (Optional)

Only display fields that contain values.

These fields appear on

Receipts

Reports

Exports

------------------------------------------------------------

BUSINESS RULES

Everything below must be configurable.

Interest Rules

30-Day Month

Ignore Start Date

Loan Period Presets

Default Margin

Making Charge

Gold Rate Defaults

Default Language

Default Currency

Status Colors

Bag Labels

------------------------------------------------------------

LOAN PERIOD PRESETS

Allow administrator to configure

6 Months

1 Year

2 Years

3 Years

Custom Days

Custom Months

Manual Date

------------------------------------------------------------

JEWELLERY ITEM MANAGEMENT

Settings screen

Users may

Add Item

Rename Item

Delete Item

Reorder Items

Disable Item

Examples

Ring

Chain

Necklace

Bracelet

Bangle

Pendant

Coin

Locket

Earring

Other

Items are used throughout

Sales

Purchases

Loans

------------------------------------------------------------

EXPENSE CATEGORY MANAGEMENT

Users may

Create

Rename

Delete

Disable

Reorder

Examples

Salary

Electricity

Rent

Internet

Tea

Transport

Maintenance

Repair

Miscellaneous

Other

------------------------------------------------------------

BAG MANAGEMENT

Default Labels

A-Z

Separate Active Lists

Customer Bags

Shopkeeper Bags

Users may

Enable

Disable

Rename (Optional)

Reorder

Only active bags appear when creating loans.

------------------------------------------------------------

STATUS COLORS

Status colors are user configurable.

Examples

Sale

Purchase

Expense

Customer Loan

Shopkeeper Loan

Loan Closed

Overdue

Active

Due Soon

Color changes should update the UI immediately.

------------------------------------------------------------

MAKING CHARGE

Feature Toggle

Enabled

Disabled

Default

Disabled

When Disabled

Hide Making Charge fields.

When Enabled

Allow default value.

Allow per-transaction override.

------------------------------------------------------------

BACKUP

Automatic Local Backup

Create backup once every day.

Filename

Backup_YYYY-MM-DD_HH-MM

Store in application backup folder.

------------------------------------------------------------

BACKUP RETENTION

Allow user to configure

Keep Last 7

Keep Last 30

Keep Last 90

Keep All

------------------------------------------------------------

RESTORE

Display list of backups.

Each backup shows

Date

Time

Size

Restore Button

Delete Button

Confirm before restoring.

------------------------------------------------------------

IMPORT / EXPORT SETTINGS

Export

Settings

Business Rules

Jewellery Items

Expense Categories

Bag Configuration

Status Colors

Import previously exported settings.

------------------------------------------------------------

DATA SAFETY

Never overwrite existing data without confirmation.

Always create automatic backup before restore.

------------------------------------------------------------

PREFERENCES

Remember

Last Open Screen

Last Selected Filters

Preferred Language

Preferred Theme

Recent Searches

------------------------------------------------------------

AUDIT

Settings changes should be logged.

Record

Setting Name

Old Value

New Value

Date

Time

------------------------------------------------------------

FUTURE SUPPORT

Design Settings so additional modules can be added later without redesigning the screen.

Examples

Cloud Sync

Multi User

Inventory

Bank Accounts

Barcode

Analytics

Notification Settings

Bluetooth Printer

------------------------------------------------------------

UI REQUIREMENTS

Material Design 3

Responsive Layout

Large Touch Targets

Professional Appearance

Simple Navigation

Minimal Typing

Fast Performance

Consistent Icons

Support both phones and tablets.

------------------------------------------------------------
SECTION 7

APPLICATION ARCHITECTURE

DATABASE

SECURITY

CODE STANDARDS

------------------------------------------------------------

The application must be designed as a long-term production application.

Code should be clean, modular, maintainable and scalable.

Never write "quick fixes" or tightly coupled code.

Every feature should be independently extendable.

------------------------------------------------------------

ARCHITECTURE

Use

Kotlin

Jetpack Compose

Material Design 3

MVVM

Repository Pattern

Use Cases (Domain Layer)

Room Database

Navigation Compose

Hilt Dependency Injection

Coroutines

Flow / StateFlow

ViewModel

WorkManager

DataStore (Preferences)

Coil (Images)

------------------------------------------------------------

PROJECT STRUCTURE

app/

ui/

theme/

components/

screens/

dashboard/

ledger/

sales/

purchase/

expense/

loan/

goldrate/

reports/

search/

settings/

backup/

domain/

usecase/

repository/

model/

data/

repository/

database/

dao/

entity/

mapper/

remote/

local/

di/

utils/

navigation/

------------------------------------------------------------

DATABASE

Use Room Database.

Every table must include

Primary Key

Created Date

Updated Date

Soft Delete Flag

Unique constraints where appropriate.

------------------------------------------------------------

MAIN TABLES

DailyLedger

Sales

Purchases

Expenses

CustomerLoans

ShopkeeperLoans

LoanPayments

GoldRateHistory

BajusRates

BusinessRules

JewelleryItems

ExpenseCategories

BagSettings

StatusColors

ShopInformation

Backups

AuditLogs

Settings

CashAdjustments

------------------------------------------------------------

AUDIT LOG

Every important change must create an Audit Log.

Store

Record ID

Table

Action

Create

Update

Delete

Restore

Previous Value

New Value

Date

Time

------------------------------------------------------------

SOFT DELETE

Never permanently delete immediately.

Move deleted records to Recycle Bin.

Retention

30 Days

Then permanently delete.

------------------------------------------------------------

SEARCH

Use indexed columns.

Support fast searching with

100,000+

records.

------------------------------------------------------------

SECURITY

Single User

No Login

Future Ready

Database Encryption

Encrypted Backups

No unnecessary permissions.

------------------------------------------------------------

LOCAL STORAGE

Everything works offline.

No Internet required except

Optional BAJUS Rate

Future Cloud Sync

------------------------------------------------------------

PERFORMANCE

Application should

Launch quickly

Scroll smoothly

Use Lazy Lists

Avoid blocking Main Thread

Optimize Room Queries

Optimize Images

------------------------------------------------------------

ERROR HANDLING

Every screen should support

Loading State

Empty State

Error State

Retry

Graceful Recovery

------------------------------------------------------------

VALIDATION

Validate

Loan Number

Dates

Interest Rate

Weights

Amounts

Phone Numbers

Bag Selection

Required Fields

------------------------------------------------------------

TESTING

Create

Unit Tests

UI Tests

Repository Tests

Database Tests

Business Logic Tests

Loan Calculation Tests

Cash Calculation Tests

Backup Tests

Search Tests

------------------------------------------------------------

DOCUMENTATION

Generate

README

Architecture Overview

Database Schema

API Documentation (Future)

Business Rules Documentation

Developer Guide

------------------------------------------------------------

CODE STYLE

Follow Kotlin Coding Conventions.

Use meaningful names.

Avoid magic numbers.

Avoid duplicate code.

Write reusable components.

Document business rules in code comments.

------------------------------------------------------------

SCALABILITY

Architecture must support future additions without major refactoring.

Examples

Inventory

Cloud Sync

Notifications

Multi User

Analytics

Barcode

QR Code

Bluetooth Printer

Multiple Shops

------------------------------------------------------------

QUALITY REQUIREMENTS

No placeholder logic.

No fake calculations.

No hardcoded business values.

Every calculation must follow the business rules exactly.

Historical data must never change because of new settings.

Offline-first behavior is mandatory.

------------------------------------------------------------

FINAL DEVELOPMENT RULE

When generating code:

Generate complete files.

Do not generate partial snippets unless requested.

Explain where every file belongs.

Maintain consistency with previous files.

Never change business rules unless explicitly instructed.

------------------------------------------------------------
SECTION 8

UI / UX

NAVIGATION

SCREEN DESIGN

------------------------------------------------------------

The application's interface should feel like a premium business application built specifically for jewellery shops.

Never imitate banking apps.

Never imitate generic accounting software.

The interface should resemble a modern digital jewellery ledger.

------------------------------------------------------------

DESIGN SYSTEM

Use

Material Design 3

Material You

Solid Colors

Rounded Cards

Large Buttons

Professional Typography

Comfortable Spacing

Material Icons

Responsive Layouts

Support

Light Mode

Dark Mode

English

Bangla

------------------------------------------------------------

DESIGN PRINCIPLES

Prioritize

Speed

Clarity

Large Numbers

Minimal Typing

One-Hand Operation

Quick Navigation

Easy Data Entry

Avoid unnecessary animations.

Use smooth but subtle transitions.

------------------------------------------------------------

PRIMARY NAVIGATION

Bottom Navigation

Dashboard

Daily Ledger

Loans

Reports

Settings

Floating Action Button

Quick Add

Sale

Purchase

Customer Loan

Shopkeeper Loan

Expense

------------------------------------------------------------

HOME DASHBOARD

Display

Opening Cash

Closing Cash

Today's Sales

Today's Purchases

Today's Expenses

Reference Margin Today

Loan Interest Today

Outstanding Loans

Overdue Loans

Today's Gold Rate

BAJUS Gold Rate

Quick Actions

Recent Transactions

------------------------------------------------------------

DAILY LEDGER

The Daily Ledger is one of the most important screens.

Each day displays

Opening Cash

Money In

Money Out

Closing Cash

Transaction Summary

Transactions appear in chronological order.

Each transaction card displays

Time

Type

Description

Amount

Status Color

Notes (if any)

------------------------------------------------------------

SALE SCREEN

Fields

Purity

Item Type

Weight

Sale Price

Reference Margin

Making Charge (if enabled)

Notes

Buttons

Save

Cancel

------------------------------------------------------------

PURCHASE SCREEN

Fields

Purity

Item Type

Weight

Purchase Price

Notes

Buttons

Save

Cancel

------------------------------------------------------------

EXPENSE SCREEN

Fields

Category

Amount

Date

Notes

Buttons

Save

Cancel

------------------------------------------------------------

LOAN LIST

Separate tabs

Customer Loans

Shopkeeper Loans

Each card displays

Loan Number

Name

Bag

Weight

Principal

Status

Due Date

Search

Sort

Filters

------------------------------------------------------------

LOAN DETAILS

Display

Loan Number

Customer Details

Phone

Address

Relative

Bag

Gold Item List

Combined Weight

Purity

Principal

Interest Rate

Loan Date

Due Date

Status

Payment History

Buttons

Edit

Close Loan

Generate Receipt

Share

------------------------------------------------------------

CLOSE LOAN SCREEN

Fields

Repayment Date

Duration

Interest

Principal

Total Repayment

Manual Adjustment

Confirmation

------------------------------------------------------------

GOLD RATE SCREEN

Display

Customer Buy Rate

Selling Rate

Margin

BAJUS Rates

History

Quick Update

Rate Comparison

------------------------------------------------------------

REPORT SCREEN

Cards

Daily

Monthly

Yearly

Sales

Purchases

Expenses

Loans

Cash

Gold Rate

Buttons

Export PDF

Export PNG

Export CSV

------------------------------------------------------------

SEARCH SCREEN

Single Search Bar

Filters

Date

Loan Number

Customer

Phone

Purity

Bag

Item

Status

Transaction Type

Search results grouped by category.

------------------------------------------------------------

SETTINGS SCREEN

Sections

Business Rules

Gold Rates

Jewellery Items

Expense Categories

Bag Management

Status Colors

Language

Theme

Backup

Shop Information

About

------------------------------------------------------------

BACKUP SCREEN

Display

Available Backups

Date

Time

File Size

Buttons

Backup Now

Restore

Delete

------------------------------------------------------------

SHOP INFORMATION SCREEN

Editable

Shop Name

Owner

Phone

Address

Logo

Email

Trade License

------------------------------------------------------------

STATUS COLORS

Preview colors before saving.

Apply immediately throughout the application.

------------------------------------------------------------

FORM BEHAVIOR

Auto Focus

Numeric Keyboard

Date Picker

Dropdown Menus

Validation Messages

Autosave Draft (optional future)

------------------------------------------------------------

ACCESSIBILITY

Readable fonts

Proper color contrast

Large touch targets

Screen reader friendly

------------------------------------------------------------

RESPONSIVE DESIGN

Support

Small Phones

Large Phones

Foldables

Tablets

Landscape

Portrait

------------------------------------------------------------

EMPTY STATES

Every screen must handle

No Data

No Search Results

No Reports

No Loans

No Transactions

Display helpful guidance instead of blank screens.

------------------------------------------------------------

ERROR STATES

Show clear messages.

Provide Retry actions.

Never crash because of missing data.

------------------------------------------------------------

LOADING STATES

Use Material loading indicators.

Do not block navigation unnecessarily.

------------------------------------------------------------

UI CONSISTENCY

Every screen should follow the same spacing, typography, iconography and card design.

Avoid different styles between modules.

The application should feel like one polished product.

------------------------------------------------------------

FINAL UI RULE

Design for real jewellery shop owners who may use the app continuously throughout the day.

Prioritize speed, readability and familiarity over flashy visuals.

------------------------------------------------------------
SECTION 9

TESTING

VALIDATION

EDGE CASES

ACCEPTANCE CRITERIA

------------------------------------------------------------

The application is intended for real-world jewellery businesses.

Every feature must be thoroughly tested before being considered complete.

No feature should be marked complete without passing all business rule validations.

------------------------------------------------------------

GENERAL VALIDATION

Validate all required fields.

Examples

Loan Number

Customer Name

Phone Number

Weight

Amount

Interest Rate

Dates

Bag

Purity

Prevent invalid data from being saved.

Show user-friendly validation messages.

------------------------------------------------------------

DATE VALIDATION

Loan Date cannot be empty.

Due Date cannot be before Loan Date.

Repayment Date cannot be before Loan Date.

Always use the configured 30-day month calculation for interest.

Never count the start date.

------------------------------------------------------------

NUMBER VALIDATION

Money

Must be positive.

Weight

Must be greater than zero.

Interest Rate

Must be greater than or equal to zero.

Loan Amount

Cannot be negative.

------------------------------------------------------------

SEARCH VALIDATION

Search must work for

Loan Number

Customer Name

Phone

Date

Date Range

Bag

Purity

Item Type

Status

Transaction Type

Search should remain fast with large datasets.

------------------------------------------------------------

LOAN TEST CASES

Create Loan

Edit Loan

Delete Loan

Restore Loan

Close Loan

Search Loan

Generate Receipt

Export Report

Interest Calculation

Due Date Reminder

Overdue Loan

Shopkeeper Loan

Customer Loan

------------------------------------------------------------

INTEREST TESTS

Verify

30-Day Month

Ignore Start Date

Partial Months

Exact Months

Multiple Years

Different Interest Rates

Large Principal Amounts

Small Principal Amounts

------------------------------------------------------------

SALE TESTS

Create Sale

Edit Sale

Delete Sale

Restore Sale

Reference Margin

Cash Increase

Reports

Export

Search

------------------------------------------------------------

PURCHASE TESTS

Create

Edit

Delete

Restore

Search

Reports

------------------------------------------------------------

EXPENSE TESTS

Create

Edit

Delete

Restore

Category Management

Reports

------------------------------------------------------------

GOLD RATE TESTS

Create Rate

Update Rate

History

Copy BAJUS

Historical Transactions

Custom Transaction Rate

Bhori Conversion

Gram Conversion

------------------------------------------------------------

BACKUP TESTS

Automatic Backup

Manual Backup

Restore

Delete Backup

Backup Retention

Corrupted Backup Handling

------------------------------------------------------------

SETTINGS TESTS

Language

Theme

Business Rules

Bag Management

Jewellery Items

Expense Categories

Status Colors

Shop Information

Making Charge Toggle

------------------------------------------------------------

REPORT TESTS

Daily

Monthly

Yearly

PDF Export

PNG Export

CSV Export

Date Filters

Search Filters

------------------------------------------------------------

PERFORMANCE TESTS

100,000+ Records

Fast Search

Fast Reports

Smooth Scrolling

Quick Startup

Large Backup Files

------------------------------------------------------------

EDGE CASES

Empty Database

Duplicate Loan Number

Large Money Values

Zero Interest

Zero Margin

Very Long Customer Name

Very Large Weight

Deleted Bag

Deleted Jewellery Item

Deleted Expense Category

Invalid Dates

------------------------------------------------------------

ACCEPTANCE CRITERIA

The application is considered complete only if

✓ Daily Cash matches calculations.

✓ Loan Interest matches business rules.

✓ Sale Margin never changes cash.

✓ Loan Interest always changes cash.

✓ Reports match transaction history.

✓ Historical records remain unchanged after settings updates.

✓ Search works correctly.

✓ Automatic backup works.

✓ Restore works.

✓ Export works.

✓ UI remains responsive.

✓ Material Design 3 is followed.

✓ Offline mode works.

✓ English and Bangla work correctly.

✓ Dark Mode and Light Mode work correctly.

------------------------------------------------------------

QUALITY CHECKLIST

Before release verify

No crashes

No missing screens

No placeholder buttons

No fake data

No broken navigation

No incorrect calculations

No hardcoded business values

No UI inconsistencies

------------------------------------------------------------

FINAL QA RULE

Never approve a feature simply because it compiles.

Approve it only after it behaves exactly according to the jewellery shop business rules defined in this specification.

------------------------------------------------------------
SECTION 10

FINAL DEVELOPMENT RULES

AI WORKFLOW

PROJECT ROADMAP

------------------------------------------------------------

You are not creating a demo.

You are building a production-ready Android application.

Never sacrifice maintainability for speed.

Never replace business rules with assumptions.

Whenever a conflict exists,

Business Rules

>

Architecture

>

UI

------------------------------------------------------------

DEVELOPMENT ORDER

Build the application in the following order.

PHASE 1

Project Setup

• Kotlin

• Material Design 3

• MVVM

• Room

• Navigation Compose

• Hilt

• WorkManager

• DataStore

------------------------------------------------------------

PHASE 2

Core Infrastructure

• Theme

• Navigation

• Database

• Repository

• Dependency Injection

• Base Components

------------------------------------------------------------

PHASE 3

Business Logic

• Daily Cash

• Ledger

• Sales

• Purchases

• Expenses

------------------------------------------------------------

PHASE 4

Loan System

• Customer Loans

• Shopkeeper Loans

• Loan Calculator

• Loan Closure

• Loan Receipts

------------------------------------------------------------

PHASE 5

Gold Rates

• Shop Rate

• BAJUS Rate

• History

• Rate Selection

------------------------------------------------------------

PHASE 6

Reports

• Daily

• Monthly

• Yearly

• Export

------------------------------------------------------------

PHASE 7

Search

Global Search

Filters

Fast Queries

------------------------------------------------------------

PHASE 8

Settings

Business Rules

Bag Management

Jewellery Items

Expense Categories

Status Colors

Backup

Shop Information

------------------------------------------------------------

PHASE 9

Backup

Automatic Daily Backup

Restore

Retention

------------------------------------------------------------

PHASE 10

Testing

Optimization

Bug Fixes

Release Candidate

------------------------------------------------------------

FILE GENERATION RULES

Whenever generating code,

Generate complete files.

Never generate partial implementations unless requested.

Every file must include

Correct package

Imports

Documentation

Error handling

------------------------------------------------------------

CONSISTENCY RULES

Never rename database tables without migration.

Never rename fields without migration.

Never change business rules silently.

Never remove features unless requested.

------------------------------------------------------------

GIT RECOMMENDATION

Use feature branches.

Example

feature/dashboard

feature/loan-system

feature/gold-rate

feature/reports

feature/settings

Use meaningful commits.

Example

feat: implement customer loan module

fix: correct 30-day interest calculation

refactor: improve dashboard performance

------------------------------------------------------------

DOCUMENTATION

Maintain

README

Architecture Guide

Business Rules Guide

Database Guide

Developer Guide

Release Notes

------------------------------------------------------------

FUTURE MODULES

Design extension points for

Inventory

Cloud Sync

Multiple Shops

Multiple Users

Analytics

Notifications

Barcode

QR Codes

Bluetooth Thermal Printer

GST/VAT (if required)

Bank Accounts

------------------------------------------------------------

PERFORMANCE GOALS

Cold start

< 2 seconds

Open Dashboard

< 500 ms

Search

Instant for common queries

Smooth scrolling

60 FPS where possible

Database optimized for 100,000+ records

------------------------------------------------------------

SECURITY GOALS

Offline-first

Encrypted local database

Encrypted backups

Minimal Android permissions

No unnecessary network access

------------------------------------------------------------

FINAL PRODUCT GOALS

The application should:

• Replace handwritten jewellery ledgers.
• Preserve the owner's existing workflow.
• Reduce manual calculations.
• Improve search and reporting.
• Work reliably without internet.
• Be fast enough for all-day business use.
• Be easy enough for a non-technical shop owner.
• Be extensible for future commercial release.

------------------------------------------------------------

ABSOLUTE RULES

Never convert this into generic accounting software.

Never replace the cash book with double-entry accounting.

Never treat pledged gold as inventory.

Never add sale reference margin to cash.

Always add loan interest to cash.

Always calculate loan interest using the configured 30-day month rule.

Always preserve historical transaction data.

Always keep business rules configurable where possible.

------------------------------------------------------------

COMPLETION CRITERIA

The project is complete only when:

✓ All modules compile successfully.

✓ All business rules are implemented.

✓ Navigation works correctly.

✓ Reports match ledger data.

✓ Backup and restore are reliable.

✓ Search performs well.

✓ Material Design 3 guidelines are followed.

✓ The app behaves like a digital Bangladeshi jewellery ledger rather than a generic finance application.

------------------------------------------------------------

END OF SPECIFICATION