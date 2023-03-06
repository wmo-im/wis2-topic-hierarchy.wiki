# Change management of the WIS2 Topic Hierarchy
<<< DRAFT >>>
## Overview
The TT-WISMD develops and manages this repository, but the domain specific vocabularies under level 9 (earth-system-discipline-subcategory) will be determined by different teams familiar that the domain. This is a working document to provide clarity and guidance on how the Level 9+  vocabularies will be developed and approved.  

## Update workflow
1. Level 9+ domain specific vocabularies are developed outside this GitHub repository in whatever manner that team desires. For example, the resource could be a word document, spreadsheet, or in a separate GitHub repository. If the team is using GitHub, then it is recommended to fork this repository as it will enable the domain specific groups to be consistent with the approaches in place and stay up to date with other modifications.  
1. When the domain specific group is ready to ask TT-WISMD to include the vocabularies, they may create an issue or update an existing issue with a request to add the vocabularies (see <<<issue template>>>). 
1. The TT-WISMD will review the proposal and curate the content in branches of this repository in preparation for publication. The branch in this repository may be updated with the new vocabularies manually or with a pull request from the forked repository. 
1. Approval of the codes will go through the WMO fast-track procedure which occurs 2x year. See https://community.wmo.int/en/activity-areas/wis/amendment-processes-wis-manuals-and-guides for details.  

### Levels 1-8

Level | Name | Notes (definition?)
-- | -- | --
1 | channel | Location of where the data originates from (data providers [origin] or global services [cache])
2 | version | Alphabetical version of the topic hierarchy
3 | system | Fixed value of wis2 for WIS2
4 | country | Lower case representation of ISO3166 3-letter code. Includes extensions for partner organizations
5 | centre-id | Acronym as specified by member and endorsed by the PR of the country and by WMO
6 | resource-type | WIS2 resources types (data, metadata, reports [from monitoring activities])
7 | data-policy | Data policy as defined by the WMO Unified Data Policy. core data are available from the Global Caches with open access on a free and unrestricted basis. Notifications for core and recommended data are available by subscription to Global Brokers. recommended data are downloaded from the original NC/DCPC and may require authentication/authorisation
8 | earth-system-discipline | As per Annex 1 of resolution 1 Cg-Ext-2021

### Level 9 and beyond

Name | Description | Child | Domain specific communities
-- | -- | -- | --
|weather | Weather | weather | TT-NWPMD (?)
|climate | Climate | climate |
| hydrology | Hydrology | hydrology |
| atmospheric-composition | Atmospheric Composition | atmospheric-composition |
| cryosphere | Cryosphere | cryosphere |
| ocean | Ocean | ocean |
| space-weather | Space Weather | space-weather |

