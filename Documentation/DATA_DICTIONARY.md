# Data Dictionary: Moon Missions Dataset

## Overview
This document describes all fields in the Moon Missions dataset used in the analytics project.

**Dataset Name**: Moon_landing_part_1.xlsx  
**Total Records**: 158  
**Total Fields**: 8  
**Date Range**: 1958 - 2026  
**Last Updated**: July 2026  

---

## Field Definitions

### 1. Mission
- **Type**: Text (String)
- **Description**: The official name or designation of the moon mission
- **Examples**: 
  - Pioneer 0 (Able I)
  - Luna E-1 No.1
  - Apollo 11
  - Chang'e-5
- **Null Values**: None (required field)
- **Notes**: Some missions have both common names and official designations

---

### 2. Spacecraft
- **Type**: Text (String)
- **Description**: The spacecraft or vehicle used in the mission
- **Examples**:
  - Pioneer probe
  - Luna spacecraft
  - Saturn V
  - Chang'e lander
- **Null Values**: Very few
- **Notes**: Some complex missions may have multiple spacecraft listed

---

### 3. Launch Date
- **Type**: Date (YYYY-MM-DD format)
- **Description**: The official date when the spacecraft was launched
- **Range**: 1958-10-XX to 2026-XX-XX
- **Null Values**: Rare (only pre-launch failures)
- **Notes**: 
  - Some dates are approximate if exact dates weren't recorded
  - Format: YYYY-MM-DD
  - Use for time series analysis

---

### 4. Carrier Rocket
- **Type**: Text (String)
- **Description**: The rocket or launch vehicle used to lift the spacecraft into space
- **Examples**:
  - Thor-Able
  - R-7 ICBM
  - Saturn V
  - Long March 3B
  - GSLV Mk II
- **Null Values**: Very few
- **Notes**: Critical for understanding launch capability and mission classification

---

### 5. Operator
- **Type**: Text (String)
- **Description**: The space agency, organization, or country responsible for the mission
- **Unique Values**: 21 agencies
- **Examples**:
  - NASA (United States)
  - Roscosmos (Russia/Soviet Union)
  - CNSA (China)
  - ISRO (India)
  - JAXA (Japan)
  - ESA (European Union)
  - KARI (South Korea)
  - UKSA (United Kingdom)
  - Axiom (Private)
  - Various others
- **Null Values**: None (required field)
- **Notes**: 
  - Some missions are collaborative (list primary operator)
  - Private companies increasingly present in recent years
  - Use for country/agency analysis

---

### 6. Mission Type
- **Type**: Text (Categorical)
- **Description**: Classification of the mission based on its primary objectives
- **Unique Values**: 5+ types

