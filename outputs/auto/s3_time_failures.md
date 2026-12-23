| case | house | start_local | true_energy_wh | predicted_energy_wh | other_plugs_on | what_i_would_do |
|---|---|---|---|---|---|---|
| largest under-estimated cycle | 5 | 2015-05-31 15:33 | 792 | 2 | appliance_2 (467 W), appliance_1 (126 W) | add longer-context features or a two-stage 'is a wash running' model; calibrate per home |
| largest false alarm | 8 | 2015-05-06 07:01 | 1 | 1,147 | appliance_3 (299 W), appliance_9 (64 W) | train with more examples of look-alike heavy loads (dishwasher, dryer, kettle); add a minimum-duration check on predicted cycles |

![Real cycle that the model mostly missed.]({{FIG:s3_time_failure_missed.png}})

*Real cycle that the model mostly missed.*

![Predicted cycle with little or no real washing behind it.]({{FIG:s3_time_failure_false_alarm.png}})

*Predicted cycle with little or no real washing behind it.*
