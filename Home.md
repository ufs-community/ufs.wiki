# Welcome to the UFS Community!
This is the central wiki for software that is part of the Unified Forecast System (UFS). The UFS is a community-based, coupled, comprehensive Earth modeling system. The UFS numerical weather prediction applications span local to global domains and predictive time scales from sub-hourly analyses to seasonal predictions. The UFS is designed to support [the Weather Enterprise](https://www.weather.gov/about/weather-enterprise) and to be the source system for NOAA's operational numerical weather prediction applications. You can read more about the Unified Forecast System on the [UFS Portal](https://ufscommunity.org/).

## Applications and Components
UFS **applications** are configurations that support particular forecast requirements. Each application usually combines a numerical model, data assimilation, post-processing, workflow, and other elements. Since these end-to-end applications must be structured in a very specific way for operational forecasts, it may be easier for others to use a simpler configuration - for example, one without a full data assimilation system. Each distinct software element of an application is called a **component**.

## Umbrella Repositories
Each application can be thought of an umbrella that gathers under it all the components that it needs. Application repositories are **umbrella repositories** that contain files with lists of links that point to the repositories of their constituent components. An umbrella repository can pull together all the software necessary to run an application even though it doesn't contain much source code itself. 

## Application Code and Documentation
The UFS project is in the process of moving as much UFS code and documentation as possible to GitHub to support co-development by a broad community of collaborators. The first column in the table below shows the applications that are included in UFS. The second column shows which applications currently have code in GitHub repositories. The third column indicates which applications have supported releases - including documentation, examples, and user support. 

| **Application**          |   **GitHub Repo**                   |      **Latest Public Release**             |
|--------------------------|-------------------------------------|----------------------------------------|
| Medium-Range Weather (MR Weather) | [ufs-mrweather-app](https://github.com/ufs-community/ufs-mrweather-app) | v1.1.0, 10/6/2020            |
| Subseasonal to Seasonal (S2S)  | [ufs-s2s-app](https://github.com/ufs-community/ufs-s2s-app/wiki)                      | Not scheduled.                 | 
| Hurricane                      | [HAFS](https://github.com/HAFS-community/HAFS)                      | Not scheduled.                 |
| Short-Range Weather / Convection Allowing | [ufs-srweather-app](https://github.com/ufs-community/ufs-srweather-app)  | v2.2.0 10/31/2023     |
| Land Data Assimilation (DA) System | [land-DA_workflow](https://github.com/ufs-community/land-DA_workflow) | v1.2.0 12/11/2023 |
| Space Weather                  | Not yet available.     | Not scheduled.                 |
| Marine and Cryosphere          | Not yet available.     | Not scheduled.                 |
| Coastal                        | Not yet available.     | Not scheduled.                 |                
| Air Quality                    | [AQM](https://github.com/NOAA-EMC/AQM)     | Not scheduled.                 |
 
