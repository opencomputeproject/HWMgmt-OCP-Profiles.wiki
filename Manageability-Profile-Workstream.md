Disclaimer: Please do not submit any confidential information to the Project Community. All presentation materials, proposals, meeting minutes and/or supporting documents are published by OCP and are open to the public in accordance to OCP's Bylaws and IP Policy. These documents can be found at [OCP Policies](http://www.opencompute.org/about/ocp-policies).  If you have any questions please contact OCP.

# Welcome

Welcome to the Profile Workstream with the Hardware Management Project.  This workstream is open to the OCP community.

# OCP Manageability Profiles

Products seeking OCP-Accepted and OCP-Inspired Certification Marks must satisfy the [Supplier Checklist](https://www.opencompute.org/sp/product-recognition-program). The checklist specifies the OCP manageability profile to which a platform must conform.

Conformance is determined by executing the Redfish Interop Validator with the appropriate profile and including the output file in the product contribution. The [Redfish Conformance Test Suite](https://drive.google.com/file/d/1R05H0LaqG9DmTDJdMGhKkLckpwIfeONT) includes the [Redfish Interop Validator](https://github.com/DMTF/Redfish-Interop-Validator)

# Charter
The Profile workstream is chartered to publish OCP manageability profiles exposed by OCP platforms and components via the Redfish interface. Some profiles are developed in collaboration with other workstreams, since those workstreams have the subject matter expertise.
* The server profile - in conjunction with OCP Server Project
* The rack manager profile is owned by the OpenRMC-DM subproject
* The liquid cooling profiles are owned by the Hardware Mgmt for Liquid Cooling (HWLC) workstream within the OCP Cooling Environments Project
* The sustainability profile is owned by the Sustainability Project

The profile hierarchy (Jan 2026)
![](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/docs/Profile%20Hierarchy.jpg)

# Get Involved

* Participate in a discussion on the mailing list
* Attend the monthly meeting (first Tuesday)
* Submit or comment on Github issues and submit pull request

## Mail-list

This workstream uses the same channel as the Hardware Management Project - [Email](https://ocp-all.groups.io/g/OCP-HWmgt)

## Meetings Agenda, Minutes, Recording

* Meetings - [Agenda & Minutes](https://docs.google.com/document/d/1D76RVKpxnESffcSnzB2gTYVfubll246GESB5KkLjReQ)
    * [Meeting Calendar](https://ocp-all.groups.io/g/OCP-HWmgt/calendar)
* Standing Agenda
    * Review GitHub pull requests
    * Review GitHub issues
* Meeting recordings are available at the bottom of this page

# Usage Guides and the Manageability Profiles

A Manageability Profiles is associated with an Usage Guide. The process for updating profiles in described in this [https://drive.google.com/file/d/15ttqujtULmtMV8bPmFo54vvt7RYFTizT presentation].

When the IC approves the Usage Guide, it approves the corresponding Manageability Profile.  The Usage Guide is posted on the Contribution database, and the Manageability Profile is posted to the top folder of the [https://github.com/opencomputeproject/HWMgmt-OCP-Profiles OCP Interop Profile repository]. In folders below the top level are drafts and should be considered work-in-progress.

A Manageability Profile can be read by the [Redfish Interop Validator](https://drive.google.com/file/d/1R05H0LaqG9DmTDJdMGhKkLckpwIfeONT), which will test an implementation for conformance to the profile.  The semantics of the Manageability profile file are specified in the [Redfish Interoperability Profile Specification](https://www.dmtf.org/sites/default/files/standards/documents/DSP0272_1.6.0.pdf).

In the tables below:
* **Contributed** means the usage guide can be found in the [Contribution Database](https://www.opencompute.org/contributions).
* **Released** means the profile can be found at the top level of the [Profile repository](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles)
* **Draft** means the file is in a subfolder of the [Profile repository](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles). 
* **WIP** means the file is in a branch. The profile may or may not be runnable.
* **Plan** means the document is still in plan.

Regardless of the state of a file, feel free to utilize the profile/document, and file any issues.

## Platform level Profiles
| **Management Domain** | **Version**    | **Profile** | **Usage Guide** |
| :---                  | :-----------   | :---	       | :---            |
| Baseline Hardware Management | v1.0.1 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles) | [Contributed](https://www.opencompute.org/documents/usage-guide-for-baseline-hw-mgmt-api-v1-0-1-final-pdf) |
| Baseline Hardware Management | v1.0.2 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles) |     |
| Baseline Hardware Management | v1.1.0 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles) | [Contributed](https://www.opencompute.org/documents/usageguide-baseline-1-1-0-final-pdf) |
| Baseline Hardware Management | v1.1.1 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles) |     |
| Server Management | v1.0.0 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles) | [Contributed](https://www.opencompute.org/documents/usage-guide-server-hw-mgmt-profile-v1-0-0final-pdf-1)
| Rack Management | v1.0.0 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles) | [Contributed](https://www.opencompute.org/documents/openrmc-1-0-0-usageguide-final-b-1-pdf) |
| Rack Management | v1.1.0 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles) | [Contributed](https://www.opencompute.org/documents/openrmc-usageguide-r1-1-draft0-6-1-1-pdf) |
| Redfish Service Baseline | v1.0.0 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/OCPServiceBaseline.v1_0_0.json) | [Contributed](https://www.opencompute.org/documents/usageguide-servicebaseline-1-0-0-final-pdf)

## On-platform Component Profiles
| **Management Domain** | **Version**    | **Profile** | **Usage Guide** | **Reference Guide** |
| :---                  | :-----------   | :---	       | :---            | :---                |
| Component Baseline Management | v1.0.0 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/tree/comp-baseline) | Plan |   |
| Ethernet NIC Management | v1.0.0 | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/OCP_NIC.v1_0_0.json) | [Contributed](https://www.opencompute.org/documents/usageguide-ethernetnic-1-0-0-final-pdf) | [Released](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/EthernetNIC/ProfileRefGuide-EthernetNIC_v1_0_0.pdf) |
| GPU Management | v0.9.1 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/gpu/OCPGPUManaagement.v0_9_1.json) | Plan |   |

## Power Equipment Profiles
| **Management Domain** | **Version**    | **Profile** | **Usage Guide** |
| :---                  | :-----------   | :---	       | :---            |
| Power Shelf Management | v1.0.0 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/RackAndPower/OCPPowerShelfManagement.v1_0_0.json) | Plan |
| Rack PDU Management| v1.0.0 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/RackAndPower/OCPRackPDU.v1_0_0.json) | Plan |

## Liquid Cooling Equipment Profiles

| **Management Domain** | **Version**    | **Profile** | **Usage Guide** |
| :---                  | :-----------   | :---	       | :---            |
| Liquid Cooling Baseline Management | v1.0.0 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/LiquidCooling/OCPLiquidCoolingBaseline.v1_0_0.json) | Plan |
| Cooling Distribution Unit Management| v1.0.0 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/LiquidCooling/OCPCoolantDistributionUnit.v1_0_0.json) | Plan |
| Rear Door Heat Exchanger Management | v1.0.0 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/LiquidCooling/OCPRearDoorHeatExchanger.v1_0_0.json) | Plan |

