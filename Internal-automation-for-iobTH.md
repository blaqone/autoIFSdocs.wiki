The newly introduced variable, ``iob_threshold_percent``, represents a percentage of the ``max_iob`` and serves as the threshold for disabling SMB in the autoISF code. This innovation enhances flexibility beyond the capabilities of conventional AAPS automations. User-defined sensitivity changes result in an internally labeled modulated value termed ``effective iobTH."

Key features include:

Profile Modulation:

``iob_threshold_percent`` modulation occurs in tandem with changes in the pump profile percentage. The effective iobTH internally adjusts, eliminating the need for manual adaptation of automation rules during altered sensitivity periods. For instance, if the profile is elevated to 120% due to infection, the effective iobTH becomes 120% of ``iob_threshold_percent``.

Exercise Mode Modulation:

During active exercise mode, which implicitly alters sensitivity, ``iob_threshold_percent`` undergoes modulation following the same logic and rules as in profile-based modulation. This modulation combines with the aforementioned profile-based modulation.

Activity Monitor Modulation:

``iob_threshold_percent`` undergoes modulation during changes in sensitivity triggered by the activity monitor. Similar reasoning and rules apply, and this modulation also combine with profile-based modulation.
Special Modification during Carbs Intake:

An exceptional modification occurs during the initial rise post-carbohydrate intake. To prevent excessive overshoots leading to potential hypos, the code limits the overshoot or tolerance to 130% of the effective iobTH after the first few SMBs.
A recommendation is made to reassess "classical" iob threshold values used in automations due to the potential impact of the new 130% overrun, which may result in lower average values. Increasing these values by 10%-20% is suggested as an initial compromise, considering that the 130% threshold is not reached consistently.

The ``iob_threshold_percent`` value is available for manual editing or inspection in the autoISF Menu system under Full Loop.