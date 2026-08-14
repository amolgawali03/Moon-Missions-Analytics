# Moon Missions Analytics - Technical Architecture

## 📐 System Architecture Overview

This document outlines the complete technical architecture of the Moon Missions end-to-end data analytics project, demonstrating a professional three-tier data analytics pipeline.

---

## System Components

### Layer 1: Data Source (Online Database Server)

```
┌─────────────────────────────────────────┐
│    Online Database Server               │
│  (Cloud-Hosted or On-Premise)           │
├─────────────────────────────────────────┤
│  Moon Missions Database                 │
│  • 158 Mission Records                  │
│  • 8 Data Columns                       │
│  • Connection Port: [Your Port]         │
│  • Authentication: [Credentials]        │
└─────────────────────────────────────────┘
         ↓
    Database Tables:
    • missions (Main fact table)
    • Possibly: operators, mission_types
```

#### Supported Database Types:
- **SQL Server** (On-premise or Azure SQL)
- **MySQL** (Self-hosted or managed)
- **PostgreSQL** (Self-hosted or managed)
- **Oracle** (Enterprise)
- **AWS RDS** (Any of above)
- **Google Cloud SQL** (Any of above)

#### Connection Details
| Parameter | Description | Example |
|-----------|-------------|---------|
| **Server** | Database server address | yourserver.database.windows.net |
| **Port** | Connection port | 1433 (SQL Server), 3306 (MySQL) |
| **Database** | Database name | moon_missions_db |
| **Username** | Authentication user | analytics_user |
| **Password** | Authentication password | [Secured in Power BI] |
| **Table** | Primary data table | missions |

---

### Layer 2: Data Integration (Power BI)

```
┌─────────────────────────────────────────────────────┐
│          Microsoft Power BI Desktop                 │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌────────────────┐     ┌────────────────┐         │
│  │  Connections   │     │   Data Model   │         │
│  ├────────────────┤     ├────────────────┤         │
│  │ Database Link  │────▶│ Tables         │         │
│  │ Query Editor   │     │ Relationships  │         │
│  │ Refresh Config │     │ Measures (DAX) │         │
│  └────────────────┘     └────────────────┘         │
│                                 ↓                   │
│                         ┌────────────────┐         │
│                         │ Transformations│         │
│                         ├────────────────┤         │
│                         │ Clean Data     │         │
│                         │ Add Columns    │         │
│                         │ Aggregations   │         │
│                         └────────────────┘         │
│                                 ↓                   │
│                         ┌────────────────┐         │
│                         │ Visualizations │         │
│                         └────────────────┘         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

#### Power BI Components:

##### A. Connection Setup
```
File → Options → Data Source Settings
├─ Server: [Your Database Server]
├─ Database: moon_missions_db
├─ Authentication: Database/Windows
└─ Enable Query Folding: ✓
```

##### B. Power Query (ETL)
```
Get Data → Database → [Your DB Type]
│
├─ Source Data
│  └─ missions table (158 rows)
│
├─ Transform
│  ├─ Remove Duplicates
│  ├─ Format Dates (Launch Date)
│  ├─ Standardize Text (Operator, Mission Type)
│  ├─ Add Calculated Columns
│  │  ├─ Year = YEAR([Launch Date])
│  │  ├─ Decade = ROUNDUP(YEAR([Launch Date])/10)*10
│  │  └─ Success_Binary = IF([Outcome]="Success", 1, 0)
│  │
│  └─ Aggregate Data (if needed)
│
└─ Load to Data Model
```

##### C. Data Model
```
Missions (Fact Table)
├─ Columns:
│  ├─ Mission (PK)
│  ├─ Spacecraft
│  ├─ Launch Date
│  ├─ Carrier Rocket
│  ├─ Operator (FK)
│  ├─ Mission Type (FK)
│  ├─ Outcome (FK)
│  └─ Additional Information
│
└─ Relationships:
   ├─ Missions → Operators (Many-to-One)
   ├─ Missions → Mission_Types (Many-to-One)
   └─ Missions → Outcomes (Many-to-One)
```

##### D. DAX Measures Created
```
Total Missions = 
COUNTA(Missions[Mission])

Successful Missions = 
CALCULATE([Total Missions], 
  Missions[Outcome] = "Success")

Success Rate = 
DIVIDE([Successful Missions], [Total Missions])

Failed Missions = 
CALCULATE([Total Missions], 
  Missions[Outcome] <> "Success")

Active Missions = 
CALCULATE([Total Missions], 
  YEAR(Missions[Launch Date]) = YEAR(TODAY()))

Missions by Year = 
SUMMARIZE(Missions, 
  Missions[Year], 
  "Count", COUNTA(Missions[Mission]))