## Sustainability Profile
| **Management Domain** | **Version**    | **Profile** | **Usage Guide** |
| :---                  | :-----------   | :---	       | :---            |
| Sustainability Management | v1.0.0 | [Draft](https://github.com/opencomputeproject/HWMgmt-OCP-Profiles/blob/master/Sustainability/OCP-Sustainability-Profile.v1_0_0.json) | Plan |

# Recordings from Past Calls
Some of the meeting recordings are available in the [Manageability Profile Playlist](https://www.youtube.com/playlist?list=PLAG-eekRQBSj9zu5hkboiyb9irBUJKYtG) (since Mar 2024)

* Dec 1, 2026 - [Recording](https://youtu.be/gFWQz6RCTVc?si=_J6lHjhrhGEKSzrO)
* Nov 3, 2026 - [Recording](https://youtu.be/fu140FuIrBM?si=JK1NU7VW5M6aWHYr)
* Oct 5, 2026 - [Recording](https://youtu.be/f7bFPuez7Rk?si=YZa-1hs2KFK5iMou) - very short meeting
* Sep 1, 2026 - [Recording](https://youtu.be/l633RunJiEE?si=W6F89U0J9XPCZPYt)
* Aug 4, 2026 - [Recording](https://youtu.be/MTKfaF_HNKw?si=O-cWw35ohCDYy4j4)
* Jul 7, 2026 - [Recording](https://youtu.be/hZbuSH5SsLY?si=1m0s49j3bxYYebOq)
* Jun 2, 2026 - [Recording](https://youtu.be/ez6s_aD-c0Q?si=i5OaFlzH5XYkZ-qx)
* May 4, 2026 - [Recording](https://youtu.be/edD2iSVDy0g?si=aRQbSZiROKRyqtQ4)
* Apr 7, 2026 - Meeting cancelled
* Mar 3, 2026 - Meeting cancelled
* Feb 3, 2026 - [Recording](https://drive.google.com/file/d/1ecUWz6HxGlwPz3QlEYXQsYPKze5waGH2)
* Jan 6, 2026 - [Recording](https://drive.google.com/file/d/1UIIGK7rBihLeXLl7xESfzgzhJzPZdaIw) - [Redfish Model for DC-SCM](https://docs.google.com/presentation/d/18UJIUZC5ZaOuF_rN4-f9nNp85NiJUCMZ)
* Dec 2, 2025 - [Recording](https://drive.google.com/file/d/1ib9bmwHcZkEiguqvd-q1Am-qfvGVl-hG)
* Nov 4, 2025 - [Recording](https://drive.google.com/file/d/1E0U1_NjsA6Y3kQjsuBixSd9x0YrS4ajf)
* Aug 5, 2025 - [Recording](https://drive.google.com/file/d/15E_egeQw9BgsmbxmnNoz4XL2gGccO_Ys)
* Jul 1, 2025 - [Recording](https://drive.google.com/file/d/12-hDRiiWzM1nhRkAtQ5e-URMeIi5vYIL)
* Jun 3, 2025 - [Recording](https://drive.google.com/file/d/1WbfYg8__KQNa66IlMxu83UtafhuM-uo-)
* May 6, 2025 - [Recording](https://drive.google.com/file/d/1C9HaXCffQVNBc6bpm7CFRuCbLz4RzvhX)
* Feb 4, 2025 - [Recording](https://drive.google.com/file/d/1AddR8B84AaYD1Thjy57U0bumZIo9zqd8)
* Jan 7, 2025 - [Recording](https://drive.google.com/file/d/1kvz6AWmZ3zXVisMccWAZlmhlJdxnwM19)
* Sep 3, 2024 - [Recording](https://drive.google.com/file/d/1QX4dVc2jSpPuJkYpWTxr290BNEswMDsl)
* Aug 8, 2024 - [Recording](https://drive.google.com/file/d/1A9Ga7vhtMSew3-GtvPVJyTJsJNXGTOPC)
* Jul 2, 2024 - [Recording](https://drive.google.com/file/d/1pdgDK4y7Le9y16t9J3ahrLkvZiZ-2XQ-)
* Jun 4, 2024 - Meeting cancelled
* May 7, 2024 - [Recording](https://drive.google.com/file/d/1jcMGuS8pONa_5aXQfJ8W8sG5yKbUYwVo)
* Apr 2, 2024 - [Recording](https://drive.google.com/file/d/1e6PhL0qhGFnim8eC1IfZ2DRudFkpPoxf)
* Feb 6, 2024 - [Recording](https://www.youtube.com/watch?v=Sq8siRAUci0)
* Jan 9, 2024 - [Recording](https://www.youtube.com/watch?v=OLM9r_A6O-o) - [Profile release process](https://drive.google.com/file/d/115YDhoKFUQCiAa7a1ns5OPllAZHv0oAO)
* Dec 5, 2023 - [Recording](https://www.youtube.com/watch?v=ufyxbP4NAyM)
* Nov 7, 2023 - [Recording](https://www.youtube.com/watch?v=Wa_2xbvVLkg)
* Oct 3, 2023 - [Recording](https://www.youtube.com/watch?v=OVqEjcv8DiI)
* Sept 5, 2023 - Meeting cancelled
* Aug 1, 2023 - [Recording](https://www.youtube.com/watch?v=ODarcNMnxDw) - [Ethernet Switch Mgmt Usage Guide](https://drive.google.com/file/d/1_HLBJOvuvwtJBwP5PF4KrvShzYDStPVV)
* July, 4, 2023 - No Meeting - US holiday 
* June 6, 2023 - [Recording](https://www.youtube.com/watch?v=WN8M5NBIctc) - [Baseline Mgmt v1.1 Usage Guide](https://drive.google.com/file/d/1gVaEInlaMZ6Z9phw0HYJXUC2cn3EnrR3)
* May 2, 2023 - [Recording](https://www.youtube.com/watch?v=oqycfGRoN8I) - [Profile update process](https://drive.google.com/file/d/15ttqujtULmtMV8bPmFo54vvt7RYFTizT)