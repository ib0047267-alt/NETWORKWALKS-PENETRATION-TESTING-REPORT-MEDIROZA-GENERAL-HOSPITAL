# Mediroza General Hospital — Week 4 Penetration Testing

**Networkwalks Cybersecurity Internship | Batch B084 | Week 4**  
**Assessment type:** Black-box penetration testing and vulnerability assessment  
**Target:** `https://medirozahospital.com`  
**Tester:** Ibrahim Abimbola Bello

> **Authorisation and scope:** This work was completed as an educational lab under the authorised scope described in the Networkwalks project brief. Testing was limited to the target domain. No social engineering, denial-of-service testing, or testing outside the agreed scope was included.

## 1. Executive Summary

This project documents a Week 4 black-box penetration-testing exercise against the Mediroza General Hospital training environment. The project brief defined four milestones: identifying and retrieving three confidential patient laboratory-report PDFs; analysing the PDFs and recovering their contents; investigating possible exposure of employee salary and shareholder information; and preparing a professional penetration-testing report.

The supplied evidence shows that:

- The public `robots.txt` file lists `/patient/`, `/staff/`, and `/old/`.
- The patient portal page at `/patient/portal.php` displays a list of laboratory reports and related report information.
- ExifTool output for two PDF reports exposes document metadata, including the CMS and report-generation module.
- The metadata comment in `report3.pdf` states that a database backup was moved to `/old` before a site migration.
- The accompanying database-tables document contains 30 staff records and 10 shareholder records.

The screenshots directly support the observations above. They do **not** independently show the complete password-recovery process for all three PDFs or the exact server-side process used to retrieve the database backup. Those steps are not claimed as screenshot-verified in this README.

## 2. Scope and Methodology

The assessment followed the scope and rules in the Networkwalks Week 4 project brief.

| Item | Details |
|---|---|
| Project | Penetration Testing & Vulnerability Assessment |
| Target | `https://medirozahospital.com` |
| Assessment type | Black-box assessment |
| Duration | Five days, as specified in the project brief |
| Authorisation | Written authorisation is stated as granted in the project brief |
| Restrictions | Target domain only; no social engineering; no denial of service; no testing outside the agreed scope |

### Tools and sources

| Tool / Source | Purpose |
|---|---|
| Kali Linux | Operating environment for command-line reconnaissance and file inspection |
| `curl` | Requested the website's `robots.txt` resource |
| Web browser | Viewed the patient portal and public `robots.txt` page |
| ExifTool | Extracted metadata from downloaded PDF reports |
| Supplied database tables DOCX | Source for the staff and shareholder tables included with the lab |

## 3. Activities Performed and Evidence

### 3.1 Milestone 1 — Patient Portal Discovery

The project brief required reconnaissance of the target, identification of exposed entry points, examination of authentication behaviour, and retrieval of three confidential patient PDF reports.

The browser evidence shows the Mediroza patient portal at `/patient/portal.php`. The page is titled **“My lab reports”** and indicates that reports are password protected. The visible listing includes report entries for S. Dlamini and P. Reddy, together with laboratory reference numbers and report dates.

