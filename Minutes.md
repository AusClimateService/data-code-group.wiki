## 17/3/22

Attendees: Damien Irving, Mitchell Black, Chloe Mackallah, Dougie Squire, Claire Trenham, Christian Stassen, Naomi Berger, Francois Delage, Ben Schroeter

Notes:
- Chloe is working on defining a [hierarchy of data products](https://github.com/AusClimateService/AusClimateService/blob/main/data_hierarchy.md)
- Ben is working on a tool called [axiom](https://github.com/AusClimateService/axiom) for handling/editing file metadata (e.g. for CORDEX compliance) 
- An ACS [documentation repo](https://github.com/AusClimateService/AusClimateService) has been created for general documentation.
- There is an AgData Hub collection of BoM data (with commercial license) for CSIRO users on the CSIRO HPC systems. For instance, the commercially licensed AGCD dataset is located at `/datasets/work/af-cdp/work/agcd/` on Petrichor.
- We've started the process of adding datasets to the [Australian Community Reference Climate Data Collection @ NCI](https://github.com/aus-ref-clim-data-nci).
- Tom Remenyi had a brief chat with Damien about ACS joining the [Federated Climate Data Initiative](https://www.eratos.com/journal/federated-climate-data-initiative-newsletter-1). He'll update the group further as Tom provides more details.
- We're going to aim to have monthly Data and Code Group meetings.

Actions:
- [ ] Damien to look at the possibility of a repository for common shapefiles

## 15/11/21

Attendees: Damien Irving, Mitchell Black, Chloe Mackallah, Jennifer Mitchell, Dougie Squire, Claire Trenham, Chun-Hsu Su, Christian Stassen, Naomi Berger

Notes:
- At this week's Work Package 4 meeting, Damien, Chloe and Mitch have been asked to give a presentation about the Data and Code Group (i.e. who we are, what we're doing, etc). The purpose of today's meeting was to run through the [slides for that presentation](https://docs.google.com/presentation/d/13stt8f270NlKducMlxSTvFEvwK_FuBhX0qCUNF1Gtk4/edit?usp=sharing) to make sure we're all on the same page regarding the various activities of the group 
- The ACS Data and Product Register is maintained by the ACS Information Governance Group and is currently available as a [spreadsheet on GovTeams](https://govteams.sharepoint.com/:x:/s/priorityworkclimateandresilienceservices/Ea-UHwyTmZRFgcUQr0rtfLcBAnjnKBbEf093Vx89wOzBZA?e=1Bx5K1)
  - Ask Jennifer Mitchell for access
  - It collects the following information: Title, Description, Purpose, Resource Type, Format, Identifier, Access URL, Licence, Copyright, Security Classification, Custodian/Point of Contact, Lineage, Data Source, Usage limitations, Date of collection, Date of release, Location, Legal Authority
  - Authoritative datasets (e.g. BARRA) don't need to list all their input datasets
- The xv83 compute allocation (approx 11 MSU per quarter) comes out of the general CSIRO allocation, which may not be sustainable in the long run
  - Many survey responses are yet to come in but it seems a number of work units within project 2 are relying on using ACS compute
- Some of the data on xv83 has a different group membership and thus doesn't come up in some reports of storage on xv83

Actions: 
- [ ] Damien to ask (at the next Work Package leaders meeting) if and how the Data and Code Group should interact with data users and producers beyond Project 2 (e.g. from ABS, GA, etc)
- [x] Investigate options for automated data formatting checks
- [ ] Damien to add advice on licenses (and perhaps other optional best practices) to the code roapmap 


## 19/10/21

Attendees: Damien Irving, Mitchell Black, Chloe Mackallah, Jennifer Mitchell

Notes:
- Role of the group: The Data and Code Group is responsible for developing and implementing data and code standards across ACS Project 2 and for coordinating the associated infrastructure and support.
- The Data and Code Group sits within the broader ACS structure as follows:
  - Australian Climate Service Part C: "Insights and Analysis"
    - Project 2: "Next generation national climate and hazard datasets and projections providing information for the past, present and future"
      - Work Package 4: "Future hazards information, assessment, verification, and supporting services"
        - Data and Code Group
- The role of Work Package 4 is essentially to monitor/ensure the quality and consistency of the outputs from Project 2.
- An initial team of four (Damien Irving and Chloe Mackallah from CSIRO and Mitchell Black and Jennifer Mitchell from the Bureau of Meteorology) has been asked to establish the group. We anticipate putting out an open call to all Project 2 staff offering two levels of participation:
  - Active membership: This will involve attending group meetings and collectively doing the work of the group. It is anticipated that only people with a large FTE allocation to ACS and a strong interest in data and code standards will be involved to this level.
  - Consultation list: The second level of participation is to be on the list of people the group consults when making decisions. It is anticipated that people who regularly write code and process data for the ACS will want to be on this list.
- Initial notes on code standards can be found at: https://github.com/AusClimateService/data-code-group/blob/main/code_roadmap.md
- Initial notes on managing the ACS CSIRO data storage: https://github.com/AusClimateService/data-code-group/blob/main/data_roadmap.md 
- Data standards: The consensus seems to be to follow CORDEX (and CMIP6 where possible) standards for all the new BARRA, BARPA, CCAM etc files we’ll be producing, but we don’t have any finer details sorted out or written down at this point. 
- The ACS is currently maintaining a register of data inputs and outputs. At the moment the register is a simple spreadsheet, but eventually a more sophisticated system will be developed. The idea is that the ACS system will be able to sync with other registers such as Geoscience Australia's GeoNetwork catalogue (NCI also uses a GeoNetwork catalogue) and a new government-wide register that is being developed. Similar information needs to be captured in the CSIRO Research Data Plan.
- The ACS has a process for deciding that something can be an official ACS product. We should try and get our code and data standards included as a requirement in that process (at least for products coming from Project 2).
- The solutions team is currently working on a Microsoft Teams instance that both CSIRO and BoM people can access. The documents and chat for the Data and Code Group can be hosted at that Teams instance once it's up and running.

Actions:
- [ ] Consider inviting the new solutions architect being employed by BoM and someone from Work Package 3 to come to one of our next meetings (and perhaps to join as part of the active membership). [Note from after meeting: David Jones also suggested inviting Wendy Sharples, Justin Freeman and Doerte Jakob to our initial meetings]
- [x] Damien and Mitch to work on case studies/examples of how to deal with code that we don’t own and/or didn’t write.
- [ ] Ask David Jones and Richard Matear to clarify what storage/projects the BoM has available on NCI.
- [x] Start to develop a list of anticipated data volumes across Project 2.
- [x] Chloe to draft an initial discussion paper on ACS data standards.
- [ ] Chloe to find out whether the CSIRO RDP is interoperable (now or in the future) so that it might be able to sync with the ACS register (and the whole of government register).
