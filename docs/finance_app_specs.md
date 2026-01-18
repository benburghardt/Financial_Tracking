# Personal Finance Management Application - Technical Specification

**Version:** 1.0  
**Date:** January 17, 2026  
**Author:** Ben  
**Status:** Living Document - Updated with each feature implementation

---

## 📌 How to Use This Document

This is a **living specification** that evolves with the codebase. Every feature section should be updated with revision markers when implemented or modified.

### Revision Marker Format
Each completed feature section should include a status marker:

```markdown
**Status**: ✅ Implemented (v1.0 - 2026-01-20)
**Last Updated**: v1.2 - 2026-02-15 - Added visual alerts for budget limits
```

**Status Indicators**:
- 📝 **Planned** - Not yet implemented
- 🚧 **In Progress** - Currently being developed
- ✅ **Implemented** - Complete and working
- ⚠️ **Needs Revision** - Implemented but requires changes
- 🔄 **Updated** - Modified after initial implementation

### Tracking Changes
- When a feature is completed, add `**Status**: ✅ Implemented (vX.X - date)`
- When a feature is modified, update `**Last Updated**: vX.X - date - brief change description`
- All changes must be documented in `editHistory.md` with full details
- Version numbers correspond to editHistory revision numbers

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Goals and Objectives](#goals-and-objectives)
3. [System Architecture](#system-architecture)
4. [Technical Stack](#technical-stack)
5. [Data Model](#data-model)
6. [Core Features](#core-features)
7. [User Interface](#user-interface)
8. [Security and Privacy](#security-and-privacy)
9. [Future Enhancements](#future-enhancements)
10. [Implementation Phases](#implementation-phases)

---

## Project Overview

A desktop financial management application that serves as an intelligent wrapper around Excel files, enabling comprehensive tracking of income, expenses, investments, and savings while maintaining full compatibility with accountant workflows. The application emphasizes automation through bank statement processing and machine learning-based transaction categorization.

### Key Principles
- **Excel-first design**: Excel files are the single source of truth
- **Accountant-friendly**: Accountants can open, format, and enhance Excel files without breaking app functionality
- **Automation-focused**: Minimize manual data entry through statement parsing and ML categorization
- **Privacy-conscious**: Local-only storage with no cloud dependencies in initial version

---

## Goals and Objectives

### Primary Goals
1. **Comprehensive Financial Tracking**: Monitor all income (including withholdings), expenses, savings, and investments across multiple accounts
2. **Tax Preparation Support**: Organize financial data in a format that accountants can immediately use for tax filing and financial services
3. **Automated Data Entry**: Reduce manual input through bank statement parsing and receipt processing
4. **Intelligent Categorization**: Use ML to automatically categorize transactions with increasing accuracy over time
5. **Budgeting and Planning**: Enable budget creation, tracking, and future financial planning

### Secondary Goals
- Track credit card benefits (cashback, points, rotating bonuses)
- Visualize spending patterns and financial trends
- Reconcile transactions against bank statements
- Support multiple account types (checking, savings, credit cards)

---

## System Architecture

### Architecture Overview
```
┌─────────────────────────────────────────────────────────┐
│                    Desktop Application                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │     UI       │  │   Business   │  │     Data     │  │
│  │    Layer     │◄─┤    Logic     │◄─┤    Layer     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│         │                  │                  │          │
│         │                  │                  │          │
│         ▼                  ▼                  ▼          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Visualization│  │  ML Engine   │  │Excel Read/   │  │
│  │   Engine     │  │(Categorizer) │  │Write Engine  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Excel Files    │
                    │  (Year-based)   │
                    │  - 2024.xlsx    │
                    │  - 2025.xlsx    │
                    │  - 2026.xlsx    │
                    └─────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ External Inputs │
                    │ - Bank PDFs     │
                    │ - Receipts      │
                    │ - Manual Entry  │
                    └─────────────────┘
```

### File Structure
```
AppData/
├── finances/
│   ├── 2024.xlsx
│   ├── 2025.xlsx
│   ├── 2026.xlsx
│   ├── config.json
│   ├── rules.json (categorization rules)
│   └── ml_model/
│       ├── model.pkl
│       ├── training_data.csv
│       └── feature_config.json
├── statements/
│   ├── 2024/
│   ├── 2025/
│   └── 2026/
└── receipts/
    ├── 2024/
    ├── 2025/
    └── 2026/
```

---

## Technical Stack

### Recommended Technology Stack

#### Option A: Python-based (Recommended for Rapid Development)
- **Language**: Python 3.11+
- **GUI Framework**: 
  - PyQt6 or PySide6 (native look and feel, excellent performance)
  - Alternative: CustomTkinter (simpler, modern looking)
- **Excel Processing**: 
  - `openpyxl` (read/write .xlsx)
  - `pandas` (data manipulation)
- **PDF Processing**: 
  - `pdfplumber` or `PyPDF2` (extract text from statements)
  - `pytesseract` + `Pillow` (OCR for receipts)
- **Machine Learning**: 
  - `scikit-learn` (classification models)
  - `pandas` (feature engineering)
  - `joblib` (model serialization)
- **Visualization**: 
  - `matplotlib` or `plotly` (charts and graphs)
- **Data Validation**: 
  - `pydantic` (data models and validation)

**Pros**: Fastest development, excellent libraries for Excel/ML/PDF, pandas integration  
**Cons**: Larger distribution size, slower startup than compiled languages

#### Option B: Rust-based (Demonstration of Systems Knowledge)
- **Language**: Rust 1.75+
- **GUI Framework**: 
  - `tauri` + React/TypeScript frontend
  - Alternative: `iced` or `egui` (native Rust GUI)
- **Excel Processing**: 
  - `calamine` (read Excel)
  - `rust_xlsxwriter` (write Excel)
- **PDF Processing**: 
  - `pdf-extract` or `lopdf`
  - OCR: Call Python scripts or use external tools
- **Machine Learning**: 
  - `smartcore` (Rust ML library)
  - Alternative: Python interop via `PyO3`
- **Visualization**: 
  - `plotters` (Rust charting)
  - Alternative: Frontend charting libraries if using Tauri

**Pros**: Fast, memory-safe, demonstrates low-level systems knowledge, small binary  
**Cons**: Steeper learning curve, less mature ML ecosystem, more development time

#### Final Recommendation
**Start with Python (Option A)** for the following reasons:
1. Pandas + openpyxl provide best-in-class Excel manipulation
2. Scikit-learn offers proven ML algorithms perfect for this use case
3. PDF/OCR libraries are mature and well-documented
4. Faster iteration and prototyping
5. Can always rewrite performance-critical components in Rust later

**If demonstrating systems knowledge is critical**: Use Tauri (Rust backend + TypeScript frontend) with Python microservices for ML/PDF processing via subprocess calls.

---

## Data Model

### Excel File Structure

Each year is stored in a separate `.xlsx` file (e.g., `2024.xlsx`, `2025.xlsx`).

#### Worksheet: "Income"
| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Date | Date | Transaction date | 2024-01-15 |
| Source | Text | Income source | "Employer", "Freelance", "Investment" |
| Description | Text | Details | "Bi-weekly paycheck" |
| Gross Amount | Currency | Pre-tax amount | $3,500.00 |
| Federal Tax | Currency | Federal withholding | $525.00 |
| State Tax | Currency | State withholding | $175.00 |
| Social Security | Currency | SS withholding | $217.00 |
| Medicare | Currency | Medicare withholding | $50.75 |
| Other Withholdings | Currency | 401k, insurance, etc. | $200.00 |
| Net Amount | Currency | Take-home pay | $2,332.25 |
| Account | Text | Destination account | "Chase Checking" |
| Upload Method | Text | Data source | "Bank Statement-Chase", "Manual", "Receipt" |
| Verified | Boolean | Reconciled with statement | TRUE/FALSE |
| Notes | Text | Additional info | "" |

#### Worksheet: "Expenses"
| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Date | Date | Transaction date | 2024-01-15 |
| Merchant | Text | Vendor name | "Safeway" |
| Description | Text | Details | "Groceries" |
| Amount | Currency | Transaction amount | $87.43 |
| Category | Text | Expense category | "Groceries" |
| Subcategory | Text | Granular category | "Food" |
| Account | Text | Payment source | "Chase Freedom" |
| Payment Method | Text | Type | "Credit", "Debit", "Cash" |
| Upload Method | Text | Data source | "Bank Statement-Chase", "Manual", "Receipt" |
| Verified | Boolean | Reconciled | TRUE/FALSE |
| Tags | Text | Comma-separated | "tax-prep, reimbursable" |
| Split Transaction ID | Text | Links split items | "SPLIT-20240115-001" |
| Notes | Text | Additional info | "" |

#### Worksheet: "Investments"
| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Date | Date | Transaction date | 2024-01-15 |
| Type | Text | Transaction type | "Buy", "Sell" |
| Asset | Text | Security identifier | "AAPL", "BTC" |
| Asset Type | Text | Category | "Stock", "Crypto", "Bond", "Retirement" |
| Quantity | Number | Shares/units | 10 |
| Purchase Price | Currency | Price per unit (buy) | $150.00 |
| Sale Price | Currency | Price per unit (sell) | $0.00 |
| Total Cost | Currency | Total transaction | $1,500.00 |
| Fees | Currency | Transaction fees | $4.95 |
| Account | Text | Investment account | "Robinhood" |
| Realized Gain/Loss | Currency | Profit/loss on sale | $0.00 |
| Upload Method | Text | Data source | "Manual" |
| Verified | Boolean | Reconciled | TRUE |
| Notes | Text | Additional info | "" |

#### Worksheet: "Accounts"
| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Account Name | Text | Unique identifier | "Chase Freedom" |
| Account Type | Text | Category | "Credit", "Checking", "Savings", "Investment" |
| Institution | Text | Bank name | "Chase" |
| Last 4 Digits | Text | Account identifier | "5678" |
| Current Balance | Currency | Updated balance | $1,234.56 |
| Credit Limit | Currency | For credit cards | $10,000.00 |
| Interest Rate | Percentage | APR or APY | 0.01% |
| Active | Boolean | Currently in use | TRUE |

#### Worksheet: "Credit Card Benefits"
| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Card Name | Text | Credit card | "Chase Freedom" |
| Benefit Type | Text | Type | "Cashback", "Points", "Rotating Bonus" |
| Category | Text | Spending category | "Groceries" |
| Benefit Rate | Percentage | Reward rate | 1.5% |
| Start Date | Date | Benefit period start | 2024-01-01 |
| End Date | Date | Benefit period end | 2024-03-31 |
| Notes | Text | Details | "Rotating 5% grocery category" |

#### Worksheet: "Budgets"
| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Category | Text | Budget category | "Groceries" |
| Monthly Allocation | Currency | Budget amount | $400.00 |
| Current Spent | Currency | Month-to-date | $287.43 |
| Remaining | Currency | Calculated | $112.57 |
| Locked | Boolean | Cannot transfer out | FALSE |
| Notes | Text | Details | "" |

Special Budget Categories:
- **Savings**: Locked budget (cannot transfer out)
- **Free Spending**: Only budget that can transfer to other budgets

#### Worksheet: "Categories"
| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Category | Text | Main category | "Groceries" |
| Subcategory | Text | Optional subdivision | "Food" |
| Budget Group | Text | Budget allocation | "Essential" |
| Color Code | Text | For visualizations | "#4CAF50" |
| Rules | Text | Auto-categorization rules | "merchant=Safeway,Kroger,Whole Foods" |

### Data Relationships
- All transactions reference an Account from the "Accounts" worksheet
- Expense categories reference "Categories" worksheet
- Credit card transactions can link to "Credit Card Benefits" for automatic benefit calculation
- Split transactions share a common Split Transaction ID

---

## Core Features

### 1. Transaction Management

**Status**: 📝 Planned

#### 1.1 Manual Transaction Entry
**Status**: 📝 Planned

- **Quick-add form** with smart defaults
- Auto-complete for merchants, categories, and accounts
- Support for split transactions with visual builder
- Duplicate detection (warn if similar transaction exists within 3 days)
- Keyboard shortcuts for rapid entry

<!-- Example of what this section will look like when implemented:
**Status**: ✅ Implemented (v1.2 - 2026-02-01)
**Last Updated**: v1.5 - 2026-02-15 - Added keyboard shortcuts for rapid entry
-->

#### 1.2 Bank Statement Processing
- **Upload PDF bank statements** (one per month)
- Parse statement metadata (bank name, account, date range)
- Extract transaction table using PDF text extraction
- Auto-detect date range and only process transactions in that period
- Add missing transactions with "Bank Statement-[BankName]" upload method
- Verify existing manual/receipt transactions (mark as Verified=TRUE)
- **Reconciliation report**: Show transactions added vs. verified vs. conflicts

**Statement Parsing Strategy**:
1. Extract all text from PDF
2. Use regex patterns to identify transaction tables
3. Parse date, description, and amount columns
4. Normalize merchant names (remove locations, clean up formatting)
5. Match against existing transactions using fuzzy matching (date ± 2 days, amount exact, merchant similarity)

#### 1.3 Receipt Processing
- **Upload receipt images** (JPEG, PNG)
- OCR extraction of merchant, date, items, total
- Present extracted data for user verification/correction
- Support itemized receipts with category assignment per item
- Link to expense transactions with "Receipt" upload method

**Future Enhancement**: Auto-categorize line items from receipts

#### 1.4 Transaction Categorization

##### Phase 1: Rule-Based System
- **Merchant matching**: Map merchant names to categories (e.g., "Safeway" → Groceries)
- **Keyword detection**: Scan descriptions for category keywords
- **User corrections as rules**: When user changes a category, store as priority rule
- **Amount range rules**: Different categories for same merchant based on amount
- **Configuration UI**: Manage rules with priority ordering

##### Phase 2: Machine Learning
Once sufficient verified transactions exist (target: 500+ transactions):

**Features for ML Model**:
- Merchant name (cleaned, tokenized)
- Transaction amount (normalized)
- Day of week
- Time of month (beginning/middle/end)
- Account type (credit/debit/cash)
- Description keywords (TF-IDF)
- Historical category for this merchant
- Amount deviation from typical for this merchant

**Model Architecture**:
- **Algorithm**: Random Forest or Gradient Boosting (interpretable, robust)
- **Training**: Supervised learning on verified transactions
- **Output**: Category prediction + confidence score
- **Active learning**: Flag low-confidence predictions (<70%) for manual review
- **Continuous improvement**: Retrain monthly as more data accumulates

**Model Training Pipeline**:
1. Load all verified transactions from Excel files
2. Feature engineering and preprocessing
3. Train/test split (80/20) with temporal validation
4. Hyperparameter tuning via cross-validation
5. Save model, feature configuration, and performance metrics
6. Generate feature importance report

**Inference**:
- Predict category for new transactions
- Display confidence score in UI
- Auto-categorize if confidence >90%
- Flag for review if confidence <70%
- Learn from corrections and periodically retrain

##### Phase 3: Model Refinement
- **User feedback loop**: "Was this categorization correct?" prompt
- **Batch review interface**: Quickly verify 50+ transactions at once
- **Performance monitoring**: Track accuracy metrics over time
- **A/B testing**: Compare rule-based vs. ML accuracy

### 2. Account Management

#### 2.1 Account Types
- **Checking accounts**: Track balance, debits, credits
- **Savings accounts**: Track balance, interest earned, transfers
- **Credit cards**: Track balance, credit limit, utilization, benefits
- **Investment accounts**: Track holdings, trades, gains/losses

#### 2.2 Account Features
- Current balance tracking (updated with each transaction)
- Transaction history view (filterable by date, category)
- Account reconciliation status
- Credit card utilization percentage
- Interest/benefit tracking

### 3. Credit Card Benefits Tracking

#### 3.1 Supported Benefits
- **Cashback**: Percentage-based rewards by category
- **Points**: Point accumulation by category
- **Rotating bonuses**: Quarterly category changes
- **Annual fees**: Tracked as expense transactions

#### 3.2 Benefits Features
- Define benefits per card with effective date ranges
- **Optimal card recommender**: Given a purchase category, show which card earns best rewards
- **Rotating category manager**: 
  - Display current bonus categories
  - Input form for next quarter's categories
  - Reminder system (future enhancement)
- **Benefits dashboard**: Total cashback/points earned year-to-date per card

#### 3.3 Initial Configuration
Support for 2 credit cards with ability to add more via UI

### 4. Budgeting and Planning

#### 4.1 Budget Creation
- **Category-based budgets**: Allocate monthly spending limits per category
- **Budget templates**: Create templates for recurring budget structures
- **Income allocation**: Distribute paycheck across budget categories

#### 4.2 Budget Tracking
- Real-time budget vs. actual spending
- Visual indicators (progress bars, color-coding)
- Alerts when approaching budget limits (80%, 90%, 100%)
- Historical budget performance (compare month-over-month)

#### 4.3 Budget Transfers
- **Free Spending budget**: Can transfer to any other budget
- **Savings budget**: Locked, cannot transfer out
- All other budgets: Locked by default
- Transfer requires explicit user action with confirmation

#### 4.4 Financial Planning
- **Timeline selection**: View projections for 1 week, 1 month, 6 months, 1 year, 5 years, 40 years
- **Recurring transaction prediction**: Identify patterns and project future expenses
- **Savings goal tracking**: Set savings targets and track progress
- **What-if scenarios**: Adjust budget allocations and see impact on savings

**Planning Calculations**:
- Project net income based on historical average
- Subtract budgeted expenses
- Calculate projected savings with compound interest
- Account for recurring transactions (rent, subscriptions, etc.)
- Display as line graph with confidence intervals

### 5. Reporting and Visualization

#### 5.1 Dashboard Views
- **Net worth over time**: Line graph showing assets - liabilities
- **Income vs. Expenses**: Monthly comparison bar chart
- **Spending by category**: Pie chart for selected time period
- **Budget performance**: Category breakdown with budget vs. actual
- **Account balances**: Current snapshot of all accounts
- **Credit card utilization**: Gauge charts per card

#### 5.2 Time Period Selection
- Custom date ranges
- Presets: This week, This month, Last 30 days, This year, All time

#### 5.3 Export Capabilities
- **Excel export**: Already native (Excel is the data source)
- **PDF reports**: Generate formatted reports for specific time periods
- **CSV export**: Export filtered transaction lists

### 6. Data Import and Synchronization

#### 6.1 Bank Statement Import Flow
1. User clicks "Import Statement"
2. File picker (filter: .pdf files)
3. PDF parsing and transaction extraction
4. Preview screen showing parsed transactions
5. User confirms or edits extracted data
6. System adds new transactions and verifies existing ones
7. Reconciliation report displayed

#### 6.2 Receipt Import Flow
1. User clicks "Import Receipt"
2. File picker (filter: .jpg, .jpeg, .png)
3. OCR processing with progress indicator
4. Extracted data presented for verification
5. User confirms/edits merchant, date, amount, categories
6. Transaction added with "Receipt" upload method

#### 6.3 Excel File Management
- **Year detection**: Automatically create new year file if transaction date is in a new year
- **File locking**: Lock Excel file while app is open, prevent concurrent access
- **Lock message**: If user tries to open Excel while app is running, show clear error message
- **Auto-save**: Save changes to Excel periodically (every 5 minutes) and on app close
- **Backup**: Create timestamped backup before major operations (bulk import, year rollover)

### 7. Transaction Verification System

#### 7.1 Verification Logic
Bank statements are the **source of truth**. Verification process:

1. **Exact match**: Date exact, amount exact, merchant 95%+ similar → Auto-verify
2. **Close match**: Date ±2 days, amount exact, merchant 80%+ similar → Suggest verification
3. **No match**: Add as new transaction, mark as needing review

#### 7.2 Verification States
- ✓ **Verified**: Matches bank statement
- ⚠ **Pending**: Exists but not verified by statement yet
- ❌ **Conflict**: Discrepancy between manual entry and statement
- ➕ **Added by Statement**: Auto-added, may need categorization review

#### 7.3 Verification UI
- Color-coded transaction list
- Filter by verification status
- Bulk verification tool (select multiple, mark as verified)
- Conflict resolution wizard (side-by-side comparison)

---

## User Interface

### UI Framework
**Recommended**: PyQt6 or PySide6
- Native look and feel on Windows, macOS, Linux
- Rich widget library
- Excellent chart/graph support (via Qt Charts or matplotlib integration)
- Professional appearance suitable for financial application

### Main Application Window

#### Layout Structure
```
┌─────────────────────────────────────────────────────────┐
│  File  Edit  View  Tools  Help              [Min][Max][X]│
├─────────────────────────────────────────────────────────┤
│ ┌─────────┐                                             │
│ │Dashboard│  📊 Financial Overview - 2025               │
│ ├─────────┤  ──────────────────────────────────────     │
│ │Trans-   │                                             │
│ │actions  │  ┌───────────────┬───────────────┐         │
│ ├─────────┤  │ Net Worth     │  Income YTD   │         │
│ │Accounts │  │  $45,234      │   $18,500     │         │
│ ├─────────┤  └───────────────┴───────────────┘         │
│ │Budgets  │                                             │
│ ├─────────┤  [Spending by Category - Pie Chart]         │
│ │Planning │                                             │
│ ├─────────┤  [Net Worth Over Time - Line Graph]         │
│ │Reports  │                                             │
│ ├─────────┤                                             │
│ │Settings │                                             │
│ └─────────┘                                             │
└─────────────────────────────────────────────────────────┘
```

### Key UI Screens

#### 1. Dashboard
- Summary cards (net worth, monthly income, monthly expenses, savings rate)
- Key visualizations (spending pie chart, net worth line graph)
- Recent transactions list (last 10)
- Budget status overview
- Quick action buttons (Add Transaction, Import Statement)

#### 2. Transactions View
- Filterable/sortable transaction table
- Search bar (merchant, description, amount)
- Filter controls (date range, category, account, verification status)
- Quick edit inline (double-click to edit)
- Bulk actions (select multiple, categorize, verify, delete)
- Add/Import buttons

#### 3. Accounts View
- Card layout showing each account
- Current balance, recent transactions
- Account-specific metrics (credit utilization, interest earned)
- Add/Edit account buttons

#### 4. Budgets View
- Budget category list with progress bars
- Actual vs. budgeted comparison
- Transfer budget tool
- Edit budget allocations
- Historical performance charts

#### 5. Planning View
- Timeline selector (week, month, year, etc.)
- Projected savings line graph
- Recurring transaction manager
- Savings goal tracker
- What-if scenario calculator

#### 6. Reports View
- Report type selector (Income Statement, Expense Report, Tax Summary)
- Date range picker
- Generated report preview
- Export buttons (PDF, CSV)

#### 7. Settings/Configuration
- Default accounts and categories
- Categorization rules manager
- ML model status and retraining
- Credit card benefits configuration
- Import/export preferences
- File locations
- Year rollover settings

### UI/UX Principles
- **Consistency**: Use same color scheme and icons throughout
- **Feedback**: Loading indicators for long operations (PDF parsing, ML training)
- **Error handling**: Clear error messages with suggested actions
- **Accessibility**: Keyboard navigation, screen reader support
- **Responsive**: Adapt to different window sizes
- **Data validation**: Prevent invalid inputs (negative amounts, future dates)

---

## Security and Privacy

### Current Phase (Desktop App - Local Only)

#### File System Security
- **Excel file locking**: Exclusive write access while app is running
- **File permissions**: Ensure finance files are readable only by user account
- **Backup strategy**: Automatic backups stored in separate directory with timestamps
- **No cloud sync**: All data remains local

#### Data Handling
- **No external network calls** (except for optional bank API integration)
- **No telemetry or analytics**
- **No third-party data sharing**

#### Sensitive Data
- **No storage of**:
  - Full credit card numbers (only last 4 digits)
  - Social Security Numbers
  - Account passwords or PINs
  - Bank login credentials (if API integration added)

### Future Phase (iOS App with Sync)

When transitioning to mobile:

#### Encryption
- **At rest**: AES-256 encryption for local database
- **In transit**: TLS 1.3 for sync communications
- **End-to-end**: Encrypt before leaving device

#### Authentication
- **Biometric**: Face ID / Touch ID required to open app
- **PIN fallback**: 6-digit PIN as alternative
- **Session timeout**: Lock after 5 minutes of inactivity

#### Sync Architecture
- **End-to-end encrypted sync** via iCloud or custom backend
- **Zero-knowledge architecture**: Server never has unencrypted data
- **Conflict resolution**: Last-write-wins with user notification
- **Offline-first**: Full functionality without internet

#### Security Audit Requirements
- Penetration testing before public release
- Third-party security audit
- Compliance review (if handling others' financial data)

---

## Future Enhancements

### Phase 1 (Current Spec)
- Desktop app with Excel backend
- Manual entry, bank statement, and receipt import
- ML-based categorization
- Budgeting and planning
- Visualization and reporting

### Phase 2 (Next 6-12 Months)
- **Bank API integration**: OAuth-based real-time transaction sync (Plaid, Yodlee)
- **Advanced OCR**: Better receipt parsing with itemized line items
- **Recurring transaction automation**: Auto-detect and auto-add subscriptions
- **Multi-currency support**: For travel and international transactions
- **Tax optimization**: Suggest tax-deductible categories
- **Investment portfolio analysis**: ROI, asset allocation, performance benchmarks

### Phase 3 (12-24 Months)
- **iOS mobile app**: With cloud sync
- **Shared accounts**: Multi-user support for household finances
- **Bill payment reminders**: Integration with due dates
- **Debt payoff calculator**: Snowball/avalanche strategies
- **Retirement planning**: 401k/IRA contribution optimization
- **Financial advisor integration**: Export data in advisor-compatible formats

### Phase 4 (Long-term Vision)
- **AI financial advisor**: GPT-powered spending insights and recommendations
- **Automated investing**: Integration with robo-advisors
- **Real-time alerts**: Push notifications for unusual spending, budget overruns
- **Comprehensive tax filing**: Generate tax forms directly from data
- **Financial health score**: Gamification and goal tracking

---

## Implementation Phases

### Phase 1: Foundation (Weeks 1-3)
**Goal**: Basic app with manual transaction entry and Excel persistence

**Tasks**:
1. Set up development environment
   - Install Python, PyQt6, pandas, openpyxl
   - Create project structure
   - Initialize Git repository
2. Implement Excel data model
   - Create template Excel files with all worksheets
   - Write Excel read/write utilities
   - Implement file locking mechanism
3. Build basic UI
   - Main window with navigation
   - Dashboard with summary cards
   - Transactions table view
4. Manual transaction entry
   - Quick-add form for expenses
   - Income entry form
   - Investment transaction form
5. Basic data validation
   - Required fields
   - Date/amount formatting
   - Account/category dropdowns

**Deliverable**: App that can add transactions manually and save to Excel

### Phase 2: Automation (Weeks 4-6)
**Goal**: Bank statement and receipt processing

**Tasks**:
1. PDF statement parser
   - Text extraction from PDF
   - Transaction table detection
   - Date/amount/description parsing
   - Bank statement format templates (Chase, BofA, etc.)
2. Receipt OCR
   - Image preprocessing
   - Tesseract OCR integration
   - Data extraction (merchant, date, amount, items)
   - Verification UI
3. Transaction matching and verification
   - Fuzzy matching algorithm
   - Verification workflow
   - Reconciliation report
4. Import UI flows
   - File picker dialogs
   - Progress indicators
   - Preview/confirmation screens

**Deliverable**: App can import and process bank statements and receipts

### Phase 3: Intelligence (Weeks 7-9)
**Goal**: ML-based categorization

**Tasks**:
1. Rule-based categorization system
   - Merchant-to-category mapping
   - Keyword detection
   - User correction learning
   - Rules configuration UI
2. Feature engineering for ML
   - Transaction feature extraction
   - Data preprocessing pipeline
   - Feature importance analysis
3. ML model training
   - Data preparation from verified transactions
   - Model selection (Random Forest vs. Gradient Boosting)
   - Hyperparameter tuning
   - Model evaluation and metrics
4. Inference and active learning
   - Prediction on new transactions
   - Confidence scoring
   - Low-confidence flagging
   - Continuous learning loop
5. Model management UI
   - Training status dashboard
   - Performance metrics display
   - Retrain button
   - Manual override interface

**Deliverable**: App automatically categorizes transactions with improving accuracy

### Phase 4: Budgeting and Planning (Weeks 10-12)
**Goal**: Budget management and financial planning tools

**Tasks**:
1. Budget management
   - Budget creation UI
   - Category allocation interface
   - Budget tracking calculations
   - Budget transfer tool
2. Recurring transaction detection
   - Pattern recognition algorithm
   - User confirmation workflow
   - Automatic projection
3. Financial planning
   - Timeline-based projection calculations
   - Savings goal tracking
   - What-if scenario builder
   - Visualization of projections
4. Budget alerts
   - Threshold monitoring
   - Alert configuration
   - Notification system

**Deliverable**: Full budgeting and planning functionality

### Phase 5: Visualization and Reporting (Weeks 13-14)
**Goal**: Comprehensive dashboards and export capabilities

**Tasks**:
1. Dashboard implementation
   - Summary cards with real-time data
   - Pie charts for spending
   - Line graphs for trends
   - Interactive filtering
2. Advanced visualizations
   - Net worth over time
   - Budget performance charts
   - Credit card utilization gauges
   - Category drill-downs
3. Report generation
   - Template-based reporting
   - PDF export with formatting
   - CSV export for custom analysis
   - Print layout optimization

**Deliverable**: Rich visualizations and professional reports

### Phase 6: Credit Card Benefits (Weeks 15-16)
**Goal**: Track and optimize credit card rewards

**Tasks**:
1. Benefits configuration
   - Credit card setup UI
   - Benefit rules (cashback, points, rotating)
   - Effective date management
2. Optimal card recommender
   - Given category, suggest best card
   - Display in transaction entry form
   - Benefits calculation for each card
3. Rotating category manager
   - Current/upcoming category display
   - Input form for next quarter
   - Benefits earned tracking
4. Benefits dashboard
   - Total rewards YTD per card
   - Category breakdown
   - Optimization suggestions

**Deliverable**: Complete credit card benefits tracking system

### Phase 7: Polish and Testing (Weeks 17-18)
**Goal**: Production-ready application

**Tasks**:
1. Bug fixes and edge cases
   - Comprehensive testing across all features
   - Edge case handling (leap years, timezone issues, etc.)
   - Data validation improvements
2. Performance optimization
   - Large dataset handling (10,000+ transactions)
   - Chart rendering optimization
   - ML inference speed
3. User experience improvements
   - Keyboard shortcuts
   - Onboarding tutorial
   - Help documentation
   - Error message refinement
4. Code cleanup and documentation
   - Code comments
   - API documentation
   - User manual
   - Developer guide for future enhancements

**Deliverable**: Polished, production-ready application

---

## Technical Specifications Summary

### System Requirements
- **OS**: Windows 10/11, macOS 11+, Linux (Ubuntu 20.04+)
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 500MB for app + 100MB per year of financial data
- **Python**: 3.11 or higher (if Python implementation)

### Performance Targets
- **Startup time**: <3 seconds
- **Transaction add**: <500ms
- **Excel save**: <2 seconds for 10,000 transactions
- **Bank statement processing**: <10 seconds per statement
- **ML categorization**: <100ms per transaction
- **ML training**: <5 minutes for 10,000 transactions
- **Dashboard refresh**: <1 second

### Data Limits
- **Transactions per year**: 50,000 (design target)
- **Accounts**: 50
- **Categories**: 100
- **Budget categories**: 50
- **Credit cards**: 10

### Excel Compatibility
- **Format**: .xlsx (Office Open XML)
- **Excel version**: Excel 2010+ (or LibreOffice Calc, Google Sheets)
- **Worksheet names**: Fixed (Income, Expenses, Investments, Accounts, etc.)
- **Column headers**: Fixed (described in Data Model)
- **Formatting**: Accountants can add cell formatting, colors, borders without breaking app
- **New worksheets**: Accountants can add additional worksheets (app ignores them)
- **Formulas**: App writes raw values, accountants can add formulas (app ignores them)

### File Formats Supported
- **Import**: PDF (bank statements), JPEG/PNG (receipts)
- **Export**: Excel (.xlsx), PDF (reports), CSV (transactions)

---

## Open Questions and Decisions Needed

### Before Implementation
1. **OCR Service**: Use local Tesseract or cloud OCR API (Google Vision, AWS Textract)?
   - Recommendation: Start with Tesseract (free, privacy-preserving), add cloud option later
2. **Categorization Scheme**: Adopt existing taxonomy (Mint, YNAB) or create custom?
   - Recommendation: Start with common categories, allow full customization
3. **Multiple users**: Single-user app or support multiple profiles?
   - Recommendation: Single-user for Phase 1, multi-user in Phase 3
4. **Distribution**: Package as executable (.exe, .app, .deb) or Python script?
   - Recommendation: PyInstaller or cx_Freeze for standalone executable

### For Future Phases
5. **Cloud sync backend**: Self-hosted (Firebase, Supabase) or managed (AWS, Azure)?
6. **iOS app**: Native Swift or React Native?
7. **Bank API**: Plaid (expensive but robust) or Yodlee (cheaper but less coverage)?
8. **Monetization**: Free personal use, paid for features, or SaaS model?

---

## Success Metrics

### Phase 1 Success
- Can manually add 50+ transactions with correct Excel output
- File locking prevents corruption
- No data loss on app crash or improper shutdown

### Phase 2 Success
- Can parse 80%+ of bank statement transactions correctly
- Receipt OCR achieves 70%+ field accuracy
- Verification matches 90%+ of manual entries to bank statements

### Phase 3 Success
- ML categorization achieves 85%+ accuracy after 1000 verified transactions
- Categorization time <100ms per transaction
- User satisfaction with auto-categorization (fewer manual corrections needed)

### Phase 4 Success
- Budget tracking updates in real-time with transactions
- Financial projections align with actual outcomes within 10%
- Users successfully stay within budgets 80%+ of the time

### Phase 5 Success
- Dashboard loads <1 second with 10,000+ transactions
- Visualizations accurately reflect transaction data
- Reports suitable for accountant review without modification

### Overall Success
- **Primary**: Reduces tax prep time by 50%+ for accountant
- **Secondary**: Provides clear insight into spending patterns
- **Tertiary**: Helps user make better financial decisions through budgeting

---

## Appendix

### A. Sample Categorization Rules

```json
{
  "merchant_rules": {
    "Safeway": "Groceries",
    "Whole Foods": "Groceries",
    "Shell": "Gas",
    "Chevron": "Gas",
    "Netflix": "Entertainment/Streaming",
    "Spotify": "Entertainment/Streaming"
  },
  "keyword_rules": {
    "grocery": "Groceries",
    "gas station": "Gas",
    "restaurant": "Dining",
    "pharmacy": "Healthcare"
  },
  "amount_rules": {
    "Amazon": {
      "0-50": "Shopping/Miscellaneous",
      "50-200": "Shopping/Electronics",
      "200+": "Shopping/Major Purchase"
    }
  }
}
```

### B. Sample Budget Template

```json
{
  "monthly_budget": {
    "Income": 5000,
    "Expenses": {
      "Housing": 1500,
      "Groceries": 400,
      "Dining": 300,
      "Transportation": 200,
      "Gas": 100,
      "Entertainment": 150,
      "Healthcare": 200,
      "Utilities": 150,
      "Free Spending": 500,
      "Savings": 1500
    }
  },
  "locked_categories": ["Savings"],
  "transferable_categories": ["Free Spending"]
}
```

### C. ML Model Configuration

```python
# Feature Configuration
FEATURES = [
    'merchant_name_tfidf',  # TF-IDF vectorization of merchant
    'amount_normalized',     # Min-max scaled amount
    'day_of_week',          # 0-6
    'day_of_month',         # 1-31
    'is_weekend',           # Boolean
    'account_type',         # One-hot encoded
    'description_keywords', # TF-IDF of description
]

# Model Hyperparameters
MODEL_CONFIG = {
    'algorithm': 'RandomForestClassifier',
    'n_estimators': 100,
    'max_depth': 20,
    'min_samples_split': 5,
    'class_weight': 'balanced'  # Handle imbalanced categories
}

# Training Configuration
TRAINING_CONFIG = {
    'test_size': 0.2,
    'random_state': 42,
    'cv_folds': 5,
    'min_training_samples': 500
}
```

### D. Bank Statement Parsing Patterns

```python
# Example regex patterns for common bank formats
PATTERNS = {
    'chase': {
        'date': r'\d{2}/\d{2}/\d{4}',
        'description': r'(?<=\d{4}\s).+(?=\s-?\d+\.\d{2})',
        'amount': r'-?\d+\.\d{2}(?=\s|$)'
    },
    'bofa': {
        'date': r'\d{2}/\d{2}',
        'description': r'(?<=\d{2}\s).+(?=\s-?\d+\.\d{2})',
        'amount': r'-?\d+\.\d{2}(?=\s|$)'
    }
}
```

---

**End of Specification Document**

**Next Steps**:
1. Review and approve this specification
2. Set up development environment
3. Begin Phase 1 implementation
4. Iterate based on user testing and feedback

**Document Version History**:
- v1.0 (2026-01-17): Initial specification based on requirements gathering