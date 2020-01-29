## Generate liturgical calendar for any date

romcal is able to query liturgical dates for any year in the Gregorian calendar. Technically, the only limit is set by Moment and/or JavaScript/ECMAscript specification and implementation. Based on my (@tukusejssirs) tests (on Firefox on CentOS 8) and searches on the Internet ([StackOverflow](https://stackoverflow.com/a/11526569/3408342) and [comment](https://github.com/moment/moment/issues/680#issuecomment-15325758) on moment/moment#680), I have found out that Moment accepts dates with years between `-271820` and `275759`, except 0 (year `-1` is considered as year 0, the year Christ has born according to the Gregorian calendar, which might not actually be the historical birth year of Jesus).

> :information_source: The dates for years before 1969 will still be returned in a format conforming to [_Mysterii Paschalis_](https://www.vatican.va/content/paul-vi/en/motu_proprio/documents/hf_p-vi_motu-proprio_19690214_mysterii-paschalis.html), therefore the romcal output of liturgical data is not correct.

## Filter the romcal output data

Filter queries allow more streamlined date results to be obtained for the particular year.

## Localization

Localization of liturgical date names to cater for different languages.

## General Roman Calendar and particular calendars

romcal can output General Roman Calendar, as well as particular calendars.

## Comments in the code

romcal has richly commented code to help developers and contributors understand how the module works.

> :information_source: This module uses [Moment](http://momentjs.com/) and [Lodash](http://lodash.com/) for calculation and operation. Additional plugins such as [Range](https://github.com/gf3/moment-range) and [Recur](https://github.com/c-trimm/moment-recur) are used to extend date computation functionality.

## Module robustness and data integrity

Calendar entries for this module are pulled from various sources on the Internet. As such their accuracy cannot be ensured. If you find an incorrect calendar entry (e.g. wrong date, celebration rank, spelling issue, typos), you are most welcome to [contribute](https://github.com/romcal/romcal/blob/master/CONTRIBUTING.md) to the source code or inform me, so that the necessary changes can be made to make this a more robust and reliable module.

romcal’s code logic is developed according to calendar requirements descibed in various Church documents sourced from the Internet (and even from Wikipedia). If you notice discrepancies between romcal’s output and actual liturgical dates, please do contribute your fixes or submit an [issue](https://github.com/romcal/romcal/issues/new).