# Personal Finance Management Application

A desktop application that serves as an intelligent wrapper around Excel files, enabling comprehensive tracking of income, expenses, investments, and savings while maintaining full compatibility with accountant workflows.

## 🎯 Project Goals

1. **Make tax preparation faster** for accountants through organized, complete financial records
2. **Provide clear spending insights** through automated categorization and visualization
3. **Enable better financial decisions** through budgeting and planning tools

## 📚 Documentation

### Core Documents
- **[Specification](docs/finance_app_specs.md)** - Complete technical specification and feature requirements (living document)
- **[Edit History](docs/editHistory.md)** - Chronological log of all development changes with revision tracking
- **[Technical Debt](docs/techDebt.md)** - Tracked deferred work items and improvements
- **[Development Instructions](.claude/instructions.md)** - Workflow guidelines for Claude Code development

### Quick Links
- [System Architecture](docs/finance_app_specs.md#system-architecture)
- [Data Model](docs/finance_app_specs.md#data-model)
- [Implementation Phases](docs/finance_app_specs.md#implementation-phases)

## 🚀 Current Status

**Phase**: Project Initialization  
**Revision**: 0.1  
**Last Updated**: January 17, 2026

Currently in setup phase. Phase 1 (Foundation) implementation begins next.

## 🏗️ Technology Stack

- **Language**: Python 3.11+
- **GUI Framework**: PyQt6
- **Excel Processing**: openpyxl, pandas
- **PDF Processing**: pdfplumber, pytesseract
- **Machine Learning**: scikit-learn
- **Visualization**: matplotlib/plotly

## 📂 Project Structure

```
finance-app/
├── .claude/                # Claude Code development instructions
├── docs/                   # All project documentation
│   ├── finance_app_specs.md   # Living specification
│   ├── editHistory.md         # Change log
│   └── techDebt.md            # Technical debt tracker
├── src/                    # Source code (to be created)
├── tests/                  # Test suite (to be created)
├── templates/              # Excel file templates (to be created)
└── README.md              # This file
```

## 🎓 Key Features (Planned)

- ✅ Multi-account tracking (checking, savings, credit, investment)
- ✅ Automated transaction import from bank statements (PDF parsing)
- ✅ Receipt OCR processing
- ✅ ML-based automatic transaction categorization
- ✅ Budget management with goal tracking
- ✅ Financial planning and projections
- ✅ Credit card benefits optimization
- ✅ Rich visualizations (charts, graphs, dashboards)
- ✅ Excel-native data storage (accountant-friendly)

## 🔐 Privacy & Security

- **Local-only storage** - No cloud dependencies in current phase
- **No sensitive data** - No storage of full card numbers, SSNs, or passwords
- **File locking** - Prevents data corruption during app usage
- **Future**: iOS app with end-to-end encryption

## 📊 Development Phases

1. **Phase 1**: Foundation (Weeks 1-3) - Basic app with manual entry
2. **Phase 2**: Automation (Weeks 4-6) - Statement/receipt processing
3. **Phase 3**: Intelligence (Weeks 7-9) - ML categorization
4. **Phase 4**: Budgeting (Weeks 10-12) - Budget management & planning
5. **Phase 5**: Visualization (Weeks 13-14) - Dashboards & reports
6. **Phase 6**: Benefits (Weeks 15-16) - Credit card optimization
7. **Phase 7**: Polish (Weeks 17-18) - Testing & refinement

## 🛠️ Development Workflow

All development follows the workflow defined in `.claude/instructions.md`:

1. Read relevant spec sections before implementing
2. Implement feature following specifications
3. Update spec with revision markers
4. Document changes in editHistory.md
5. Track any deferred work in techDebt.md

## 📝 Contributing

This is a personal project. All development is tracked through:
- Spec updates with revision markers
- Edit history entries (300-500 words per change)
- Technical debt documentation

## 📧 Contact

**Developer**: Ben  
**Started**: January 17, 2026  
**Status**: Active Development

---

**Note**: This README provides a high-level overview. Refer to `docs/finance_app_specs.md` for complete technical specifications and requirements.