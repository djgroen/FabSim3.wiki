# FabSim3 Dev Team Telco (27 January)

### Reports

* EasyVVUQ :
	* jupyter notebook example for EasyVVUQ
	* share it with WP3 or Vecma all
	* resolve bugs/issues on EasyVVUQ
	* surrogate model for EasyVVUQ

* FabSim3 :
	* Turing workshop tutorial
	* FabSim3 plugin for fabmogp

* alpha user feedback :
	* 11 responses
	* most users install and use applications
 
### Decisions
* use Cisco Webex as defult platform for meetings
* FabSim3 papder : Hamid & Derek
* Poznan Hackathon :
	* prepare technical M18 review
	* discuss on M18 review structure

* M18 review :
	* prepare 1/2 applications for demonstration 
	* 4 main tutorials : 30 minutes for each app 
	* Migration app : highlight validation  
	* Fusion app : highlight integration with EasyVVUQ

# FabSim3 Dev Team Telco (13 January)
### Reports
* Jalal :
	* reports on new features added to EasyVVUQ
* Hamid & Derek:
	* reports on FabSim3 
* All :
	* discuss on Poznan Hackathon 12-14 February 2020

### Decisions
* Derek :
	* the technical session on Turing workshop : Derek

# FabSim3 Dev Team Telco (2 December)
### Reports
* Nicolas :
	* Resolve some issues
	* Updates the FabSim3 repo with last changes
	* Hamid : Fix PEP8 issues

### Decisions for the M18 release
* FabSim3 M18 release manager : Hamid
* EasyVVUQ M18 release manager : Robbin
* QCG M18 release manager : Tomek
* Update VECMA website : Xuanye
* Update user questionnaire : Derek

# FabSim3 Dev Team Telco (18 November)

### Decisions
* Robbin : 
	* works on application papers

* Vytautas : dicuss about Dask
	* implementation assumption : run continuously, should not be interrupted
	* restriction : firewall between compute node and login node

* Derek :
	* discuss on Dask integration with QCG-PJ
	* FabSim+Dask integration for VECMA and HiDALGO context
	* EasyVVUQ : working on small projects until M18, two main developer will leave the project (david left, Robbin will leave until Jan 2020)

* Nicolas : 
	* presents slides on FabSim3 scalability
	* issues :
       	* some jobs in parallel mode did not submitted on the remote machine
       	* scalability decrease with 1,000 samples

### Actions:
* For M18 : find an alternative solution for evasyVVUQ development


# FabSim3 Dev Team Telco (4 November)
* Nicolas : 
	* reports on improving the scalability for ensemble jobs
	* new job submission strategy by multi-thread parallelization
	* change local thread variable for handling temporary folder
	* speed up depends on number of thread
	* issue : 8 threads ssh problem on VM 
