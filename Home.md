# Introduction:
I automate a lot of things with Powershell.  One of those things is setting up new Microsoft SQL servers.  For the most part, I had everything automated, except for changing local group policy user rights.  More specifically, the "perform volume maintenance" right.  After not finding a Microsoft managed Powershell solution for this, I decided to write a wrapper around Secedit.exe to finalize my automation tasks.

The initial release of this module focuses on well known user right assignments.  It's my hope to expand this over time to include all user right assignments, and to also break out into other areas of local GPO.  

# How this module will be used:
This module will be used for anything related to Local Group Policy Object administration.  

# How the versioning works:

**Magor version:**
I will only increment the major version if there are breaking changes in this module.

**Minor version:**
I will only increment the minor version if there are new features.  New features could be anything from new functions, to something as small as adding a parameter.

**Revision version:**
This will only be incremented when there are bug fixes, spelling fixes, or even performance improvements.  

# How to retrieve this module:
The easiest way to access this module is to retrieve it from the Powershell public repository.  Fire up Powershell, and run the following commands depending on which action you attempting to perform.

To install or update all my modules, use the following:

**Install Module:**
`Install-Module -Name ECS.All`

**Upgrade and existing module:**
`Update-Module -Name ECS.All`

If you only want to install this module or update this module, use the following:

**Install Module:**
`Install-Module -Name ECS.LocalGPO`

**Upgrade and existing module:**
`Update-Module -Name ECS.LocalGPO`

# Contributions:
Presuming someone wants to help make this module better, by all means it's appreciated.    Feel free to submit a pull request, and if everything checks out, I'll commit it, and also provide credit for your contributions.