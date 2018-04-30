# Welcome to the FBinsightsR wiki.

## The reason we wrote the package

Getting insights out of Facebook can be a little tedious and the existing packages are a little complicated, so we wrote a package to save ourselves time. We use it all the time, so we thought we’d share.

## Getting started

### Install devtools
We’ve not submitted to CRAN and have no immediate plans to do so. You’ll need to install via devtools and update likewise.

### Get the correct access token
You’ll need an access token with ad rights - you can get one through the [Facebook Graph Explorer](https://developers.facebook.com/tools/explorer/) and click ‘Get Token’. You’ll need to make sure you have access to the appropriate ad account, most likely through Facebook Business Manager.
There’s also an option to extend the life of the token [here](https://developers.facebook.com/tools/debug/accesstoken).

### Get your ad account number
This is visible in ads manager in business manager and is always prefixed with ‘act_’,
eg. act_12344321 .

## Using the functions
The instructions in the package are now up to date and visible after loading the package through:

`library(FBinsightsR)`

by, 

`?fbins_summ`

or,

`?fbins_ag`

fbins_sum has 6 arguments:
start_date, until_date, report_level, time_increment, fb_access_token, fb_ad_account

fbins_ag has 5 arguments: 
start_date, until_date, report_level, fb_access_token, fb_ad_account

... both will return a data frame.

fbins_ag can return A LOT of data given everything is dimensioned by age and gender, so the API may time out. You may have to perform several calls by shorter time periods to prevent this.

## Roadmap

The initial feedback has been around access token confusion - we’ll look to automate some of this at some point in the future.


