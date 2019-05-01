# Introduction

This document describes the tasks required to perform a VECMAtk release.

# Release tasks for M12 major release

May 1st:
* Appoint tutorial manager.
* Appoint website manager.
* Appoint dissemination manager.
* Appoint two code release managers (ideally two people from two different institutions, and involved with at least two different components).
* Appoint testing czar (Vytautas)
* List features to incorporate.
* List planned example scenarios.
* Assign open issues to next release Milestone if important (create a new milestone if it's not there).

May 15th:
* Decide on technical features to include, with input from the consortium.
* Ensure all proposed features will have been tested by others when the release takes place.
* Update Alpha User Questionnaire on Google Drive. This involves the following:
  * Duplicate the existing questionnaire.
  * Reorganize the questionnaire, minimizing added length, as all users should be able to test the toolkit in a short time span.
May 22nd:
* Finish draft tutorials and examples. (led by _tutorial manager_)
* Report on testing status and raise issues to improve coverage. (_testing czar_)

May 29th:
* Tag a release candidate for alpha user testing. (_code release manager_)
* Send questionnaire to Alpha users, and ask them to test the new release (_tutorial manager_) within the next week.

June 5th:
* Circulate a release pre-announcement e-mail across the consortium, using the format used for previous releases.
* Chase alpha users for feedback, and incorporate changes to accommodate it.

June 12th
* Tag release versions of all VECMAtk components on GitHub (e.g., FabSim3, EasyVVUQ). 
* Write release notes for each component, using the format adopted for previous releases and cross-linking to other component releases. For an example, see here: https://github.com/djgroen/FabSim3/releases/tag/v0.6 . 

June 13th
* Circulate a release announcement e-mail across the consortium (vecma-all), using the format used for previous releases. (_website manager_)
* Disseminate the release as widely as possible (_dissemination manager_)


# Release tasks for a minor release

One month before release
* Appoint code release managers (ideally two people from two different institutions, and involved with at least two different components).
* Assign open issues to next release Milestone if important (create a new milestone if it's not there).

Two weeks before release
* Decide on technical features to include.
* Ensure all proposed features will have been tested by others when the release takes place.

One week before release
* Update Alpha User Questionnaire on Google Drive. This involves the following:
  * Duplicate the existing questionnaire.
  * Reorganize the questionnaire, minimizing added length, as all users should be able to test the toolkit in a short time span.
* Circulate a release pre-announcement e-mail across the consortium, using the format used for previous releases.

Release day
* Tag release versions of all VECMAtk components on GitHub (e.g., FabSim3, EasyVVUQ). Derek and David/Robin.
* Write release notes for each component, using the format adopted for previous releases and cross-linking to other component releases. For an example, see here: https://github.com/djgroen/FabSim3/releases/tag/v0.6 . Hamid.
* Circulate a release announcement e-mail across the consortium (vecma-all), using the format used for previous releases. Xuanye and Peter.

Up to one week after release day
* Announce release on VECMA website and through major dissemination channels (Xuanye).
* Send questionnaire to Alpha users, and ask them to test the new release (Robbie).

Up to one month after release day
* (prior to this) remind alpha users to test the toolkit and fill in the questionnaire.
* Gather feedback from alpha users, and use this to guide developments for the next release.
* Close release milestone.