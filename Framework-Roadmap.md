# Core Tests

The general priority is to keep the Core Tests on pace with Regulatory & Validation Committee.

| Core Feature Tests | Status          | Issue, Project, Note, or Branch                                                                                | Est. Release | Release Version                                        |
|--------------------|-----------------|----------------------------------------------------------------------------------------------------------------|--------------|--------------------------------------------------------|
| 9.1.3 LTS          | Released        | https://github.com/aldefouw/redcap_cypress/projects/1                                                          | Q4 2021      | https://github.com/aldefouw/redcap_cypress/tree/v9.1.3 |            
| 11.1.5 LTS         | Canceled        | https://github.com/aldefouw/redcap_cypress/projects/4  https://github.com/aldefouw/redcap_cypress/tree/v11.1.5 | Q4 2022      |  N/A                                                      |             
| 13.1.37 LTS        | Released         | https://github.com/users/aldefouw/projects/3                                                                   | Q2 2024      | https://github.com/aldefouw/redcap_cypress/tree/v13.1.37                                                       |              
| 13.7.15 LTS         | Released          |                                                                                                                |     Q2 20224         |      https://github.com/aldefouw/redcap_cypress/tree/v13.7.15                                                  |     
 |15.0.9 LTS | Released | https://github.com/orgs/vanderbilt-redcap/projects/2 | Q1 2025 | https://redcap.vumc.org/surveys/?__report=K4RAXKEFKRP9K344|


<br class="Apple-interchange-newline">

# Features / Improvements

As we move forward, there are additional features or improvements that we've identified as beneficial to the framework.  They'll be listed below.

| Feature                                             | Status                   | Issue, Project, Note, or Branch                                                                                          | PR  | Est. Release | Release Version |
|-----------------------------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------------------------|-----|--------------|-----------------|
| Browser Compatibility                             | Future |  Support for testing multiple browsers  |  ?   |    |                 |
| Data Seed Improvements                              | Completed | Merged into master branch |     | QTR 4 2020   |                 |
| Windows Compatibility Conversions for Shell Scripts | Completed              | Merged into master branch |     | QTR 4 2020   |                 |
| Data Attribute Tag Support from REDCap              | Update: No longer a priority.  Steps can target a specific parent element so we can get around most of this.  Past: Had meeting with Rob Taylor.| https://github.com/aldefouw/redcap_cypress/wiki/10-14-2020-Meeting |     | ?            |                 |
| Versioning Practices | Update: Releasing tags on main/master branch for each release. Past: Investigating how to approach so that specific versions get specific tests| The separation of Cypress from the RCTF package means that this problem is solved. (https://github.com/aldefouw/rctf)
| Gherkin | Completed | https://github.com/aldefouw/redcap_cypress/wiki/Sample-Gherkin