```

---

### Layer 3: Presentation (Dashboard & Reports)

```
┌─────────────────────────────────────────────────────┐
│      Power BI Dashboard (Interactive)               │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  │
│  │ KPI Cards   │ │ Line Chart  │ │ Pie Chart   │  │
│  │ • Total     │ │ Missions    │ │ Mission     │  │
│  │ • Success   │ │ Over Time   │ │ Types       │  │
│  │ • Active    │ │ (1960-2026) │ │ Distribution│  │
│  └─────────────┘ └─────────────┘ └─────────────┘  │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ Bar Chart: Mission Outcomes                 │   │
│  │ Success | Launch Fail | Spacecraft Fail ... │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ Horizontal Bar: Missions by Country         │   │
│  │ USA (66) | USSR (54) | China (15) | ...   │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ Filters: [Country ▼] [Outcome ▼] [Year ▼]  │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
         ↓
    (Published & Shared)
         ↓
    End Users / Stakeholders
```

#### Dashboard Pages

**Page 1: Overview**
- Total Missions (Card)
- Total Agencies (Card)
- Participating Countries (Card)
- Active Missions (Card)
- Country Filter

**Page 2: Time Series Analysis**
- Missions Over Time (Area/Line Chart)
- 1960-2026 Timeline
- Shows peaks during space race and recent activity

**Page 3: Outcome Analysis**
- Mission Outcomes (Stacked Bar)
- Success vs Various Failures
- Trend over time

**Page 4: Mission Insights**
- Missions by Type (Pie/Donut)
- Missions by Country (Horizontal Bar)
- Cross-filter capability

---

## Data Flow Diagram

```
┌──────────────────┐
│  Online Server   │
│  Database        │
│  (Moon_Missions) │
└────────┬─────────┘
         │
         │ SQL Query (Scheduled)
         │ SELECT * FROM missions
         │
    ┌────▼─────────────────┐
    │  Power BI Connection  │
    │  ┌──────────────────┐ │
    │  │ Direct Query or  │ │
    │  │ Import Mode      │ │
    │  └──────────────────┘ │
    └────┬──────────────────┘
         │
         │ Data Load & Transform
         │
    ┌────▼────────────────────────┐
    │  Power BI Data Model         │
    │  ┌────────────────────────┐  │
    │  │ Missions Table (158 R) │  │
    │  │ Calculated Columns    │  │
    │  │ Measures (DAX)        │  │
    │  └────────────────────────┘  │
    └────┬───────────────────────┘
         │
         │ Visualizations
         │
    ┌────▼──────────────────┐
    │  Dashboard Visuals    │
    │  ┌────────────────┐   │
    │  │ Cards, Charts  │   │
    │  │ Filters, KPIs  │   │
    │  └────────────────┘   │
    └────┬──────────────────┘
         │
         │ Publishing
         │
    ┌────▼─────────────────┐
    │ Power BI Service     │
    │ (Sharing & Reports)  │
    └─────────────────────┘
```

---

## Refresh Strategy

### Refresh Modes

#### 1. Import Mode (Current Configuration)
- Data imported into Power BI memory
- Faster queries
- Scheduled refresh (recommended: Daily or Weekly)
- Pros: Performance, Works offline
- Cons: Storage limitations, Refresh latency

```
Refresh Schedule:
Time: 02:00 AM UTC (Daily)
Frequency: Every 24 hours
On-demand: Manual refresh available
Timeout: 30 minutes
Retry: 3 attempts
```

#### 2. Direct Query Mode (Alternative)
- Always queries live database
- Real-time data
- No import delays
- Pros: Live data, No storage limit
- Cons: Slower performance, Requires active connection

#### 3. Hybrid Mode (Optional)
- Large tables: Direct Query
- Dimensions: Import mode
- Best of both worlds

### Scheduled Refresh Setup
```
Power BI Service → Settings → Dataset Settings
├─ Refresh frequency: Daily
├─ Refresh time: 02:00 AM
├─ Notifications: On failure
├─ Max attempts: 3
└─ Time zone: UTC
```

---

## Security & Access Control

### Database Level
```
┌─ Connection Security
│  ├─ SSL/TLS Encryption: ✓
│  ├─ Firewall Rules: Whitelist Power BI IPs
│  └─ User Account: Read-only database user
│
├─ Authentication
│  ├─ Method: SQL Authentication or Windows Auth
│  ├─ Credentials: Stored in Power BI securely
│  └─ MFA: Enabled (for cloud databases)
│
└─ Authorization
   ├─ Database Role: Read-only
   ├─ Table Access: Specific tables only
   └─ Row-level security: By country (optional)