* Vytautas :
	* suggest to nicolas use Dask campain for parallization
	* FabSim3 integration with Dask
	* EasyVVUQ+Dask uses interactive job submission with open ssh tunel 
	* suggestion on using [sphinx-apidoc](https://www.sphinx-doc.org/en/master/man/sphinx-apidoc.html) for EasyVVUQ/FabSim3 documentation  
 
* Hamid : 
	* Stan Pamela confirm that he will start implementing his application with VECMA
	* reports on FabSim3 current development
* Tasks :
	* Nicolas : run large scale tests 


# FabSim3 Dev Team Telco (21 October)
* Diana : Report on FabFlee integration with EasyVVUQ
* Hamid : Report on FabSim3 scalability 
* update on EasyVVUQ functionalities by Jalal:
	* Resolve some issues raised  by Jalal : thanks for QCG team 
	* there are some issue with working directories when you submit parallel QCGPG+EasyVVUQ jobs, Jalal raised an issue for that
	* working on more tests using fusion model with more samples
	* reports on collaboration with Jonathan from Chaospy (Toolbox for performing uncertainty quantification)
 

* Tasks :
	* Hamid : asked  Stan Pamela about his application progress




# FabSim3 Dev Team Telco (14 August)


* Hamid : Report on FabSim3 progress
* Robin : Report on EasyVVUQ progress
* update on FabSim3 functionalities
  * progress report by Hamid

* update on EasyVVUQ functionalities
  * progress report by Robin
  * the sampling and DB issues with large number of samples is already solved
  * Jalal : working on benchmark testing : monte carlo approach

### Decisions for the M15 release
* #### The alpha user questionnaire
    *  update the current tutorials according the current status of software and application
    *  add new sections/tests for each tutorial where is applicable based on the new functionalities
* #### VECMA tutorials
    *  Robin : there are 3 additional tutorials for EasyVVUQ, currently located in the sub-branches and they will be added into the main branch after 
* #### M15 pre-release
    *  add migration application tutorial based on EasyVVUQ+FabSim3 integration
    * do we have new applications, and should be added in the VECMAtk tutorials ?? e.g., Migration app + EasyVVUQ


# FabSim3 Dev Team Telco (17 July)
* Decision:
  * adding new tests for FabSim3 with Travis-CI (asked Vytautas).

## Tasks
* Nicolas : check the PilotJob installation with Python3.7.3 on remote machine.
* Hamid : Circulate an email about the Hackathon to all FabSim3, QCG, and EasyVVUQ dev teams, the main idea is to see who will be interested to join, and what should be focused on this Hackathon.
* Hamid : develop the first version of the Logger module for FabSim3, ask Derek to test it




# FabSim3 Dev Team Telco (3 July)
## Decisions for the M15 release
* We want:
  * More complete integration tests.
  * Controllable verbosity (using the Logger module).
  * to support a new plugin (alya).
  * develop a better Python interface for launching FabSim commands.
  * better test and streamline the pilot job implementation.
  * improve the performance / scalability for ensemble and pilot job executions.
  * to organize a Hackathon to boost plugin andpresents slides on FabSim3 scalability core development.

## Tasks
* Derek to raise GitHub issues in line with the M15 ambitions above.
* Nicholas to create an issue focused on the scalability improvements.

# FabSim3 Dev Team Telco (15 May)
## Decisions
* Static QCG Pilot Job Manager support officially planned for M12.
  * Will focus on 4 examples for end-to-end tutorials: Fusion, migration, materials and ocean modelling.
* Derek = tutorial manager, Hamid+Robin are code managers, Vytautas will be testing czar as before.

## Actions
* Hamid: Circulate installation documentation for QCG Client + FabSim3 using Singularity.
  * All: Check this and form an opinion as to how widely we want to promote this approach.
* Derek: Draft end-to-end tutorial for SC example.
* Robbie: Draft end-to-end tutorial for FabMD + EasyVVUQ.
* Hamid: Test mechanisms to automate the installation of PJM on remote machines.
* Derek and Hamid: update alpha user questionnaire.
* Vytautas: flag up requests for additional essential tests. Make integration tests for tutorials where the draft has been made.

## Goals
* VECMAtk Software M12 release June 13th.

## Notes
* Vytas: Prototype integration of FabSim3 with DASK Job Queue. -> pushed back to after M12.
* Draft M12 release task list can be found here: https://github.com/djgroen/FabSim3/wiki/VECMAtk-Release-Task-List


# FabSim3 Dev Team Telco (1 May)
## Decisions
* Static QCG Pilot Job Manager support officially planned for M12.
* Support for dynamic HMM pilot job scenario to be discussed, and in consideration.
* Will focus on 4 examples for end-to-end tutorials: IPP 1D example, FabFlee example, Stoch. Collocation, FabMD+EasyVVUQ.
* Derek = tutorial manager, Hamid+Robin are code managers, Vytautas will be testing czar as before.

## Actions
* Hamid: Circulate installation documentation for QCG Client + FabSim3 using Singularity.
  * All: Check this and form an opinion as to how widely we want to promote this approach.
* Vytas: Prototype integration of FabSim3 with DASK Job Queue.
* Robin: Design end-to-end tutorial for Jalal's use case (with Jalal).
* Derek + Wouter(?): Design end-to-end tutorial for SC example.
* Robbie: Design end-to-end tutorial for FabMD + EasyVVUQ.
* WP6 crew: Plan M12 web page and dissemination activities.
* Hamid: Test mechanisms to automate the installation of PJM on remote machines.
* See AHM topics for other actions.

## Goals
* VECMAtk Software M12 release June 13th.

## Notes
* Nicholas tested FabSim3 and EasyVVUQ, and was generally satisfied with the documentation provided.
* Draft M12 release task list can be found here: https://github.com/djgroen/FabSim3/wiki/VECMAtk-Release-Task-List

# FabSim3 Dev Team Telco (10 April)
## Decisions
* Static QCG Pilot Job Manager support officially planned for M12.
* Support for dynamic HMM pilot job scenario to be discussed, and in consideration.
* Need strong docs+examples for M9 functionalities and UQP examples.
* Will focus on 4 examples for end-to-end tutorials: IPP 1D example, FabFlee example, Stoch. Collocation, FabMD+EasyVVUQ.
* 50/50 effort on tech dev and documentation effort for M12 release.
* Next meeting: May 1st

## Actions
* Derek: Update procedure to ensure a-user questionnaire is duplicated, and clarify description for alpha users.
* Hamid: Circulate installation documentation for QCG Client using Singularity.
  * All: Check this and form an opinion as to how widely we want to promote this approach.
* Vytas: Prototype integration of FabSim3 with DASK Job Queue.
* Nicholas: Test out EasyVVUQ and other VECMAtk components, and raised detailed documentation requests where gaps are found.
* Robin: Design end-to-end tutorial for Jalal's use case (with Jalal).
* Hamid + Derek: Design end-to-end tutorial for FabFlee.
* Derek + Wouter(?): Design end-to-end tutorial for SC example.
* Robbie: Design end-to-end tutorial for FabMD + EasyVVUQ.
* Derek and Xuanye: Plan M12 release web page with Hugh, and propose solution to the difficulties alpha users have in finding the right documentation (e.g. curating it on a single web page).
* Derek: Revise and submit VECMAtk paper.
* Nicolas + Hamid: Establish mechanisms to automate the installation of PJM on remote machines.

## Goals
* VECMAtk Software M12 release June ~14th.

## Notes

# FabSim3 Dev Team Telco (27 March)
## Decisions
* Static QCG Pilot Job Manager support officially planned for M12.
* Support for dynamic HMM pilot job scenario to be discussed, and in consideration.

## Actions
* Derek: Update procedure to ensure a-user questionnaire is duplicated.
* Xuanye: remind alpha users to fill in form within the next week.
* Derek and Xuanye: Decide on approach for M12 release web page (Github page?). (issue needed)
* Derek: Revise VECMAtk paper.
* All: check revised VECMAtk paper.
* Nicolas: Add machine definitions (and template if applicable) for Genji to default machines.yml file. (issue needed)
* Nicolas: Fill in alpha user feedback form.
* Nicolas + Hamid: Establish mechanisms to automate the installation of PJM on remote machines. (issue needed)

## Goals
* VECMAtk Software M12 release June ~14th.

## Notes
* Nicolas has been able successfully use FabSim3, EasyVVUQ and the Pilot Job Manager on the Genji supercomputer.

# FabSim3 Dev Team Telco (13 March)
## Decisions

## Actions
* Hamid and Robbie: Coordinate and do M9 release
* All: check and fix documentation where possible.
* Robbie: add EasyVVUQ notes to Release Notes.
* Robbie + Hamid: ensure links to release are present on vecma-project GitHub and VECMA wiki.
* Hamid: Tag M9 FabSim3 release (v0.9).
* Robin: Tag M9 EasyVVUQ release.
* Peter + Xuanye: Announce M9 release and alpha testing questionnaire.


## Goals
* VECMAtk Software M9 release to be done tomorrow.

## Notes


# FabSim3 Dev Team Telco (6 March)
## Decisions

## Actions
* Hamid: check github issues and close where possible.
* Hamid: Write release notes for each component, using the format adopted for previous releases and cross-linking to other component releases. For an example, see here: https://github.com/djgroen/FabSim3/releases/tag/v0.6 .
* Vytautas: Test FabSim3 Docker and Singularity image files, report any issue or suggestion on them to Hamid
* Robert: Contact PSNC about QCG inclusion in release
* Robert: Update Alpha User Questionnaire on Google Drive. Please reorganize it rather than just extend it, as all users should be able to test the toolkit in a short time span. 
* Xuanye and Peter: Circulate a release pre-announcement e-mail across the consortium, using the format used for previous releases.
* Derek: Check documentation.

## Goals
* VECMAtk Software M9 release to be done on March **14th** 

## Notes

# FabSim3 Dev Team Telco (26 February)
## Decisions

## Actions
* Hamid : check github issues and close where possible
* Hamid : create a Slack group for FabSim Dev internal communication
* Vytautas : Test FabSim3 Docker and Singularity image files, report any issue or suggestion on them to Hamid
* Derek : Documents steps needed to do M9 release ( ask Xuanye to review)
* Robert : Check alpha users feedback and raise urgent fixes
* Robbie : appoint release coordinator @UCL

## Goals
* VECMAtk Software M9 release to be done on March **14th** 

## Notes
* Direct invitation for future event  
* Next Meeting : March 6th @ 12:45

# FabSim3 Dev Team Telco (30 January)

## Decisions
* Internal Bootcamp will take place on February 13-14th, venue at Brunel. Priority will be to address AUCs.
* Vytautas (core) and Robbie (user/integration support) will shift some of their effort to support EasyVVUQ development.
* M9 release to be done by Hamid + Robin and/or Dave (Derek has a very high teaching load in this period).
* Alpha user feedback will be incorporated from mid February onwards. 

## Actions (descending priority)
* Hamid: complete and document QCG - FabSim integration (`fab qcg submit_job`).
* Hamid: document containerization for users. 
* Hamid: Lead D3.1 writeup
* Hamid: create install script for QCG client.
  * Derek: test this.
* Derek and Robin: Lead ICCS paper writeup. Send an updated version to Peter on February 6th.
* ALL: respond promptly to requests for the ICCS paper and D3.1.
* Derek: document release procedure.
* Robin: prepare boot camp.
* Robbie: Think about what additional functionalities he would like to see in FabSim3 on the short term.

## Goals
* ICCS paper deadline: submittable version by 26-1-2019.
* VECMAtk M9 release date: mid March 2019.

## Notes

# FabSim3 Dev Team Telco (16 January)

## Decisions
* FabSim3 will be fully open development going forward.
* Bootcamp will take place on February 13-14th, venue TBC.

## Actions (descending priority)
* Derek: Make repo public.
* Derek: ask Xuanye for an alpha user reminder e-mail.
* ALL: contribute to ICCS paper as requested by Robin and Dave.
* ALL: prod alpha users to give their feedback, if they have not done so by 17-1-2019.
* Derek: clarify exact venue for bootcamp.
* Hamid: do the other local arrangements for the bootcamp (e.g. room-booking, dinner arrangement, logistics e-mail). Derek will provide input as needed.
* ALL: arrange attendance for bootcamp, once the venue is known.
* Robbie + Derek: Make FabSim3 work with different SSH ports.
* ALL: work on existing FabSim3 issues, and finalize/close them where possible.
* Vytautas: check pull req.
* Robin/Robbie: check other req.
* ALL: examine AUCs, and attempt to address additional AUCs if time permits.

## Goals
* ICCS paper deadline: submittable version by 26-1-2019.
* VECMAtk M9 release date: mid March 2019.

## Notes
* First telco since Dec 6th, due to winter break.

# FabSim3 Dev Team Fast Telco (6 December)

## Notes and Actions
* Last ditch tasks towards M6 release:
  * EasyVVUQ: add Documentation, update alpha user questionnaire.
  * Robbie:write documentation for Gromacs / Carthesius stuff.
  * Derek: write documentation for ensemble execution.
  * Vytas: Vytautas to create documentation for Alpha Users on the Wiki.
  * Derek: Address additional AUCs for FabSim3.
  * Add someone from Brunel to EasyVVUQ dev team (Diana).

## Decision
* In regards to Pilot job, we will seek to establish a two-pronged approach, using QCG Pilot and Radical Pilot as two complementing alternatives. This is to be worked out further in subsequent discussions.

# FabSim3 Dev Team Telco (21 November)

## Notes
* Next FabSim3 Dev Team telco will take place on Thursday December 6th at noon GMT (1PM CET).
* The next relevant VECMA meetings are Applications+UQ in Munich (28-29 Nov), consortium meeting in Munich (4 Dec) and V&V meeting at Brunel (10-11 Dec).

## Actions (Deadline = date of next meeting)
* Robin to work with IPP people to clarify their AUCs, and split them if needed.
* Robin and Derek to write a first version of the VECMAtk ICCS paper.
* Robin to enable use of FabSim3 on Carthesius (#59).
* Derek to incorporate ensemble sweep over directories (#53)
* Derek to review the AUCs from Diana, aiming to support at least on them for M6.
* Derek to pull in PEP8 changes.
* Derek to remove FabGromacs plugin.
* Robbie to add examples and documentation to FabMD.
* Robbie and Vytautas to attempt to incorporate integration testing for FabMD (using the FabSim3 testing infrastructure).
* Vytautas to create documentation for Alpha Users on the Wiki.
* Vytautas to do code reviews and pull req merges.
* James to submit a new AUC.

## Actions (unassigned)
* Make example documentation more complete.
* Clearly articulate the selling points of FabSim3.

## Decisions
* Wouter Edeling from CWI likely to become the next alpha user, but not confirmed for M6 at this time.

# VECMAtk Telco (7 November)

## Notes
* Just to be clear. The next relevant VECMA meetings are Applications+UQ in Munich (28-29 Nov), consortium meeting in Munich (4 Dec) and V&V meeting at Brunel (10-11 Dec).

## Actions (Deadline = date of next meeting)
* Robin to enable use of FabSim3 on Carthesius.
* Robbie to enhance FabMD plugin with Gromacs support, and raise design and technical matter as GitHub issues in the FabMD repository.
  * Derek + UCL'ers to provide ideas and advice on the issues raised by Robbie.
* Derek to remove FabGromacs plugin, in favour of using FabMD instead.
* Derek to approach CWI for identifying an additional alpha user.
* Derek to circulate multiscale review paper.
* ALL to propose AUCs we wish to support for the M6 release. Candidates include:
  * HMM-related AUC.
  * 1 AUC from James
  * 1 AUC from Katya
  * 1 AUC from Diana
  * Robin to nominate one AUC from IPP,CWI or UvA.
* Vytas to contact Jalal about alpha user testing. (high prio)
* Vytas to introduce PEP8 checker, and fix the code accordingly. (low prio)
* Vytas to raise a ticket for making a setup.py for FabSim3. (low prio)

### Actions for Alpha Users
* Katya to draft an AUC (Robbie helps, may use ensemble_uq as a starting point)
* James to draft an AUC (Derek helps, may be "emergent" from James' everyday use?)

## Actions (unassigned)
* Provide a document explaining the alpha user definition and processes.
* Resolve major issues raised by Alpha users:
  * Make example documentation more complete.
  * Clearly articulate the selling points of FabSim3
  * Katya's pending points (see minutes 17/18 October for details below):
    * 2,3: to be addressed by Derek and Robbie (see action above about NAMD plugin).
    * 4: to be addressed by Maxime. 

## Decisions
* CHANGE IN DECISION: All MD codes will be covered by a single "FabMD" plugin for the time being.
* We will add one more alpha user (from one of the partners not involved yet) prior to the end of the year.
* `Eye of VECMA` Dev team to be established, focusing on output visualization from ensemble runs & aiming to start in Feb 2019.

## Goals
* M6 release currently aimed for mid-December.

# VECMAtk Telco (24 October)

### Agenda (modified from default due to avalanche of tasks from previous meeting)
1. Update on alpha users
2. Go through the actions.
3. AUC progress.
4. Katya's input / adding NAMD to FabSim3.
5. Adding setup.py file for FabSim3.
6. Coding practises and testing.
7. AOB - PEP8 checker: https://pypi.org/project/pytest-pep8/

## Notes
* AUC close to being met, only one issue remaining with machine-specific variables.
* Paul in the process of identifying benchmark (low priority).

## Actions
* Derek and Robbie to arrange meeting with Katya.
* Derek and Robbie consider the setup/design of a NAMD plugin to address Katya's comments.
* Maxime to make example for FabSim3 to perform data processing (define AUC).
* ~~Vytas to make a wiki page for establishing coding and testing practices. (highest prio)~~
* Vytas to introduce PEP8 checker, and fix the code accordingly. (high prio)
* Vytas to contact Jalal about alpha user testing. (medium prio)
* Vytas to raise a ticket for making a setup.py for FabSim3. (low prio)
* Robbie to rebrand FabMD to FabLAMMPS.

## Actions (unassigned)
* Provide a document explaining the alpha user definition and processes.
* Resolve major issues raised by Alpha users:
 * Make example documentation more complete.
 * Ensure proper access to FabMD repo/code. (Robbie)
 * Clearly articulate the selling points of FabSim3
 * Katya's points (see minutes last meeting for details below):
  * 1: Enable use of FabSim on Cartesius.
  * 2,3: to be addressed by Derek and Robbie (see action above about NAMD plugin).
  * 4: to be addressed by Maxime. 
  * 5: many features are not there yet, so we aim to address this later (perhaps raise an issue in regards to this point?)

## Decisions
* No more alpha users before end 2018.
* NAMD will require a separate plugin.

## Goals
* Roadmap finalized end of the month
* M6 release currently aimed for mid-December.

# VECMAtk Dev Meeting (17 & 18 October)
Based on the notes that Derek took:

## Notes
* AUCs can be addressed in different ways:
 * May be addressed according to the developers (level 1)
 * May be addressed according to the user/owner of the AUC (level 2)
 * Addressed & evidence of production use within VECMA (level 3)
 * Addressed & evidence of production use outside VECMA (level 4)
 * Tested under the CI framework (+)
* Feature requests include:
 * Make VECMAtk sw installable using distutils (`pip3 install fabsim`)
 * Add way more tests (we aim for one for every new function).

## Decisions
* Assign roles in the dev team as follows:
 * Lead: Derek
 * Testing Lead: Vytautas
 * Release Managed M6: Apostolos (communications) + 1 person to be chosen.
* Code reviewing will be decentralized, but updates should go via pull requests and branches.
* Assign alpha users to individual developers (DG updated Google sheet for this).
 * Devs need to raise an issue for every relevant interaction they have with alpha users.
 * Every alpha user should define at least one AUC.
 * Alpha users will perform a range of basic tests (stopping on errors/failures) and then try to address their own AUCs.
* Prioritize user support (50%) over new features (20), robustness/testing (20) and integrations with other tools (10).
* Add EasyVVUQ dev team to list (done now).

## Actions
* Address the Ensemble_UQ use case [lv 2]. (Maxime, Robin)
* Rebrand FabMD to FabLAMMPS (Robbie)
* Make a road map + progress report. (Derek + Xuanye)
* Provide a document explaining the alpha user definition and processes.
* Write a coding practice guideline:
 * Favour in-program documentation over separate documents.
* Resolve major issues raised by Alpha users:
 * Make example documentation more complete.
 * Ensure proper access to FabMD repo/code. (Robbie)
 * Clearly articulate the selling points of FabSim3
 * Katya's points:
  * Enable use of FabSim on Cartesius.
  * Clarification on how to set up directories for an ensemble of GROMACS production simulations within FabBioMD.  I am assuming it is similar to the namd_toy_model example, where the GROMACS run input files (which are passed to gmx mdrun) for an ensemble of production simulations are all placed in the sim_confs subdirectory, and everything else can be placed in the build subdirectory. Where would the output go? Would they all go in one subdirectory or would they be split into groups i.e. energy files, full trajectories, compressed trajectories, checkpoint files etc.. 
  * A couple of examples of how to run common GROMACS analysis modules to extract important data from a group of trajectory/energy files simultaneously (if possible) For example gmx distance and gmx energy, both of which prompt the user to interactively select atom indexes and the desired output. 
  * A guide on using FabSim for data processing. Say I have a series of bash scrips that I run sequentially, in order to get the data from each replica in the right shape for UQ. Due to the large size of these data files, these can take a long time to execute on my laptop. Is there way I can use FabSim to automate the execution of these scripts on a group of data files, on a remote host (e.g. ARCHER or Cartesius). 
  * More documentation on using FabSim for UQ. Performing bootstrap error estimation on my data is another very time-consuming process, which I would prefer to perform on a remote host in a more automated fashion. 

## Goals
* See Roadmap document :).

# 10-10-2018

## Notes
* Several people absent today.
* In regards to the User Testing Process, ideas to change it include:
 * assign responsible devs.
 * assign users to individual developers.
 * increase frequency of testing.
 * open up user list for free applicants.
 * organize events to increase user uptake.
* Question: have we addressed our first AUC?
## Decisions
* VECMAtk meeting schedule will be revised to have discussions in the morning, and work/dev in the afternoon (matching Peter's availability in mornings).
* We will ensure to have two alpha users present (Diana from Brunel + 1 from UCL).
## Actions (Deadline = date of next meeting)
* Derek to revise agenda for next week's meeting.
## Goals
* Software M6 release to be around the end of the year.
* Make an earlier bugfix release once concerns from alpha users have been addressed.

# 26-09-2018

(no notes, as this meeting was exclusively release-oriented)

# 12-09-2018

## Notes
* An external user may collaborate with VECMA at an early stage (through David Wright @ UCL).
* Vytautas and Peter are away this meeting, Paul attended partially due to internet problems.
## Decisions
* Face to Face meeting planned at 17-18 October in London. Programme to be determined, but we will aim for a 10AM-6PM schedule on the 17th, and a 10AM-4PM schedule on the 18th, so that Vytautas and Paul can manage the trip with just a 1-night stay if they wish to do so. The meeting will be mostly on doing development, with a 1-2 hour planning session towards the start. Dinner will be arranged by Apostolos on Day 1.
* Robin to temporarily be put fully on Fast-Track VVUQ, to kickstart that team again after the summer holidays.
* Design doc generally well received. Will need some extension but no fundamental revision.
* Apostolos and Xuanye are invited to sit in on the meetings, when they wish to do so.
## Actions (Deadline = date of next meeting)
* Vytautas, Paul and Maxime to test the correct working of Travis-CI with FabSim3 (REQUIRED FOR RELEASE).
* Vytautas, Paul and Maxime to test the correct working of pytest with FabSim3 and document it briefly (REQUIRED FOR RELEASE).
* Robbie to make FabMD run_ensemble example (REQUIRED FOR RELEASE).
* Derek to make FabDummy run_ensemble example (REQUIRED FOR RELEASE). 
* Robbie to create a GitHub issue on how to program syntax error messages in typing fabsim commands.
* Paul to create a GitHub issue documenting the difficulties he experiences in setting up FabSim3 on Bull systems.
* Derek to finalize issue #38 and complete #42.
## Goals
* Software M3 release to be done on September **26th** (date may be moved forwards if requirements are met earlier).

# 29-08-2018

## Notes
* CWI added an AUC on stochastic collocation, but no other major new requirements have emerged.
* EasyVVUQ created a parameter sweep “UQP”, tested with toy model.
## Decisions
* Derek to again make proper minutes going forward.
* Dev Team will not be split: instead we keep Chris on standby for the time being to keep the size constrained (Chris, let us know if you do want to perform active development).
* Meetings to move from Skype to WebEx, for better reliability. Time remains the same (Every other Wednesday at 12:45 BST/13:45 CEST).
## Actions (Deadline = date of next meeting)
* Derek to prune/finalize open GitHub issues.
* Vytautas to set up basic CI (with Paul).
* Paul to set up basic pytest suite (with Vytas).
* Derek to meet with Robin to discuss integration with Easyvvuq on 12/9.
* Derek and Robbie to implement ensemble executions, being able to run a subset, and more if needed, OR a way of collating the results and linking it back. (testable version by 20th September)
* Derek to make a FabSim3 design doc in preparation for the M3 release.
* Peter + new Admin to make a Doodle poll for a face-to-face meeting in mid October (at Brunel or UCL).
* Peter + new Admin to set up a recurring Webex time slot for subsequent meetings.
## Goals
* Software M3 release to be done on September 20th (will make a corresponding milestone).