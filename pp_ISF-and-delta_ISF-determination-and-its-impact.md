There are two distinct effects in autoISF that depend on delta. The first comes into play during meal absorption, designed to assist users with gastroparesis. Users can specify a time window (`pp_ISF_hours`) within which this effect is active. Alternatively, any user can activate it continuously by setting `enable_pp_ISF_always=true`. The latter is the recommended setting for users in pure UAM mode since, in their case, no meal start can be detected. When short_avgdelta is positive and the average glucose exceeds target+10, the resulting formula is:
````
pp_ISF = 1 +  delta * pp_ISF_weight 
````
To initiate, set `pp_ISF_weight` to 0.005. Monitor the system's response and carefully assess the SMB-tab before considering any increase. A weight of 0 completely disables this contribution.

If postprandial settings are not enabled, the alternative method replicates the approach AAPS users took in establishing automation rules that modify profiles or targets based on the delta level. Similar to the `bg_ISF` scenario, a polygon is employed to look up an ISF modification. For safety precautions, this modification is halved (target_penalty) if bg<target+30. Finally, the `delta_ISFrange_weight` is applied:
````
delta_ISF = 1 + delta_ISFrange_weight * target_penalty * delta_polygon_Lookup 
````
<img src="https://github.com/blaqone/autoISFdocs/blob/main/pp_ISF1.png" width="40%">

To begin, set `delta_ISFrange_weight` to 0.02. Monitor responses and review the SMB-tab before cautiously considering any increase. A weight of 0 disables this contribution.

<img src="https://github.com/blaqone/autoISFdocs/blob/main/pp_ISF.png" width="40%">
