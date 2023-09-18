# Proposal for adapting WTH to merge and country and centre-id

Date: 2023-09-18

# Overview

WTH levels 4/5 describe `country` and `centre-id` as follows:

- `country`: Lower case representation of ISO3166 3-letter code. Includes extensions for partner organizations
- `centre-id`: Acronym as specified by member and endorsed by the PR of the country and by WMO

# Issues with `country`

- ambiguous meaning/role
  - issuing centre?  PR representation/member? location of data?
- ambiguous coupling / relationship of centres and countries (one to many)
- can create numerous permutations of topics
- increase the difficulty to find the datasets users are interested in as they first have to understand from which country and then centre it comes from. For instance, the country code for international organizations is really not obvious for non-knowledgeable users.

# Proposal

Remove `country` and define the `centre-id` on reverse hostname notation (starting with TLD) into a single compound level.  In other words, the citation authority based on the Internet domain name of the issuing centre.

## Examples:

- ca.gc.ec.msc
- uk.gov.metoffice
- fr.meteo
- int.eumetsat
- de.dwd
- gov.noaa
- cn.gov.cma
- test.wis2node1

# Benefits

- clearer attribution to the issuing centre
- reduces WTH by one level
- WTH validation becomes easier for runtime
- Same notation and practice as in the WIS 1 and on the Web. Users are already familiar with it and know the centre ids for WIS1 users.


# Implications

- dotted notation may opr may not be problematic for AMQP-based implementations
  - however, MQTT is the requirement for WIS2, so this is an implementation detail

# Change management

- Update to WIS2 Nodes, Global Brokers, and clients