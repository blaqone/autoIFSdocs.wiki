This demonstrates the original functionality of autoISF since August 2020. As autoISF now encompasses a toolkit of various effects, this particular functionality has been renamed as `dura_`. It specifically addresses scenarios in which:

* Glucose varies within a +/- 5% interval.
* The average glucose (`dura_ISF_average`) within that interval exceeds the target.
* This condition has persisted for at least the last 10 minutes (`dura_ISF_minutes`).

This situation represents a classic manifestation of insulin resistance, often induced by free fatty acids that sequester available insulin before glucose can. Users frequently exhibit impatience in such scenarios, resorting to one or more unplanned boluses. However, this practice often results in subsequent hypoglycemic episodes, which the dura_ISF approach mitigates when finely tuned.

The dura_ISF method activates under the following conditions:

* No Carbs on Board (COB) are detected, as seen long after a meal or in pure Unannounced Meal (UAM) mode or
* `enable_dura_ISF_with_COB=true`, indicating activation even while a meal is still being absorbed

The reinforcement of ISF intensifies the longer the situation persists and the higher the average glucose is above the target.

````
dura_IFS = 1 + (avg05-target_bg/target_bg) * (dura05/60) * dura_ISF_weight
````
Users have the flexibility to customize their weighting using the `variable dura_ISF_weight`. It is advisable to initiate with a conservative value of 0.2. Exercise caution when considering values approaching 1.5 or higher. Setting the value to 0 effectively disables this effect. Initial suggested value: 0.2.

<img src="https://github.com/blaqone/autoISFdocs/blob/main/dura_ISF.png" width="40%">