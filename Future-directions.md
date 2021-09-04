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
  * "Told what to do" only available when one crew member is _in control_.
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
    * Failure causes:
      * -1 on VAB/R&D
      * scrapper => discontent++
* AI/assistance
  * Unspent funds notification
  * Inefficient reputation earnings
  * Morale problems.
  * Overly long R&D queue.
  * Attach contracts/build queue to media event to automate targets and timing.

# Opportunity: Integrating with the RP1 experience
* Review/adjust reputation rewards for RP1
* Refine experience and levels to make more sense in RP1
* Have reputation plotted on the analytics site
* Media/PR focussed contracts for RP1