Work-flow concerning issues for InternetNL:
- Milestone version should be agreed upon by main stakeholders (people taking up issues and managing the project);
  - issues cannot be moved to later milestones without at least informing project manager and other developers;
  - issues cannot be moved to current milestone without at least informing developers;
- Make sure user names, domain names, IP numbers and so on are stripped from original report when creating issues;
  - When such information is needed for an issue, refer in the issue to the email (date/time, sender and possibly subject.
- Only developers, project managers and steering committee members may create issues;
- Assignee set by developers;
- Do not work on issues until:
  - Assignee has been set to developer;
  - In case of any significant amount of work, is agreed upon by account holder (Steering committee or NLnet Labs for development on own cost);
- Issues that are done in development and have been placed on dev test environment ready to be review are indicated by the on-dev label and contain the right milestone version.  To be closed after agreement of steering committee within two regular meetings.
- Issues may be reopened by testers, and must be accompanied with the reasoning for opening;
- Questions are not entered as issues.  As soon as it looks like a change, bug or particularity of the system that is no longer specific to a user then it should immediately be promoted to issues;
- Language used on site should be English.

The following meta milestones are defined for InternetNL issues:
- scope:   issues that are targeted for the next release that still needs to be started.
- backlog: issues that have not actually been planned, but are candidates for a near release.
- icebox:  issues that may be relevant, but because of reasons have no priority at the moment.
- outdate: issues that are to be closed soon because of lack of interest, or other intrinsic problems

Other milestones are either (more-or-less) finalized milestones or in case of the last milestone, the current milestone being worked upon.   E.g. v4 indicates milestone for version 4.  Version numbers for InternetNL are integer numbers.  In case of a patched/intermediate release, no minor version number is used (e.g. 4.1) but instead
current work is halted and a quick (max two week) sprint is made to address the few issues that are patched in
between, where the original issues are moved to the next milestone (e.g. v5) upon releasing the intermediate
release.
This works because the intermediate releases only occur once or twice and are really short.  And because end-users
and management aren't that involved in the versioning scheme.
