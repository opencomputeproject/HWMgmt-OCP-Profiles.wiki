# Welcome

Welcome to the Manageability Profile Workstream - a workstream within the OCP Hardware Management Project. This Workstream is open to the public and welcomes all those interested.

Disclaimer: Please do not submit any confidential information to the Project Community. All presentation materials, proposals, meeting minutes and/or supporting documents are published by OCP and are open to the public in accordance to OCP's Bylaws and IP Policy. This can be found on the [http://www.opencompute.org/about/ocp-policies/ OCP Policies] page.  If you have any questions please contact OCP.

# OCP Manageability Profiles

Products seeking OCP-Accepted and OCP-Inspired Certification Marks must satisfy the [https://www.opencompute.org/sp/product-recognition-program Supplier Checklist]. 

The checklist specifies conformance to OCP profiles applicable to that platform.

Conformance is determined by executing the Redfish Interop Validator with the appropriate profile and including the output file in the product contribution. The [https://drive.google.com/file/d/1R05H0LaqG9DmTDJdMGhKkLckpwIfeONT Redfish Conformance Test Suite] includes the Redfish Interop Validator.

# Charter

[Proposal for forming profile workstream](https://docs.google.com/document/d/1z784-5sDd62IoqF1rJOl63NeNGidVVXdZvlT8XUyibI) (March 2023)

# Workstream Channel

* This workstream uses the same channel as the Hardware Management Project
 * [Email](https://ocp-all.groups.io/g/OCP-HWmgt)
 * [Meeting Calendar](https://ocp-all.groups.io/g/OCP-HWmgt/calendar)

# Usage Guides and the Manageability Profiles

A Manageability Profiles is associated with an Usage Guide. The process for updating profiles in described in this [https://drive.google.com/file/d/15ttqujtULmtMV8bPmFo54vvt7RYFTizT presentation].

When the IC approves the Usage Guide, it approves the corresponding Manageability Profile.  The Usage Guide is posted on the Contribution database, and the Manageability Profile is posted to the top folder of the [https://github.com/opencomputeproject/HWMgmt-OCP-Profiles OCP Interop Profile repository]. In folders below the top level are drafts and should be considered work-in-progress.

A Manageability Profile can be read by the [https://drive.google.com/file/d/1R05H0LaqG9DmTDJdMGhKkLckpwIfeONT/view?usp=sharing Redfish Interop Validator], which will test an implementation for conformance to the profile.  The semantics of the Manageability profile file are specified in the '''[https://www.dmtf.org/sites/default/files/standards/documents/DSP0272_1.6.0.pdf Redfish Interoperability Profile Specification]'''.

{| class="wikitable"
|+ style="text-align: left" | Work-in-Progress documents
|-
! Document
! Version
! Date of draft
! License
! GitHub PR
|-
| [https://drive.google.com/file/d/143LLqryZapTvWw30OZh4etuWJwdEvLb2/view?usp=sharing Usage Guide for Baseline Hardware Management]
| v1.1.0
| June 2023
| CC
| [https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/pull/50/files#diff-9a911b2bab050a3369d46a09050fe4da3567714c4ac35e56d5d9e9f540cd7a33 #50]
|-
| Usage Guide for Power Shelf Management
| v1.0.0
| Oct 2023
| CC
| TBD
|-
| Usage Guide for Ethernet Switch Management
| v1.0.0
| Oct 2023
| CC
| TBD
|-
| Usage Guide for Server Management
| v1.1.0
| TBD
| CC
| TBD
|}

{| class="wikitable"
|+ style="text-align: left" | Approved documents
|-
! Document
! Version
! Date
! License
| Profile
|-
| [https://www.opencompute.org/documents/usage-guide-for-baseline-hw-mgmt-api-v1-0-1-final-pdf Usage Guide for Baseline Hardware Management Profile]
| v1.0.1
| 2021
| CC
| [https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/OCPBaselineHardwareManagement.v1_0_1.json profile]
|-
|-
| [https://www.opencompute.org/documents/openrmc-1-0-0-usageguide-final-b-1-pdf Usage Guide for OpenRMC Northbound Profile (rack manager)]
| v1.0.0
| 2021
| CC
| [https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/OCPRackManagerController.v1_0_2.json profile]
|-
| [https://drive.google.com/file/d/16Z8FvsHM1aD3rqGVPpouxH14-SNF3qgj Usage Guide for Server Hardware Management Profile]
| v1.0.0
| 2021
| CC
| [https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/OCPServerHardwareManagement.v1_0_0.json profile]
|-
| [https://drive.google.com/file/d/1tK-DS8BUAFRXrcVSje3XsIaRyYsnn_ju Usage Guide for OpenRMC Northbound Profile (rack manager)]
| v1.1.0
| Aug 2023
| CC
| [https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/RackManager/OCPRackManagerController.v1_1_0.json profile]
|}

# Get Involved

* Submit or comment on Github issues and submit pull request
* Request a management use case
* Participate in a discussion on the mailing list
* Attend the monthly meeting (first Tuesday)

# Meetings Agenda, Minutes, Recording

* Meetings - [Agenda & Minutes](https://docs.google.com/document/d/1v1LkAq60ToqDm6tHq7WSCvTt00yXhdbIbccOk9EcXt8)
  * Standing Agenda
    * Review GitHub pull requests
    * Review GitHub issues

# Recordings from Past Calls

* Jul 2, 2024 - [Recording](https://drive.google.com/file/d/1pdgDK4y7Le9y16t9J3ahrLkvZiZ-2XQ-)
* Jun 4, 2024 - Meeting cancelled
* May 7, 2024 - [Recording](https://drive.google.com/file/d/1jcMGuS8pONa_5aXQfJ8W8sG5yKbUYwVo)
* Apr 2, 2024 - [Recording](https://drive.google.com/file/d/1e6PhL0qhGFnim8eC1IfZ2DRudFkpPoxf)
* Feb 6, 2024 - [Recording](https://www.youtube.com/watch?v=Sq8siRAUci0)
* Jan 9, 2024 ([https://www.youtube.com/watch?v=OLM9r_A6O-o Recording]) - [https://drive.google.com/file/d/115YDhoKFUQCiAa7a1ns5OPllAZHv0oAO Profile release process]
* Dec 5, 2023 ([https://www.youtube.com/watch?v=ufyxbP4NAyM Recording])
* Nov 7, 2023 ([https://www.youtube.com/watch?v=Wa_2xbvVLkg Recording])
* Oct 3, 2023 ([https://www.youtube.com/watch?v=OVqEjcv8DiI Recording])
* Sept 5, 2023 - Meeting cancelled for lack of attendees - day after US holiday
* Aug 1, 2023 ([https://www.youtube.com/watch?v=ODarcNMnxDw Recording]) - [https://drive.google.com/file/d/1_HLBJOvuvwtJBwP5PF4KrvShzYDStPVV Ethernet Switch Mgmt Usage Guide]
* July, 4, 2023 - No Meeting - US holiday 
* June 6, 2023 ([https://www.youtube.com/watch?v=WN8M5NBIctc Recording]) - [https://drive.google.com/file/d/1gVaEInlaMZ6Z9phw0HYJXUC2cn3EnrR3 Baseline Mgmt v1.1 Usage Guide]
* May 2, 2023 ([https://www.youtube.com/watch?v=oqycfGRoN8I Recording]) - [https://drive.google.com/file/d/15ttqujtULmtMV8bPmFo54vvt7RYFTizT Profile update process]