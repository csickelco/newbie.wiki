# Quick Test
* Alexa, launch Newbie Log
* Help
* Stop
* Alexa, tell Newbie Log to add baby
* Alexa, tell Newbie Log to add five ounce bottle
* Alexa, ask Newbie Log for a daily summary
* Alexa, tell Newbie Log to add wet diaper
* Alexa, tell Newbie Log to add dirty diaper
* Alexa, tell Newbie Log to add wet and dirty diaper
* Alexa, tell Newbie Log to add breastfeeding
* Alexa, ask Newbie Log when did baby last eat?
* Alexa, tell Newbie Log to add weight twelve pounds five ounces
* Alexa, tell Newbie Log that baby is sleeping
* Alexa, tell Newbie Log that baby woke up
* Alexa, ask Newbie Log how long has baby been awake?
* Alexa, tell Newbie Log to add activity reading
* Alexa, ask Newbie Log for a weekly summary
* Alexa, ask Newbie Log for a daily summary 
* Alexa, tell Newbie Log to remove activity
* Alexa, tell Newbie Log to remove weight
* Alexa, tell Newbie Log to remove bottle
* Alexa, tell Newbie Log to remove diaper
* Alexa, tell Newbie Log To remove baby

# Full Test

Setup: Remove all babies I created for previous testing
* Alexa, Tell Newbie Log to remove baby Natalie
* Alexa, Tell Newbie Log to remove baby Nathan
* Alexa, Tell Newbie Log to remove baby Trudy
* Alexa, Tell Newbie Log to remove baby John
* Alexa, Tell Newbie Log to remove baby Jamie
Check for no records for my account in DB


| Request | Response |
| ------- | -------- |
| Alexa, launch Newbie Log. Cancel | Say: You can ask Newbie Log to track information about your baby. To begin, say Add baby or say help to find out what else you can do. |
| Alexa, Tell Newbie Log to add baby. Mountain. yes. Boy. Nathan. October first twenty fifteen | Say: Added baby boy Nathan. You can now begin adding his feeds, diapers, activities, sleep, and weight., DB: NEWBIE.BABY.timezone = Denver |
| Alexa, Tell Newbie Log to add baby. Mountain. no. Boy. Skip. skip | Say: Added baby boy. You can now begin adding his feeds, diapers, activities, sleep, and weight. DB: NEWBIE.BABY.timezone = Phoenix |
| Alexa, Tell Newbie Log to add baby. Eastern. Girl. Trudy. skip | Say: Added baby girl Trudy. You can now begin adding her feeds, diapers, activities, sleep, and weight. DB: NEWBIE.BABY.birthdate = null |
| Alexa, Tell Newbie Log to add baby. UK. Central. I dont know. Apple. Boy. Blahblahblah. Soda Pop. John. skip | Say: Added baby boy John. You can now begin adding his feeds, diapers, activities, sleep, and weight. |
|  Alexa, Tell Newbie Log to add baby. Pacific. Girl. Jamie. June first twenty twenty | Say: Baby’s birthdate cannot be in the future |
| Alexa, Tell Newbie Log to Add baby. Eastern. girl. Natalie. June first twenty sixteen | Say: Added baby girl Natalie. You can now begin adding her feeds, diapers, activities, sleep, and weight. |
| Alexa, Tell Newbie Log to Add activity bath time | Say: Added activity bath time for Natalie |
| Alexa, Tell Newbie Log to Add activity reading for Nathan | Say: Added activity reading for Nathan |
| Alexa, Tell Newbie Log to Add activity visiting grandma for Natalie | Say: Added activity visiting grandma for Natalie |
| Alexa, Tell Newbie Log to Add activity |  |
| Alexa, Tell Newbie Log to Add activity for Alex  |
| Alexa, Tell Newbie Log to Add diaper |  |
| Alexa, Tell Newbie Log to Add wet diaper | Added wet diaper for Natalie. Today, she’s had 1 wet diaper and 0 dirty diapers. |
| Alexa, Tell Newbie Log to Add dirty diaper for Nathan | Added dirty diaper for Nathan. Today, he’s had 0 wet and 1 dirty diaper. |
| Alexa, Tell Newbie Log to Add wet and dirty diaper for Natalie | Added wet and dirty diaper for Natalie. Today, she’s had 2 wet and 1 dirty diaper. |
| Alexa, Tell Newbie Log to Add unknown diaper | |
