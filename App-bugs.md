# activity_main.xml 
1) linearlayout needs layout with to be defined
2) typo in @string -> "s" 
3) TableLayout height to wrap content
4) LinearLayout height to wrap content
# activity_plan.xml
1) typo in tools.context -> "s"
2) in GridView numColumns to 4
# MainActivity
1) editText was not linked to ids
2) onClear method -> setTextTo to setText
3) OnCalculate method year and term to int
4) onClick getInstances had typo -> "s"
5) made disable method
6) year and term to int
7) Toast was missing makeText with input
8) fixed year logic and typo
9) intent onClick method, was missing MainActivity front of this
10) fix rate logic and typo
11) fix term logic and typo
12) added made string values to toast
# PlanActivity
1) list needs type -> added Loan
2) typo in for loop -> "m" to "n"
3) set to grid a setAdapter
# Loan
1) made getInstance static
2) added getters/setters
# AndroidManifest.xml
1) add missing activity -> PlanActivity
