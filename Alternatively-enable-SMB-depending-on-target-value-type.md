The enhanced feature operates independently of other autoISF settings. Through judicious selection of Temporary Targets or profile targets, users now have additional options for enabling or disabling SMB across the entire permissible range of 72-180 mg/dL. The decision is contingent on whether the target value is an even or odd number. For systems utilizing mmol/L, the adaptation involves considering the decimal figure's parity (even as in 5.2 or odd as in 5.1).

If the Temporary Target (TT) is an even number, SMB is invariably enabled. A corresponding message like "SMB enabled; TempTarget 78 is an even number" or "SMB enabled; TempTarget 5.2 has an even decimal" appears in the SMB tab. This is particularly useful for scenarios like Eating Soon and aligns with its standard assignment of 72. Notably, selecting 120 while unwell in bed allows for SMBs, irrespective of other SMB settings.

Exceptions exist only in cases where SMBs are disabled due to factors other than direct SMB preference settings, such as an imminent hypoglycemic event predicted by the system.

If the Temporary Target (TT) is an odd number, SMB is consistently disabled. A corresponding message like "SMB disabled; TempTarget 81 is an odd number" or "SMB disabled; TempTarget 5.1 has an odd decimal" is displayed in the SMB tab. This feature is beneficial for quieter periods or overnight, promoting smoother curves by selecting TT values like 81 or 83.

If no TT is set, a similar check is performed based on the targets defined in the profile. This is particularly advantageous for automatically disabling SMB during sleep times by default, given an odd value in the profile. Notably, the lower and upper targets in the profile must be identical for this to take effect.

In cases where none of the above conditions apply or none of the features is enabled, the normal AAPS rules and messages will be applicable.

Caution is advised when defining a TT due to ingrained habits. For instance, Eating Soon with TT=72 behaves as before, but setting Hypo Target at TT=120 would enable SMB, which may not be desired in that situation. Adjustments to Default Temp-Targets settings, such as changing the hypo target to 121, are recommended. It's also crucial to review the defaults for Activity Target to ensure compatibility with traditional SMB options.

With automations, a diverse range of TTs and options is accessible without adhering strictly to the 100 mg/dL watershed. For example, during a situation where IOB is high but carbohydrates are still being ingested, setting a TT=73 through automation yields the strongest TBR action but excludes SMB. Existing rules defining a TT must be thoroughly examined for necessary adaptations.

These new options offer considerable power but necessitate careful preparation. Consequently, the SMB delivery settings menu has been expanded to include the new switches ``enableSMB_EvenOn_OddOff`` for Temporary Targets and ``enableSMB_EvenOn_OddOff_always`` for profile targets, allowing users to consciously enable this behavior. Awareness of these settings is crucial to avoid unintended consequences for users who may not be familiar with these advanced features.