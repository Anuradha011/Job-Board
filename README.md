# Job Board Aggregator

<p align="center">
  <img src="docs/screenshot-table.png" alt="Job Board Aggregator - Table View" width="850"/>
</p>

<h3 align="center">A Python-Powered Job Aggregation Platform</h3>

<p align="center">
  An automated job board that collects job listings from multiple Applicant Tracking Systems (ATS), organizes them into one searchable platform, and provides filtering, sorting, application tracking, and interactive map visualization.
</p>

---

## Project Overview

**Job Board Aggregator** is a web-based platform designed to bring job opportunities from multiple company career portals into one centralized interface.

Instead of visiting individual company websites to search for openings, users can explore job listings collected from multiple Applicant Tracking Systems (ATS).

The project uses Python for automated job collection, data processing, and location enrichment, while the frontend uses HTML, CSS, and JavaScript to display and manage job listings.

The application also includes automated GitHub Actions workflows to run scraping tasks, maintain job data, check job URL availability, and deploy the static website.

## Key Features

### Job Aggregation

- **Multi-Platform Scraping:** Collect job listings from nine ATS platforms.
- **Automated Data Collection:** Fetch job postings from company career portals and public job feeds.
- **Concurrent Scraping:** Use Python's ThreadPoolExecutor to process multiple companies and platforms concurrently.
- **Job Data Normalization:** Convert different ATS response formats into a consistent job structure.
- **Duplicate Detection:** Identify duplicate job postings using platform-specific identifiers and URLs.
- **Job Data Enrichment:** Add location information, remote-work indicators, salary estimates, and experience-level classifications.
- **Stale Job Cleanup:** Remove outdated listings during the data-merging process.

### Job Search and Filtering

- **Job Title Search:** Search for positions using job titles and keywords.
- **Company Search:** Find opportunities from specific companies.
- **Location Filtering:** Filter listings by city, country, or location keywords.
- **Remote Job Filtering:** Find remote opportunities.
- **Salary Filtering:** Filter jobs using estimated minimum salary.
- **ATS Filtering:** Filter jobs by their originating job platform.
- **Experience-Level Filtering:** Explore internship, entry-level, mid-level, and senior opportunities.
- **Date Filtering:** Find recently posted or updated jobs.
- **Keyword Filtering:** Include or exclude specific keywords from job titles.
- **Recruiter Filtering:** Hide recruiter and staffing-agency listings.

### Job Application Tracking

- **Save Jobs:** Save interesting job opportunities for later.
- **Application Status:** Mark jobs as saved, applied, or ignored.
- **Hide Applied Jobs:** Remove applied or ignored listings from the current results.
- **Local Storage:** Preserve application status in the browser using localStorage.

### Table and Map Visualization

- **Table View:** Explore job listings in a structured table.
- **Interactive Map:** View job locations geographically.
- **Location Heatmap:** Visualize job concentration across different locations.
- **Job Markers:** Explore job details through interactive map markers.
- **Dynamic Filtering:** Update the displayed jobs and map according to the selected filters.

### Performance and Automation

- **Progressive Data Loading:** Load compressed job data in smaller chunks instead of downloading the entire dataset at once.
- **Web Workers:** Perform background chunk loading and sorting to keep the interface responsive.
- **Gzip Compression:** Reduce the size of job data transferred to the frontend.
- **URL State Management:** Preserve supported search filters and sorting preferences in the URL.
- **Automated Workflows:** Use GitHub Actions for scraping, health checks, and website deployment.

## Supported Job Platforms

The scraper currently integrates with the following ATS platforms:

| Platform | Data Collection Method |
|---|---|
| Greenhouse | Public job board API |
| Ashby | Job board GraphQL API |
| BambooHR | Public careers endpoint |
| Lever | Public postings API |
| Workday | Workday career search API |
| iCIMS | Career-site sitemap |
| Paylocity | Career-site scraping |
| Workable | Public XML job feed |
| Join | Company listings and GraphQL |

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES Modules) |
| UI Framework | Bootstrap 5 |
| Backend / Data Collection | Python 3.12 |
| HTTP Requests | Requests |
| Data Processing | Pandas, Python JSON |
| Concurrency | ThreadPoolExecutor, Threading |
| Data Storage | JSON, JSONL, Gzip |
| Background Processing | JavaScript Web Workers |
| Maps | Leaflet.js, Leaflet Heatmap |
| Map Tiles | CARTO, OpenStreetMap |
| Data Compression | Gzip |
| Automation | GitHub Actions |
| Deployment | GitHub Pages |
| Version Control | Git, GitHub |

