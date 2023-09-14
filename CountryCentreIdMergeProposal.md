# Proposal for adapting WTH to merge and country and centre-id

2023-09-13

# Overview

WTH levels 4/5 describe country and centre-id as follows:

- country: Lower case representation of ISO3166 3-letter code. Includes extensions for partner organizations
- centre-id: Acronym as specified by member and endorsed by the PR of the country and by WMO

# Issues with country

- ubiquitous meaning/role
  - issuing centre?  PR representation/member? location of data?
- ambiguous coupling / relationship of centres and countries (one to many)
- can create numerous permutations of topics


# Proposal

Remove country and base centre-id on reverse hostname notation (starting with TLD) into a single compound level

## Examples:

- ca.gc.ec.msc
- int.eumetsat
- de.dwd
- gov.noaa
- cn.gov.cma
- ...

# Benefits

- clearer attribution to the issuing centre
- reduces WTH by one level
- WTH validation becomes easier for runtime

# Recommendation