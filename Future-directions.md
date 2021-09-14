# Program Manager `v0.5-beta`
_Problem to solve: Given the player a greater sense of control and progression as reputation level goes up._

* Overall KSC Operations
  * Level of difficulty: Max(Renown level, Mission Control level).
  * Priority setting:
    * Reputation building: Media Blitzes are prioritized
      * Each crew are told to go on Media Blitzes during a campaign.
      * Likelihood of medial blitzes doubled.
    * Production: acceleration is prioritized
      * All scientists and engineers have 2X likelihood to be accelerating program.
    * Capacity building: Mentorship, study leaves, reconciliation, moral building. 
      * Pilots are biased to scout, and fundraise.
      * Engineers and Scientist are less likely to be accelerating KSC (and thus do anything else).
    * Implementation
      * `ProgramPriority.REPUTATION`, `ProgramPriority.PRODUCTION`, `ProgramPriority.CAPACITY`
      * HiddenModel `FilterReputation`, `FilterProduction` and `FilterCapacity`
* Program Manager position
  * Who: Any crew member of Effectiveness at least as high as KSC difficulty level.
  * default: A generic kerbal of level equal to the KSC difficulty.   
  * Note: +/- 1 indicate a Max(1,5%) * renown level.
  * Perks:
    * Pilot: -1 R&D, +1 VAB.
    * Scientists: 1 pt in R&D complex
    * Engineers: 1 pt in VAB
  * In Control check
    * Success enables:
      * told what to do on individuals
      * priority setting
      * inspiring => contentment increment
      * genial => collaborations
      * `HiddenModel.FilterInControl()`
    * Failure causes:
      * -1 on VAB/R&D
      * scrapper => discontent++
      * `HiddenModel.FilterUnControlled()`
* AI/assistance
  * Unspent funds notification
  * Inefficient reputation earnings
  * Morale problems.
  * Overly long R&D queue.
  * Attach contracts/build queue to media event to automate targets and timing.

# Better media events
Problem: Lower gambling/excitement in mid game onward.
* Treat `LOW PROFILE` as stealth operation mode by default.

* Less micromanagement for media events
  * Attach build items to events to auto-invite.
  * Attach Contracts to events to auto-set `mediaOpsTarget`
  * Attach tech nodes to media events to build hype with new tech.

# Opportunity: Integrating with the RP1 experience
* Review/adjust reputation rewards for RP1
* Refine experience and levels to make more sense in RP1
* Have reputation plotted on the analytics site
* Media/PR focused contracts for RP1

# Better language generation
Problem: Make micro-stories less repetitive 
Solution: Using combinatorial expansion and kerbal story arcs.
* flexible `[cause]` expansion. `v0.4.7-beta`
* conditional elements to items.
* crew member story arcs by storing story elements internally.
* Ability to create or edit stories by the player for storytelling purpose.
  * Keeping in mind that micro-stories are deleted based on their level of importance.

# RP-1 context aware crew traits
Problem: Enhance RP-1 replayability 
Solution: ...with in-game biases creating a different progression path
* Passions and peeves
  * Conditional KSC impact (+ or -) based on what is in the build/R&D queue.
    * Mild: +/- discontent
    * Medium: +/- upgrade point equivalent
    * Severe: Refusal to work, consider quitting.
  * Pilot: 
    * Flying Jet vs Rockets.
  * Scientists:
    * Data vs R&D
    * Specific to certain tech node types
  * Engineer:
    * Innovator vs workhorse refinement.
* Location-specific traits
  * More private vs public launch sites (e.g. Hamaguir vs Cape Canaveral)

