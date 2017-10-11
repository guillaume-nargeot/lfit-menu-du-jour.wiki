TODO:
- prevent the script to run on holidays
  - can the pdf table provided [here](http://www.lfitokyo.org/index.php/infos-parents/calendrier-scolaire) be easily parsed?
  - or better to find another simpler source of data? (intersect Japan national holidays and the relevant French school holiday calendar)
- use wget instead of curl:
  - `wget --server-response --spider $URL 2>&1 | grep "Last-Modified"`
- if possible, extract the country flags and replace with emoji
- specify agent in curl/wget calls
