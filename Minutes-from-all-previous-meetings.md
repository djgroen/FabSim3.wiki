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