## Application Screenshots

### Table View

Browse job listings, apply filters, sort available results, and manage application status.

![Job Board Table View](docs/screenshot-table.png)

### Map View

Explore job locations through an interactive map and location heatmap.

![Job Board Map View](docs/screenshot-map.png)

## Project Structure

```text
Job-Board/
│
├── .github/
│   ├── data-repo-workflows/
│   │   └── deploy.yml
│   │
│   └── workflows/
│       ├── scrape-jobs.yml
│       ├── static.yml
│       └── test-suite.yml
│
├── data/
│   ├── salary/
│   │   ├── salary_lookup.json
│   │   └── shards/
│   │
│   ├── trends/
│   │   └── daily.jsonl
│   │
│   ├── greenhouse_companies.json
│   ├── ashby_companies.json
│   ├── bamboohr_companies.json
│   ├── workday_companies.json
│   ├── lever_companies.json
│   ├── icims_companies.json
│   ├── paylocity_companies_clean.json
│   ├── join_company_ids.json
│   ├── locations.json
│   └── README.md
│
├── docs/
│   ├── screenshot-table.png
│   └── screenshot-map.png
│
├── js/
│   ├── app.js
│   ├── chunk_worker.js
│   ├── columns.js
│   ├── events.js
│   ├── filters.js
│   ├── jobs_loader.js
│   ├── map_view.js
│   ├── pagination.js
│   ├── renderer.js
│   ├── sort_logic.js
│   ├── storage.js
│   ├── ui_utils.js
│   └── url_state.js
│
├── scripts/
│   ├── scraper.py
│   ├── geolocation.py
│   ├── merge_data.py
│   └── tests/
│
├── index.html
├── styles.css
├── requirements.txt
└── .gitignore
```

## How the Application Works

The project follows a data collection, processing, storage, and presentation workflow.

### 1. Job Data Collection

The Python scraper connects to the supported ATS platforms and retrieves job listings from company career portals and public feeds.

Multiple companies and platforms are processed concurrently to improve collection efficiency.

### 2. Data Normalization

Since each ATS platform provides job information in a different format, the scraper converts the collected information into a consistent structure.

The normalized job records can contain:

- Company name
- Job title
- Job location
- Job application URL
- ATS platform
- Experience level
- Remote-work information
- Location coordinates
- Salary estimates
- Posting or update date
- Scraping timestamp

### 3. Location and Salary Enrichment

The geolocation module processes location strings and looks up available coordinates using the location dataset.

The scraper also enriches job records using the salary lookup dataset, where matching salary information is available.

### 4. Data Merging and Compression

The merge process combines newly collected jobs with existing records.

It identifies duplicates, preserves the original `first_seen` date when a job is updated, and removes sufficiently old listings.

The processed records are sorted and divided into compressed JSON chunks of approximately 25,000 jobs each.

A manifest file stores the chunk filenames, total job count, and last-updated timestamp.

### 5. Frontend Data Loading

The JavaScript frontend retrieves the manifest and progressively loads the compressed job chunks.

Web Workers handle background chunk loading and sorting, helping keep the interface responsive while large datasets are processed.

### 6. Job Search and Visualization

The frontend displays the collected jobs in a table or interactive map.

Users can search, filter, sort, save jobs, and manage their application status.

---

## Run Locally

Follow these steps to set up the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Anuradha011/Job-Board.git

cd Job-Board
```

### 2. Set Up Python

Python 3.12 is used by the automated workflows.

Create and activate a virtual environment:

**Windows**

```bash
python -m venv venv

venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv venv

