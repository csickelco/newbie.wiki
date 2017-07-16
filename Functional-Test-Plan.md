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
* Alexa, tell Newbie Log to add word mama
* Alexa, ask Newbie Log how many words does baby know?
* Alexa, ask Newbie Log for a weekly summary
* Alexa, ask Newbie Log for a daily summary 
* Alexa, tell Newbie Log to remove activity
* Alexa, tell Newbie Log to remove weight
* Alexa, tell Newbie Log to remove bottle
* Alexa, tell Newbie Log to remove diaper
* Alexa, tell Newbie Log to remove baby

# Full Test

Setup: Remove all babies I created for previous testing
* Alexa, Tell Newbie Log to remove baby Natalie
* Alexa, Tell Newbie Log to remove baby Nathan
* Alexa, Tell Newbie Log to remove baby Trudy
* Alexa, Tell Newbie Log to remove baby John
* Alexa, Tell Newbie Log to remove baby Jamie
Check for no records for my account in DB


## Launch
| Request | Response |
| ------- | -------- |
| Alexa, launch Newbie Log. Cancel | Say: You can ask Newbie Log to track information about your baby. To begin, say Add baby or say help to find out what else you can do. |

## Add Baby
| Request | Response |
| ------- | -------- |
| Alexa, Tell Newbie Log to add baby. Mountain. yes. Boy. Nathan. October first twenty fifteen | Say: Added baby boy Nathan. You can now begin adding his feeds, diapers, activities, sleep, and weight., DB: NEWBIE.BABY.timezone = Denver |
| Alexa, Tell Newbie Log to add baby. Mountain. no. Boy. Skip. skip | Say: Added baby boy. You can now begin adding his feeds, diapers, activities, sleep, and weight. DB: NEWBIE.BABY.timezone = Phoenix |
| Alexa, Tell Newbie Log to add baby. Eastern. Girl. Trudy. skip | Say: Added baby girl Trudy. You can now begin adding her feeds, diapers, activities, sleep, and weight. DB: NEWBIE.BABY.birthdate = null |
| Alexa, Tell Newbie Log to add baby. UK. Central. I dont know. Apple. Boy. Blahblahblah. Soda Pop. John. skip | Say: Added baby boy John. You can now begin adding his feeds, diapers, activities, sleep, and weight. |
|  Alexa, Tell Newbie Log to add baby. Pacific. Girl. Jamie. June first twenty twenty | Say: Baby’s birthdate cannot be in the future |
| Alexa, Tell Newbie Log to Add baby. Eastern. girl. Natalie. June first twenty sixteen | Say: Added baby girl Natalie. You can now begin adding her feeds, diapers, activities, sleep, and weight. |

## Activities
| Request | Response |
| ------- | -------- |
| Alexa, Tell Newbie Log to Add activity bath time | Say: Added activity bath time for Natalie |
| Alexa, Tell Newbie Log to Add activity reading for Nathan | Say: Added activity reading for Nathan |
| Alexa, Tell Newbie Log to Add activity visiting grandma for Natalie | Say: Added activity visiting grandma for Natalie |
| Alexa, Tell Newbie Log to Add activity |  |
| Alexa, Tell Newbie Log to Add activity for Alex  |

## Words
| Request | Response |
| ------- | -------- |
| Alexa, Tell Newbie Log to Add word | |
| Alexa, Tell Newbie Log to Add word for Alex |
| Alexa, Tell Newbie Log to Add word dog | |
| Alexa, Tell Newbie Log to Add word dog for Alex | |
| Alexa, Tell Newbie Log to Add word | |
| Alexa, Tell Newbie Log to Add word alsdfmsx| |

