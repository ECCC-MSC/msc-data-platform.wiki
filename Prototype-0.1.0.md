#  msc-data-platform 0.1.0 Project Charter

# Name
MSC Data Platform 0.1.0 Project Charter

# Description

The Meteorological Service of Canada (MSC) Data Services Platform initiative is to re-architect and build modern, digital, integrated data management components to provide the level of accessibility, scalability, discovery, and analysis-readiness that Canadians and their institutions require for weather and climate data information services. This project is to develop and implement a cloud-ready, user-accessible data exploitation platform that will host MSC's vast volume of data and derived products. 

This initiative will directly support ECCC's Digital Roadmap (2022-2027), particularly through the development of a Digital Earth pathfinder under the department's vision to be a data driven organization. Guided by the Government of Canada's [Data Strategy Roadmap](https://www.canada.ca/en/privy-council/corporate/clerk/publications/data-strategy.html) and Treasury Board's [Policy on Service and Digital](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32603), MSC will transform, become more agile, and feed modernized dissemination channels to reach more Canadians. In turn, this ensure the MSC better meets user needs and makes more data and products available to support the digital economy and generate benefits for Canada. 

The organic growth over time of MSC's data architecture, systems, applications, and services has resulted in gaps and siloed work in data retention and archiving systems, metadata management, and quality control systems. MSC's current data dissemination channels comprise a contrasting mix of technologies supported by an information architecture that has been added to and modified in an incremental manner over the years to meet new requirements as they emerged, leading to independent, duplicative, fixed, and limited infrastructures. Additionally, majority of MSC services and products have been available for many years, yet many have not yet adopted low barrier, user-driven approaches aimed at meeting evolving client needs. 

# Value Proposition

The MSC Data Services Platform will be the foundation for the service channels operated by and collaboratively within MSC, where computing and data storage infrastructures and processes will be commonly accessible and streamlined. It will include an agile delivery of services, such as data discovery/access/processing, analytics, visualization, digital service, on-demand analyses and products, and combining forecasts with impact. It will be the environment where users would be able to have advanced data needs fulfilled. Lastly, it will maximize the utility of the data MSC monitors and manages.

Key areas of innovation will include:

1. Implementation of the "bringing the user to the data" paradigm to lower the barrier to analysis for MSC/STB big data.
2. Implementation of Analysis Ready Data (ARD) in the development of the "MSC Open Data Cube".
3. Agile scalability and abstraction of infrastructure in support of on premises or cloud deployment capabilities.
4. A scalable research environment providing collaborative analytics.

# Governance

## Project Team 

### Project Management Committee
The Project Management Committee (a.k.a. project core team), a multidisciplinary and inter-departmental team led by the Project Lead, will be responsible for the overall coordination and management of the project and will act in an advisory capacity to the Project Lead.
- Core members and roles
  - Vartan Soulakian: Project Lead
  - Tom Kralidis: Senior Geospatial Architect/Lead Developer
  - Ingrid Wong: Project Management/Coordination
  - Jean-Marc Chouinard: Advisor/Consultant
  - Jesse Sitras: Policy Analyst
- Extended members and enablers
  - Bogdan Capruciu: CSFB Business Architect
  - Etienne Low-Decarie & Fabien Tivolle: SSC Contact

### Project Implementation Team
The Project Implementation Team, led by the Senior Geospatial Architect, will be responsible for the prototype development of the project.
- Members
  - Tom Kralidis
  - Developers (5 FTEs)

## Project Boards/Sponsors

- Project Sponsor: Diane Campbell (Assistant Deputy Minister, MSC)

### Project DG-Level Committee
Will be established to ensure corporate challenge, oversight of the project and to provide advice to the Project Director General/Sponsor.
- Meeting frequency: Bi-annual
- Members
  - Veronique Bouchet (Director General, Canadian Centre for Meteorological and Environmental Prediction - CCMEP)
  - David Harper (Director General, Monitoring and Data Services Directorate - MDSD)
  - Russ White (Director General, Prediction Services Directorate - PSD)
  - (Director General, Policy, Planning and Partnerships Directorate - PPP)

### Weather Enterprise IT Directors Committee
Provide support to the Project Lead to coordinate and integrate activities of key stakeholders from ECCC, CSFB, STB, and SSC that directly contribute to the project delivery.
- Meeting frequency: Monthly or quarterly
- Core MSC members
  - Richard Hogue (Executive Director, National Prediction Development, CCMEP)
  - Christopher Linklater (Director, Monitoring Strategies and Data Services - MSDS, MDSD)
  - Ken Macdonald (Executive Director, National Programs and Business Development - NPBD, PSD)
  - Mario Ouellet (Director, Forecast Systems Integration & Innovation - FSII, CCMEP)