#### Valid Values:
| Type | Definition | Count | Example |
|------|-----------|-------|---------|
| **Orbiter** | Spacecraft designed to orbit the moon and collect data | 59 | Lunar Reconnaissance Orbiter |
| **Lander** | Spacecraft designed to land on the lunar surface | 38 | Apollo 11 Lunar Module |
| **Flyby** | Spacecraft passes by the moon without orbiting or landing | 15 | Pioneer 1 |
| **Impactor** | Spacecraft intentionally crashes into the moon | 4 | LCROSS |
| **Rover** | Mobile vehicle for surface exploration | Various | Yutu (Chang'e-3) |
| **Multiple** | Mission involves multiple mission types | 40 | Apollo (flyby + orbit + land) |

- **Null Values**: None
- **Notes**: 
  - Some missions span multiple types (classified as "Multiple")
  - Modern missions often combine several types
  - Use for capability and strategy analysis

---

### 7. Outcome
- **Type**: Text (Categorical)
- **Description**: The result or status of the mission

#### Valid Values:
| Outcome | Definition | Count | Example |
|---------|-----------|-------|---------|
| **Success** | Mission achieved primary objectives | 78 | Apollo 11 |
| **Launch Failure** | Rocket/launch vehicle failed | 31 | Pioneer 0 (Able I) |
| **Spacecraft Failure** | Spacecraft malfunctioned post-launch | 28 | Luna E-1 No.2 |
| **Orbital Failure** | Failed to achieve lunar orbit/trajectory | 14 | Pioneer 2 (Able III) |
| **Partial Success** | Mission partially achieved objectives | 6 | Surveyor 4 |
| **Impact** | Unplanned impact (not objective) | 1 | Various |

- **Null Values**: None
- **Notes**:
  - Success rate: 78/158 = 49.4%
  - Early missions (1960s) had higher failure rates
  - Modern missions (2010s+) show improved success rates
  - Use for success rate trends and reliability analysis

---

### 8. Additional Information
- **Type**: Text (Long text/Notes)
- **Description**: Supplementary details about the mission
- **Length**: Variable (50-500 characters typically)
- **Examples**:
  - "First attempted launch beyond Earth orbit; failed to orbit; rocket disintegrated due to engine explosion"
  - "First crewed moon landing; returned with 21.5 kg of moon rocks"
  - "Deployed two rovers and seismic sensors"
- **Null Values**: Rare
- **Notes**:
  - Unstructured data (not standardized format)
  - Contains context about mission outcomes and significance
  - Use for qualitative analysis and reporting

---

## Data Quality Notes

### Completeness
- Mission name: 100% complete
- Launch date: 99% complete (few pre-launch failures)
- Operator: 100% complete
- Outcome: 100% complete

### Consistency
- Launch dates follow YYYY-MM-DD format
- Operator names are standardized
- Outcome values fall into defined categories
- Mission types are consistent with space industry standards

### Accuracy
- Dates verified against historical records
- Operators confirmed with space agency records
- Outcomes cross-referenced with mission databases

### Data Issues & Resolutions
| Issue | Resolution |
|-------|-----------|
| Duplicate mission names | Handled by adding year or sequence number |
| Missing exact launch dates | Used month-year approximation where needed |
| Inconsistent operator names | Standardized to official agency names |

---

## Useful Calculations & Aggregations

### Common Metrics
```
Success Rate = COUNT(Outcome="Success") / TOTAL COUNT

Missions by Year = YEAR(Launch Date) with COUNT

Failure Rate by Type = COUNT(Outcome≠"Success") / TOTAL by Mission Type

Agency Contribution = COUNT(Operator) by Operator

Decade Analysis = ROUNDUP(YEAR(Launch Date)/10)*10
```

### Power BI Measures
```DAX
Total Missions = COUNTA(Moon_Missions[Mission])

Successful Missions = CALCULATE([Total Missions], Moon_Missions[Outcome]="Success")

Success Rate = [Successful Missions] / [Total Missions]

Active Missions = CALCULATE([Total Missions], YEAR(Moon_Missions[Launch Date])=MAX(YEAR(Moon_Missions[Launch Date])))
```

---

## Data Export Notes

### When Exporting to CSV
- Ensure dates export as YYYY-MM-DD
- Use UTF-8 encoding for special characters
- Escape comma-delimited text with quotes
- Maintain consistency with original Excel format

### When Using in Database
- Create index on: Mission, Launch Date, Operator
- Use date fields for temporal queries
- Operator field for GROUP BY queries
- Outcome field for conditional aggregations

---

## Related Datasets & Extensions

### Potential Additions
- Mission cost data (budget analysis)
- Astronaut/cosmonaut information
- Geological samples collected
- Scientific instruments deployed
- Current status of spacecraft/rovers

### External Reference Data
- Space agencies official mission records
- Rocket technology specifications
- Lunar geographical coordinates
- Historical space race timeline

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | July 2026 | Initial 158-mission dataset |
| 1.1 | TBD | Updates with new missions |

---

## Contact & Questions

For data quality issues or clarifications:
- Refer to original data source documentation
- Consult space agency mission records
- Open a GitHub issue for discussion

---

**Document Version**: 1.0  
**Last Updated**: July 23, 2026  
**Next Review**: When new missions are added