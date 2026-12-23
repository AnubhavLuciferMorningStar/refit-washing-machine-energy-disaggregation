| case | house | start_local | true_energy_wh | predicted_energy_wh | other_plugs_on | what_i_would_do |
|---|---|---|---|---|---|---|
| largest under-estimated cycle | 7 | 2015-02-22 12:40 | 938 | 171 | appliance_2 (56 W) | add longer-context features or a two-stage 'is a wash running' model; calibrate per home |
| largest false alarm | 7 | 2014-06-11 08:59 | 1 | 976 | appliance_6 (640 W), appliance_2 (52 W) | train with more examples of look-alike heavy loads (dishwasher, dryer, kettle); add a minimum-duration check on predicted cycles |

![Real cycle that the model mostly missed.]({{FIG:s3_household_failure_missed.png}})

*Real cycle that the model mostly missed.*

![Predicted cycle with little or no real washing behind it.]({{FIG:s3_household_failure_false_alarm.png}})

*Predicted cycle with little or no real washing behind it.*