## Diapers
| Request | Response |
| ------- | -------- |
| Alexa, Tell Newbie Log to Add diaper |  |
| Alexa, Tell Newbie Log to Add wet diaper | Added wet diaper for Natalie. Today, she’s had 1 wet diaper and 0 dirty diapers. |
| Alexa, Tell Newbie Log to Add dirty diaper for Nathan | Added dirty diaper for Nathan. Today, he’s had 0 wet and 1 dirty diaper. |
| Alexa, Tell Newbie Log to Add wet and dirty diaper for Natalie | Added wet and dirty diaper for Natalie. Today, she’s had 2 wet and 1 dirty diaper. |
| Alexa, Tell Newbie Log to Add unknown diaper | |

## Feeds
| Request | Response |
| ------- | -------- |
| Alexa, Ask Newbie Log, When did Natalie last eat? | No feeds have been recorded for Natalie |
| Alexa, Tell Newbie Log to Add 5 ounce feed | Added 5 ounce feed for Natalie. Today, she’s had 5 ounces over 1 feed. |
| Alexa, Tell Newbie Log to Add 4 ounce bottle for Natalie | Added 4 ounce feed for Natalie. Today, she’s had 9 ounces over 2 feeds. |
| Alexa, Tell Newbie Log to Add 6 ounce bottle for Nathan | Added 6 ounce bottle for Nathan. Today, he’s had 6 ounces over 1 feed. |
| Alexa, Tell Newbie Log to When did Natalie last eat? | Natalie last ate 4 ounces <2> minutes ago |
| Alexa, Ask Newbie Log When did baby last eat? | Natalie last ate 4 ounces <2> minutes ago |
| Alexa, Ask Newbie Log When did Nathan last eat? | Nathan last ate 6 ounces <2> minutes ago |
| Alexa, Tell Newbie Log to Add feed for Natalie | Added feed for Natalie. Today, she’s eaten 3 times including 2 feeds for a total of 9 ounces |
| Alexa, Ask Newbie Log When did Natalie last eat? | Natalie last ate <2> minutes ago |
| Alexa, Tell Newbie Log to Add 5 and a half ounce feed |  |

## Sleep
| Request | Response |
| ------- | -------- |
| Alexa, Ask Newbie Log How long has Natalie been awake? | No sleep recorded for Natalie |
| Alexa, Tell Newbie Log that Natalie is sleeping | Recording sleep for Natalie |
| Alexa, Tell Newbie Log that Nathan is sleeping | Recording sleep for Nathan |
| Alexa, Tell Newbie Log that Natalie woke up | Recorded <2> minutes of sleep for Natalie from <8> AM to <8 oh 2 am> |
| Alexa, Tell Newbie Log that Baby is sleeping | Recording sleep for Natalie |
| Alexa, Tell Newbie Log that Baby woke up | Recorded <2> minutes of sleep for Natalie from <8> AM to <8 oh 2 am>  |
| Alexa, Ask Newbie Log How long has baby been awake | Natalie has been awake for <2> minutes |
| Alexa, Tell Newbie Log that Nathan woke up | Recorded <2> minutes of sleep for Nathan from <8> AM to <8 oh 2 am> |
| Alexa, Tell Newbie Log that Natalie is sleeping | Recording sleep for Natalie |
| Alexa, Ask Newbie Log How long has Natalie been awake | Natalie is still sleeping |
| Alexa, Tell Newbie Log that Natalie woke up | Recorded <2> minutes of sleep for Natalie from <8> AM to <8 oh 2 am> |

## Weight
| Request | Response |
| ------- | -------- |
| Alexa, Tell Newbie Log to Add weight | |
| Alexa, Tell Newbie Log to Add weight 12 pounds 4 ounces | Added weight 12 pounds 4 ounces for Natalie |
| Alexa, Tell Newbie Log to Add weight 13 pounds 2 ounces for Nathan | Added weight 13 pounds 2 ounces for Nathan |
| Alexa, Tell Newbie Log to Add weight 15 pounds | Added weight 15 pounds for Natalie |
| Alexa, Tell Newbie Log to Add weight 16 and a half pounds | |

