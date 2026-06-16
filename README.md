[Etix Ticket Spider](https://apify.com/getdataforme/etix-ticket-spider?fpr=data)

# Etix Ticket Spider - Apify Actor

🕷️ **Automated web scraping actor for etix**

## 📋 Overview

This Apify actor scrapes data from **etix** using Playwright Browser technology.
It was automatically generated and synchronized from the central repository.

## 🔗 Repository Information

| Property | Value |
| --- | --- |
| **Repository Name** | `etix_ticket_spider_apify_playwright` |
| **Spider Name** | `etix_ticket_spider` |
| **Target Domain** | etix |
| **Technology Type** | Playwright Browser |
| **Template Used** | `apify_playwright_template` |
| **Source Path** | `central_repo/src/custom/etix/playwright` |
| **GitHub Repository** | [View Repository](https://github.com/getdataforme/etix_ticket_spider_apify_playwright) |

## 🏠 Parent Repository

This actor is automatically synchronized from the central repository:

- **Central Repository**: [`getdataforme/central_repo`](https://github.com/getdataforme/central_repo)
- **Source Spider File**: `central_repo/src/custom/etix/playwright/etix_ticket_spider.py`
- **Synchronization**: Automatic via GitHub Actions
- **Last Sync**: 2025-08-01 09:20:38 UTC

## 🔄 Development Workflow

### Making Changes

1. **DO NOT** edit files directly in this repository
2. Navigate to the [central repository](https://github.com/getdataforme/central_repo)
3. Edit the spider file at: `central_repo/src/custom/etix/playwright/etix_ticket_spider.py`
4. Commit and push changes to the central repository
5. The GitHub Action will automatically sync changes to this repository

### Sync Process

- Changes to spider files trigger automatic synchronization
- The actor configuration and input schema are regenerated
- This README is updated with the latest information

## 📁 Repository Structure

```
├── src/
│   └── main.py          # Main spider implementation
├── .actor/
│   ├── actor.json       # Actor configuration
│   └── input_schema.json # Input parameters schema
├── requirements.txt     # Python dependencies
└── README.md           # This file
```

## 🚀 Usage

### Local Development

```
# Clone the repository
git clone https://github.com/getdataforme/etix_ticket_spider_apify_playwright.git
cd etix_ticket_spider_apify_playwright

# Install dependencies
pip install -r requirements.txt

# Run locally (if applicable)
python src/main.py
```

### Input Configuration

The actor accepts input parameters as defined in `.actor/input_schema.json`.
Common parameters may include:

- URLs to scrape
- Output format preferences
- Rate limiting settings
- Custom extraction parameters

## 🔗 Important Links

- 🏠 **[Central Repository](https://github.com/getdataforme/central_repo)** - Main development repository
- 📁 **[This Repository](https://github.com/getdataforme/etix_ticket_spider_apify_playwright)** - Generated Apify actor
- 🕷️ **[Source Spider](https://github.com/getdataforme/central_repo/blob/main/central_repo/src/custom/etix/playwright/etix_ticket_spider.py)** - Original spider file
- 📚 **[Apify Documentation](https://docs.apify.com/)** - Apify platform documentation

## ⚠️ Important Notes

- **This repository is auto-generated** - Direct changes will be overwritten
- **All modifications** should be made in the central repository
- **Synchronization is automatic** - No manual intervention required
- **Issues and PRs** should be submitted to the central repository

---

*This README was automatically generated on 2025-08-01 09:20:38 UTC by the central repository sync process.*