The `robots.txt` response obtained using `curl` lists the following paths:

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap: https://medirozahospital.com/sitemap.xml
```

A `robots.txt` exclusion is a crawler instruction; it is not an access-control mechanism. However, it can disclose paths that should be reviewed during an authorised assessment.

#### Evidence E-01 — Patient portal

![Mediroza patient portal showing listed laboratory reports](evidence/E-01_patient-portal.png)

#### Evidence E-02 — robots.txt retrieved with curl

![curl output displaying robots.txt directives](evidence/E-02_robots-txt-curl.png)

#### Evidence E-03 — robots.txt viewed in the browser

![Browser view of the public robots.txt file](evidence/E-03_robots-txt-browser.png)

### 3.2 Milestone 2 — PDF Metadata Inspection

The project brief required analysis of the encryption applied to all three PDF files and recovery of their contents. The supplied terminal screenshots show ExifTool being used to inspect `report2.pdf` and `report3.pdf`.

ExifTool reports file properties and metadata. The screenshots supplied here do not, by themselves, prove that PDF encryption was cracked or that the protected contents were opened.

#### Metadata observed in report2.pdf

| Field | Value |
|---|---|
| Author | Mediroza Diagnostics Lab |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Lipid Profile |
| Title | Pathology Report - P. Reddy |
| Page count | 1 |

#### Evidence E-04 — report2.pdf metadata

![ExifTool metadata output for report2.pdf](evidence/E-04_report2-pdf-metadata.png)

#### Metadata observed in report3.pdf

| Field | Value |
|---|---|
| Author | j.malik |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Full Blood Count |
| Title | Pathology Report - E. Thompson |
| Comment | DB backup moved to /old before site migration, do not delete |
| Page count | 1 |

The comment in `report3.pdf` is significant because it refers to a legacy database-backup location.

#### Evidence E-05 — report3.pdf metadata

![ExifTool metadata output for report3.pdf](evidence/E-05_report3-pdf-metadata.png)

### 3.3 Milestone 3 — Further Data Exposure Investigation

The project brief directs the tester to investigate clues in the retrieved files and their properties that may lead to further server-side data exposure, specifically employee salary and shareholder information.

Two observations are relevant:

1. The `robots.txt` file lists `/old/`.
2. The metadata comment in `report3.pdf` states that a database backup was moved to `/old` before a site migration.

The accompanying database-tables document identifies the backup as `mediroza_db_backup_2019.sql`, the database as `mediroza_hr`, and the backup date as **27 August 2019**. It contains 30 staff records and 10 shareholder records. The source tables are included in the technical report supplied separately.

The screenshots show the path disclosure and metadata clue. They do not show the exact HTTP request or command used to retrieve the SQL backup.

## 4. Findings and Risk Assessment

| ID | Finding | Evidence / Observation | Potential Impact | Risk |
|---|---|---|---|---|
| F-01 | `robots.txt` discloses application paths | Lists `/patient/`, `/staff/`, and `/old/` | Provides useful path information for reconnaissance. `robots.txt` does not enforce access restrictions. | Low |
| F-02 | Patient portal displays report-related information | Browser screenshot of `/patient/portal.php` | May disclose patient-associated report names, dates, and laboratory reference details, creating a privacy risk. | Medium |
| F-03 | PDF metadata exposes internal software and document information | ExifTool output for `report2.pdf` and `report3.pdf` | Reveals CMS version, report-generation module, author value, and report classifications. | Medium |
| F-04 | PDF metadata comment identifies a legacy backup location | `report3.pdf` comment refers to `/old`; `robots.txt` also lists `/old/` | May direct an attacker toward a legacy backup location containing sensitive organisational data. Direct access to `/old/` is not shown in the supplied screenshots. | High — potential |
| F-05 | Staff salary and shareholder records are present in the supplied database tables | Accompanying database-tables document | Exposure could cause privacy, financial, and reputational harm. The screenshots do not establish the retrieval mechanism. | High — data sensitivity |

**Risk-rating note:** These ratings describe the observations and potential impact indicated by the supplied evidence. They are not a claim that every suspected weakness was independently exploited or validated.

## 5. Recommendations

| Finding | Recommended remediation |
|---|---|
| F-01 — Path disclosure | Do not rely on `robots.txt` to protect sensitive paths. Enforce authentication and authorisation on restricted routes. |
| F-02 — Patient portal information | Require server-side authentication and ensure each user can access only their own records. Minimise patient information displayed before authentication. |
| F-03 — PDF metadata | Remove unnecessary usernames, software details, internal module names, and other metadata from generated PDF files before publication. |
| F-04 — Legacy backup location | Store backups outside publicly served directories. Restrict access, encrypt backups, and verify that legacy paths cannot be accessed publicly. |
| F-05 — Sensitive staff and shareholder data | Apply least-privilege access controls, encrypt sensitive backups, maintain access logs, and establish secure retention and disposal procedures. |

## 6. Limitations

This README is based on the Networkwalks project brief, the screenshots supplied for the exercise, and the accompanying database-tables document.

The screenshots directly evidence the `robots.txt` disclosure, patient portal listing, and PDF metadata inspection. They do not show the full authentication-testing process, successful password recovery for all three PDFs, direct access to `/old/`, the SQL database retrieval command, or the complete extraction path for the staff and shareholder records. No additional exploitation steps or results have been assumed.

The database backup described in the supplied document is dated 27 August 2019. Its records are treated as historical training data, not verified current hospital information. Direct personal identifiers such as national identification numbers and phone numbers are not reproduced in this public-facing README.

## 7. Conclusion

The Week 4 assessment identified information-disclosure concerns in the Mediroza training environment. The public `robots.txt` file reveals application paths, the patient portal displays report-related information, and PDF metadata exposes internal software details and a comment pointing to a legacy database-backup location.

The combination of the `/old/` path and the PDF metadata comment demonstrates how seemingly minor information disclosures can be correlated during reconnaissance. Sensitive patient, HR, and shareholder information should be protected through strong server-side access controls, secure backup storage, and careful handling of document metadata.

## 8. Project Files

```text
Mediroza_Week4_GitHub/
├── README.md
└── evidence/
    ├── E-01_patient-portal.png
    ├── E-02_robots-txt-curl.png
    ├── E-03_robots-txt-browser.png
    ├── E-04_report2-pdf-metadata.png
    └── E-05_report3-pdf-metadata.png
```

## Author

**Ibrahim Abimbola Bello**  
Cybersecurity Internship — Networkwalks | Batch B084  
LinkedIn: [Ibrahim Abimbola Bello](https://www.linkedin.com/in/bello-ibrahim-a42995441/)
GitHub: https://github.com/ib0047267-alt

---

**Program:** Cybersecurity Program at Networkwalks  
**Week:** 04  
**Project:** Mediroza General Hospital — Penetration Testing & Vulnerability Assessment