source venv/bin/activate
```

### 3. Install Dependencies

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

The requirements file includes:

- Requests
- Pandas

### 4. Run the Job Scraper

The scraper is located inside the `scripts` directory.

Run it in manual mode:

```bash
cd scripts

python scraper.py --source manual
```

The scraper collects job information and saves its generated output inside:

```text
scripts/output/
```

The generated files include job listings, active company information, metadata, and compressed job chunks.

**Note:** The scraping process requires an internet connection and may take considerable time depending on the number of companies and platform responses.

### 5. Merge Job Data

After the scraper completes, return to the project root:

```bash
cd ..
```

Run the data-merging script:

```bash
python scripts/merge_data.py
```

This merges the newly collected jobs with existing data and updates the compressed chunks and metadata under the `data` directory.

### 6. Run the Frontend

The frontend is a static HTML, CSS, and JavaScript application.

From the project root, start a local HTTP server:

```bash
python -m http.server 8000
```

Open the application in your browser:

```text
http://localhost:8000
```

**Data source configuration:** The current frontend loader in `js/jobs_loader.js` retrieves compressed job data from the Riley Dorrington `job-board-data` GitHub Pages location. To use your own generated dataset, update the `base_url` in that file to point to your own hosted `data/chunks` directory.

---

## Automated GitHub Actions Workflows

The repository contains GitHub Actions workflows for automated maintenance.

### 1. Job Scraping Workflow

File:

```text
.github/workflows/scrape-jobs.yml
```

This workflow:

- Runs automatically on its configured schedule.
- Can also be triggered manually.
- Installs the Python environment and scraper dependencies.
- Collects job listings from supported ATS platforms.
- Merges new listings with existing job data.
- Records daily job and platform statistics.
- Generates compressed job-data releases.
- Publishes the updated dataset to the configured data repository.

### 2. Static Website Deployment

File:

```text
.github/workflows/static.yml
```

This workflow deploys the static website using GitHub Pages.

It can run on its configured schedule, after a successful job-scraping workflow, or through a manual trigger.

### 3. Job URL Health Checks

File:

```text
.github/workflows/test-suite.yml
```

This workflow runs automated checks against sample job URLs and supported ATS platforms.

It helps identify broken URL patterns, unavailable platforms, and potential changes in job-board responses.

## GitHub Actions Configuration

The current scraping workflow references a separate data repository:

```text
Riley-Dorrington/job-board-data
```

It also expects a repository secret named:

```text
DATA_REPO_TOKEN
```

If you want the entire deployment pipeline to operate under your own GitHub account, configure your own data repository and update the relevant references in:

```text
js/jobs_loader.js
.github/workflows/scrape-jobs.yml
```

Then add the required repository secret:

| Secret | Purpose |
|---|---|
| `DATA_REPO_TOKEN` | Allows the workflow to push updated job data to your separate data repository |
| `GITHUB_TOKEN` | GitHub Actions token used for repository operations and releases; normally provided automatically by GitHub Actions |

Do not put personal access tokens, API credentials, or other secret values directly in source code or this README. Store them in GitHub repository settings under **Settings → Secrets and variables → Actions**.

## Testing

The project includes automated tests for date handling, URL processing, company identifiers, and ATS job collection.

The test files are located in:

```text
scripts/tests/
```

The URL health-check suite can be run from the project root with:

```bash
python -m scripts.tests.test_suite.test_url
```

The tests require internet access because they check external ATS endpoints and job URLs.

## Future Improvements

- Add more ATS integrations to increase job coverage.
- Improve salary data accuracy and coverage.
- Add advanced job recommendations based on user preferences.
- Introduce user accounts and cloud-based application tracking.
- Improve automated testing and scraper monitoring.
- Add additional search and analytics features.
- Move all external data hosting and deployment dependencies to the project's own GitHub account.

## About the Developer

**Anuradha Pradhan**

- GitHub: [Anuradha011](https://github.com/Anuradha011)
- Project Repository: [Job Board Aggregator](https://github.com/Anuradha011/Job-Board)

---

<p align="center">
  Developed by Anuradha Pradhan
</p>