```

### Power BI Level
```
├─ Access Control
│  ├─ Share workspace with team
│  ├─ Row-level security (RLS) rules
│  └─ User permissions: Viewer/Editor
│
├─ Data Protection
│  ├─ Credentials encrypted
│  ├─ Data at rest: Encrypted
│  └─ Data in transit: HTTPS
│
└─ Audit Trail
   ├─ Power BI logs: Activity logging
   ├─ Database logs: Query logging
   └─ Compliance: GDPR ready
```

---

## Performance Optimization

### Data Model Optimization
```
✓ Remove unnecessary columns
✓ Reduce cardinality where possible
✓ Use appropriate data types
  ├─ Text → Short text if length known
  ├─ Date → Date/Time (not Text)
  └─ Numbers → Decimal/Whole based on precision
✓ Hide unused columns
✓ Set data categories
✓ Mark as Date table (for time intelligence)
```

### Query Optimization
```
✓ Query folding enabled (push to database)
✓ Avoid complex transformations in Power Query
✓ Pre-aggregate in database if needed
✓ Use indexes on frequently filtered columns
  ├─ Operator
  ├─ Outcome
  ├─ Launch Date
  └─ Mission Type
```

### Visual Optimization
```
✓ Limit visual queries (max 4 visuals per page)
✓ Use aggregated data when possible
✓ Reduce categorical items in charts (<50)
✓ Cache frequently accessed data
✓ Use appropriate visual types for data
```

---

## Deployment Architecture

```
Development
    ↓
    └─ Local Power BI Desktop
       └─ Connected to test database
       └─ Test data (158 records)

Staging
    ↓
    └─ Power BI Service (Premium)
       └─ Connected to staging database
       └─ Clone of production data
       └─ Testing and validation

Production
    ↓
    └─ Power BI Service (Premium)
       └─ Connected to live database
       └─ Shared with stakeholders
       └─ Scheduled refresh enabled
       └─ Automated alerts configured
```

---

## Monitoring & Maintenance

### Key Metrics
```
├─ Refresh Success Rate
│  Target: 99.5%
│  Alert if: < 95%
│
├─ Query Performance
│  Target: < 5 seconds
│  Alert if: > 10 seconds
│
├─ Data Freshness
│  Target: ≤ 24 hours old
│  Alert if: > 48 hours
│
└─ User Activity
   Track: Views, Interactions
   Optimize based on usage
```

### Maintenance Tasks
```
Weekly:
  ├─ Review refresh logs
  ├─ Check for errors
  └─ Validate data quality

Monthly:
  ├─ Performance analysis
  ├─ Update documentation
  └─ Review access permissions

Quarterly:
  ├─ Full data audit
  ├─ Architecture review
  └─ Backup verification
```

---

## Scalability Considerations

### As Data Grows

| Missions | Approach | Recommendation |
|----------|----------|-----------------|
| < 500K | Import Mode | Current setup |
| 500K - 5M | Hybrid Mode | Mix import & direct |
| > 5M | Direct Query | Live database queries |

### As Users Grow

| Users | Approach | Recommendation |
|-------|----------|-----------------|
| < 10 | Free Power BI | Current |
| 10 - 50 | Premium per User | Add premium licenses |
| > 50 | Premium Capacity | Dedicated capacity |

---

## Disaster Recovery

### Backup Strategy
```
Daily Backups:
  ├─ Power BI: Automatic (Power BI Service)
  ├─ Database: Daily at 00:00 UTC
  └─ .pbix file: Weekly to GitHub

Recovery Time Objectives:
  ├─ Dashboard unavailable: < 1 hour
  ├─ Data loss: ≤ 1 day
  └─ Complete rebuild: < 1 week
```

### Contingency Plans
```
If Database Down:
  └─ Use last imported dataset (cached)
  └─ Manual refresh from backup

If Power BI Down:
  └─ Use exported reports (PDF/Excel)
  └─ Restore from GitHub version

If Data Corrupted:
  └─ Restore database from backup
  └─ Reimport and recalculate
```

---

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Source** | Online Database Server | Data storage |
| **Integration** | Power BI (Power Query) | ETL & connection |
| **Transformation** | Power BI (DAX) | Calculations & measures |
| **Storage** | Power BI Data Model | In-memory analytics |
| **Presentation** | Power BI (Visualizations) | Interactive dashboards |
| **Publishing** | Power BI Service | Sharing & distribution |
| **Version Control** | GitHub | Code & documentation |

---

## Related Documentation

- See **README.md** for project overview
- See **DATA_DICTIONARY.md** for field definitions
- See **SETUP_INSTRUCTIONS.md** for implementation guide

---

**Architecture Version**: 1.0  
**Last Updated**: July 23, 2026  
**Next Review**: When scaling or adding new features