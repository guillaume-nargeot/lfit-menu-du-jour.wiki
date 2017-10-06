TODO:
- fix unwanted wrapped lines
- avoid downloading the same pdf everyday of the same month if it doesn't change
  - is there any way to check last modified date?
- if possible, extract the country flags and replace with emoji
- prevent the script to run on holidays
  - can the pdf table provided [here](http://www.lfitokyo.org/index.php/infos-parents/calendrier-scolaire) be easily parsed?
  - or better to find another simpler source of data? (intersect Japan national holidays and the relevant French school holiday calendar)
- specify agent in curl/wget calls