## Summaries
| Request | Response |
| ------- | -------- |
| Alexa, Tell Newbie Log to Give me a daily summary | |
| Alexa, Ask Newbie Log For a daily summary | |
| Alexa, Ask Newbie Log For a daily summary for Nathan | |
| Alexa, Ask Newbie Log For a weekly summary | |

## Removals
| Request | Response |
| ------- | -------- |
| Alexa, Tell Newbie Log Remove activity | Removed activity visiting grandma for Natalie |
| Alexa, Tell Newbie Log Remove activity for Nathan | Removed activity reading for Nathan |
| Alexa, Tell Newbie Log Remove activity for Nathan | |
| Alexa, Tell Newbie Log Remove diaper | Removed wet and dirty diaper for Natalie |
| Alexa, Tell Newbie Log Remove diaper for Nathan | Removed dirty diaper for Nathan |
| Alexa, Tell Newbie Log Remove diaper for Nathan | |
| Alexa, Tell Newbie Log Remove feed | Removed 4 ounce feed for Natalie |
| Alexa, Tell Newbie Log Remove feed for Nathan | Removed 6 ounce feed for Nathan |
| Alexa, Tell Newbie Log Remove feed for Nathan | |
| Alexa, Tell Newbie Log Remove sleep | |
| Alexa, Tell Newbie Log Remove sleep for Nathan | |
| Alexa, Tell Newbie Log Remove sleep for Nathan | |
| Alexa, Tell Newbie Log Remove weight | Removed weight 16 pounds for Natalie |
| Alexa, Tell Newbie Log Remove weight for Nathan | Removed weight 13 pounds 2 ounces for Nathan |
| Alexa, Ask Newbie Log For a daily summary | |
| Alexa, Ask Newbie Log For a weekly summary | |
| Alexa, Tell Newbie Log to remove baby Laura. Yes. | [Error] |
| Alexa, Tell Newbie Log to remove baby Nathan. No. | [Cancelling Request] |
| Alexa, Tell Newbie Log to remove baby Nathan. Yes | DB: No records in any table for Nathan |
| Alexa, Tell Newbie Log to remove baby | |
| Alexa, Tell Newbie Log to remove baby Soda Pop | |

## Misc
| Request | Response |
| ------- | -------- |
| ... Delete any other baby data for user prior to this step | |
| Alexa, Tell Newbie Log to add baby. Mountain. no. Boy. Skip. skip. | Added baby boy. You can now begin adding his feeds, diapers, activities, sleep, and weight. |
| Alexa, Tell Newbie Log to Add activity bath time | Added activity bath time for baby |
| Alexa, Tell Newbie Log to Add dirty diaper | Added dirty diaper for baby. Today, he’s had 0 wet and 1 dirty diaper. |
| Alexa, Tell Newbie Log to Add 6 ounce bottle | Added 6 ounce bottle for baby. Today, he’s had 6 ounces over 1 feed. |
| Alexa, Ask Newbie Log When did baby last eat? | Baby last ate 6 ounces <2> minutes ago |
| Alexa, Tell Newbie Log that baby is sleeping | Recording sleep for baby |
| Alexa, Ask Newbie Log How long has baby been awake | Baby is still sleeping |
| Alexa, Tell Newbie Log that Baby woke up | Recorded <2> minutes of sleep for baby from <8> AM to <8 oh 2 am> |
| Alexa, Ask Newbie Log How long has baby been awake | |
| Alexa, Tell Newbie Log to Add weight fourteen pounds five ounces | |
| Alexa, Ask Newbie Log for a daily summary | |
| Alexa, Ask Newbie Log for a weekly summary | |
| Alexa, Tell Newbie Log to remove weight | |
| Alexa, Tell Newbie Log to remove sleep | |
| Alexa, Tell Newbie Log to Remove bottle | |
| Alexa, Tell Newbie Log to remove diaper | |