- Extended members and enablers
  - Susan Wild (Director, Applied Science Applications Division, Business Applications and Solutions Directorate - BASD, Corporate Services and Finance Branch - CSFB)
  - Moses Iziomon (Director, Branch Planning and Operations, Science and Technology Branch - STB)
  - Charles Schwartz (Director, Advanced Computing and Data Systems, Shared Services Canada - SSC)

### Other working-level groups to be defined

# Project Goal
The goal of this project is to architect and prototype a capability for a cloud-native, free and open source, user-accessible data exploitation platform that will host the MSC's vast volume of data and derived products. 

# Clients and Benefits

## Clients
- Government of Canada Departments
  - Top user examples: Natural Resources Canada (NRCan), Fisheries and Oceans Canada (DFO), Health Canada, Department of National Defence (DND)
  - Government websites examples: [climatedata.ca](https://climatedata.ca/), [geo.ca](https://geo.ca/)
- Private sector
  - Top user examples: Secondary weather services (i.e. 
- Academia
- General public

## Benefits
- From access to independent, fixed, limiting computing facilities to a shared, scalable, powerful computing infrastructure
- From individually downloading and processing data to direct access to Analysis-Ready Data (ARD) 
- From independent, duplicative data storage to commonly accessible, streamlined storage capacity
- From indirect, limited access to non-EO data sources to direct access to a growing ecosystem of data
- From a mission-enabling environment to an update-enabling platform
- From siloed work to team collaboration
- From independently managed facilities to a collectively maintained virtual environment 

# Scope
## In
### Data
- Meteorological Service of Canada open data (full list of data available [here](https://eccc-msc.github.io/open-data/msc-data/readme_en/))
  - Weather alerts and public forecasts
  - Observations
  - Numerical weather and environmental prediction forecasts (atmosphere, water, ocean and ice)
  - Climate data
  - Other data (i.e. Air Quality Health Index observations and forecasts)

Note: it is desirable to have a breadth of data with less retention to demonstrate heterogeneity.

## Out
- TBD

# Stakeholders
- Government of Canada: Main user
- MSC: Business owner
  - CCMEP: Data stewards, architect/infrastructure developers
  - MDSD: Data stewards
  - PSD: Data stewards, meteorologists
- CIO, BASD, CSFB: IM/IT and architecture support/provider
- SSC: Infrastructure provider

# Assumptions and Constraints

## Assumptions
1. This is a prototyping project
2. Reuse as much existing resources as possible within the MSC pipeline (i.e. software and service systems developed through other projects such as the Information Pool and the DMS)
3. The day-to-day business to generate data in MSC are available that the project receives data feed in order to put together the data cube
4. Data is curated and managed by data stewards, business owners of the data can be contacted and are ready to collaborate

## Constraints
1. Personnel
2. Time
3. Funding
4. Standards to comply to

# Risks and Issues
1. Capacity to develop and deliver critical components of the platform in terms of highly qualified personnel, specialized systems and engagement with key partners (i.e. CSFB and SSC) / Interdependencies of various directorates, competing priorities
2. Procurement uncertainties (i.e. cloud purchases)
3. Credibility of data infrastructure

# Project Deliverables
- msc-data-platform 0.1.0 release
- Project control documents
  - Design documentation
  - Execution plan
  - Operations and maintenance plan
  - Risks and issues log

# Milestones and Timelines
| Milestone  |Delivery Date |Description |
|---|---|---|
|Options analysis|YYYY-MM-DD|options identification and selection|
|Design|YYYY-MM-DD|design documentataion|
|Implementation|YYYY-MM-DD|tooling|
|Testing|YYYY-MM-DD|testing/validation,execution plan|
|Deployment|YYYY-MM-DD|operations and maintenance plan|
|Documentation|YYYY-MM-DD|project documentation|
|Retrospection/closure|YYYY-MM-DD|project retrospection|

# Resource Estimates
|Role|Name(s)|Level of Effort|
|---|---|---|
|Project leads|TBD|TBD|
|Implementation/tooling|TBD|TBD|
|Testing|TBD|TBD|
|Documenattion|TBD|TBD|

# Project Control
- Weekly project team meetings
- Milestones and timelines