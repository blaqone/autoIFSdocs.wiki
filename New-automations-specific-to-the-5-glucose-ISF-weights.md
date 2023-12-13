In response to user requests, several automations have been developed and integrated with the relevant AutoISF usage in mind.

**Enable/Disable Glucose ISF Weights:**
These actions toggle the variable `enable_autoISF` accordingly. They exclusively impact the five weights associated with glucose behavior, excluding other features that influence SMB.

**Set BgAccel Weight - Set iobTH Percent:**
These actions adjust two variables. Refer to the separate topic in this document for details on the new variable `iob_threshold_percentage`.

**Trigger on BgAccel Weight - Trigger on iobTH Percent:**
Create custom conditions (e.g., "equals" or "less than") against the current values of these variables.

*Example Automations for Alternating iobTH Values:*
Consider the following set of automations for switching between two values of `iob_threshold_percent`:

"I use two different values of `iob_threshold_percent` throughout a typical day. It's set to 40% during lunch and 60% during dinner. These rules switch based on the time of day, but only if the current value matches the earlier shift. Any other value is treated as a manual override for special occasions until manually reset to its regular value. The time windows for switching are strategically long enough to capture processing opportunities, eliminating the need for action every half-day.

While there is a noted increase in phone battery usage, it remains acceptable to me. With the automation plugin completely disabled, a full charge lasts nearly 40 hours. Even with these two active, it still lasts nearly 30 hours."