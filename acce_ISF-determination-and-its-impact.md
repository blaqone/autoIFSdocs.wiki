This is the latest addition to autoISF, implemented since late December 2021.

In order for variables such as glucose or delta to undergo change, an acceleration must first occur. Hence, acceleration plays a crucial role in identifying these changes early on, allowing autoISF to take pre-emptive measures.

Glucose and its first derivative, delta, play significant roles in the AAPS by determining the required insulin. Surprisingly, acceleration, its second derivative, has not been considered until now. One possible explanation is its difficulty in extraction from glucose history, considering that delta already required averaging to provide a reliable signal. In autoISF, a best-fit algorithm is employed to determine the parabola that best matches the glucose data.

Once the parabola formula is known, calculating acceleration becomes straightforward. In cases where the fit has poor correlation—meaning it deviates significantly from the glucose readings—acceleration does not contribute, and acce_ISF is set to 1.

Otherwise `acce_ISF` is calculated by 
````
acce_ISF = 1 + acce_weight * fit_share * cap_weight * acceleration 
````
where fit_share	a measure of fit quality, i.e. 0% if unacceptable up to 100% if perfect; 

`cap_weight`	is 0.5 below target and 1.0 otherwise; `acce_weight`	is `bgAccel_ISF_weight` for acceleration away from target, i.e. mostly positive  or `bgBrake_ISF_weight` for acceleration towards target, i.e. mostly negative 

Initially, assumptions were made that the weights for acceleration and deceleration are of similar magnitude. However, early experiences suggest that the weight while decelerating should be 30-40% lower than that for acceleration to reduce glucose oscillations.

The acce_ISF contribution often plays a dominant role in autoISF, making it crucial and delicate. Setting weights for acce_ISF to 0 disables this contribution. It is advisable to start with small weights, such as 0.02, and observe the results before considering increases. Negative acceleration may occur while glucose is still apparently rising, but the slope reduces. In such cases, acce_ISF will be less than 1, indicating increased sensitivity and requiring less insulin than usual even before reaching the glucose peak.

<img src="https://github.com/blaqone/autoISFdocs/blob/main/acce_ISF.JPG" width="40%">