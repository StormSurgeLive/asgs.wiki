## COLDSTARTDATE

Traditionally, the Operator is required to compute the `COLDSTARTDATE` datetime based on the `HINDCASTLENGTH` number of days relative to the date at which the first nowcast or forecast is to start (often on or just before the current datetime). For example:  
```
HINDCASTLENGTH=30
COLDSTARTDATE=...<<operator calculates 30 days prior to midnight on the current date in head>>
```
This is cumbersome and error prone. So we have developed a way for the Operator set to the `HINDCASTLENGTH` and then use the `date` builtin to `bash` to automatically calculate the `COLDSTARTDATE` based on the date that the Operator would like for the tidal/river spinup to **end**, which is much easier. For reference, the date command for date math - https://stackoverflow.com/questions/18180581/subtract-days-from-a-date-in-bash

For example: 
```
HINDCASTLENGTH=30
HINDCASTFROM=$(date +%Y%m%d)  # e.g., 20210505
COLDSTARTDATE=$(date --date="${HINDCASTFROM} -${HINDCASTLENGTH} days" +%Y%m%d%H)
# e.g.,         date --date="20210505        -30                days" +%Y%m%d%H)
```
The date for the tide+river initialization to end is given in `YYYYmmdd HH` format (in GMT). It then uses the `HINDCASTLENGTH`  (in days) to calculate the `COLDSTARTDATE`, relieving the Operator of doing this manually, or with a more elaborate helper script. It does require the Operator to make sure that the `HINDCASTLENGTH` is specified before the `COLDSTARTDATE` code in the ASGS configuration file.  
