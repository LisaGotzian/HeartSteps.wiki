Every night, participants responded to an ecological momentary assessment (EMA) about their day. Their responses to the questions are recoreded in `dailyema.csv`.

Ratings, agreement levels, likelihoods and confidence levels correspond to a 5-point likert scale (1=strongly agree to 5=strongly disagree).

| Columns                 | Description                                                                                                                                       |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| user                    | User ID                                                                                                                                           |
| study\.date             |                                                                                                                                                   |
| ema\.utime              |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
| weekday                 |                                                                                                                                                   |
|                         |                                                                                                                                                   |
| travel                  |                                                                                                                                                   |
| study\.day              | Day in study, starting from 0                                                                                                                     |
| study\.day\.nogap       | Day in study, starting from 0, excluding travel days                                                                                              |
| select\.ema\.hours      | The user's selected time of EMA notification in units of hours after midnight                                                                     |
| select\.ema\.updated    | Date when user changed EMA notification time                                                                                                      |
| ema\.tz                 |                                                                                                                                                   |
| ema\.gmtoff             |                                                                                                                                                   |
| ltime                   |                                                                                                                                                   |
| tz                      |                                                                                                                                                   |
| gmtoff                  |                                                                                                                                                   |
| notify                  |                                                                                                                                                   |
| context\.date           |                                                                                                                                                   |
| context\.utime          |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
| context\.wday           |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
| planning\.today         |                                                                                                                                                   |
| recognized\.activity    | Google Activity Recognition result; the Detected Activity type with the highest confidence level, evaluated within 90 seconds of EMA notification |
| front\.end\.application | Android package name of the application that in use at the notification time\. If the screen was turned off, then "NA"\.                          |
| city                    | City name corresponding to the GPS coordinate                                                                                                     |
| location\.exact         | Location description \("work", "home", or establishment name\) based on the GPS coordinate                                                        |
| location\.category      | Location category \("work", "home" or the Google Place Type\) based on the GPS coordinate                                                         |
| weather\.condition      | Current weather condition classification from Weather Underground's API, based on the GPS coordinate                                              |
| temperature             | Temperature in Celsius, based on the GPS coordinate                                                                                               |
| windspeed               | Wind speed in miles per hour, based on the GPS coordinate                                                                                         |
| precipitation\.chance   | Precipitation chance \(between 0 and 100\) up to 60 minutes from EMA notification, based on the GPS coordinate                                    |
| snow                    | Snowfall in millimeters, based on the GPS coordinate                                                                                              |
| ema\.set\.length        | Number of EMA questions answered                                                                                                                  |
| hectic                  |                                                                                                                                                   |
| stressful               |                                                                                                                                                   |
| typical                 |                                                                                                                                                   |
| active\.cardio          |                                                                                                                                                   |
| active\.strength        |                                                                                                                                                   |
| active\.flex            |                                                                                                                                                   |
| active\.housework       |                                                                                                                                                   |
| active\.none            |                                                                                                                                                   |
| follow                  |                                                                                                                                                   |
| down\.motivate          |                                                                                                                                                   |
| down\.action            |                                                                                                                                                   |
| down\.difficult         |                                                                                                                                                   |
| down\.doable            |                                                                                                                                                   |
| down\.time              |                                                                                                                                                   |
| down\.active            |                                                                                                                                                   |
| down\.other             |                                                                                                                                                   |
| down\.msg               |                                                                                                                                                   |
| up\.motivate            |                                                                                                                                                   |
| up\.easy                |                                                                                                                                                   |
| up\.doable              |                                                                                                                                                   |
| up\.interest            |                                                                                                                                                   |
| up\.feel                |                                                                                                                                                   |
| up\.other               |                                                                                                                                                   |
| up\.msg                 |                                                                                                                                                   |
| barrier\.weather        |                                                                                                                                                   |
| barrier\.busy           |                                                                                                                                                   |
| barrier\.place          |                                                                                                                                                   |
| barrier\.ill            |                                                                                                                                                   |
| barrier\.sore           |                                                                                                                                                   |
| barrier\.social         |                                                                                                                                                   |
| barrier\.traffic        |                                                                                                                                                   |
| barrier\.personal       |                                                                                                                                                   |
| barrier\.none           |                                                                                                                                                   |
| barrier\.other          |                                                                                                                                                   |
| enabler\.joined         |                                                                                                                                                   |
| enabler\.encourage      |                                                                                                                                                   |
| enabler\.weather        |                                                                                                                                                   |
| enabler\.scheduled      |                                                                                                                                                   |
| enabler\.facilities     |                                                                                                                                                   |
| enabler\.location       |                                                                                                                                                   |
| enabler\.none           |                                                                                                                                                   |
| enabler\.other          |                                                                                                                                                   |
| energetic               |                                                                                                                                                   |
| urge                    |                                                                                                                                                   |
| interaction\.count      | Number of times the screen was turned on between EMA notification and EMA interaction                                                             |
| planning                |                                                                                                                                                   |
| response                | User's answer to the EMA question, with checklist answers @\-delimited                                                                            |
| device\.utime           |                                                                                                                                                   |
| start\.utime            |                                                                                                                                                   |
| device\.since           |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
|                         |                                                                                                                                                   |
| jbsteps\.direct         | Number of jawbone steps for this user on this day                                                                                                 |
| jbsteps\.agg            |                                                                                                                                                   |
| gfsteps                 | Number of google fit steps for this user on this day                                                                                              |
| app\.sessions           |                                                                                                                                                   |
| app\.secs               |                                                                                                                                                   |
| app\.secs\.all          |                                                                                                                                                   |
