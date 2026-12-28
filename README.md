## Custom OHLCV resampling/aggregation

### Description
Custom resampling funtions to change the sampling frequency of OHLCV data. For customizations, see below.

* `resample`: Function to resample at intraday frequencies
* `resample_daily_trade_date`: Function to resample to daily frequency based on trade dates instead of calendar dates; particularly useful for Futures, where sessions span multiple calendar dates

### How to use
Both functions assume non-reindexed dataframes, i.e. dataframes that do not contain empty/NA rows. It is also assumed that both dataframes already have a left-aligned and tz-aware Datetimeindex.

`resample` takes the following arguments:

* `df`: the dataframe to be resampled
* `frequency`: target sampling frequency (e.g. `frequency='5min'`); see pandas documentation for valid values
* `closed`: which side of the time interval is closed; default is left, i.e. left-closed/right-open time interval; a 9:30 bar therefore corresponds to all data starting at or after 9:30 and strictly before 9:35
* `label`: whether to align by the start or the end of the time interval; default is left as this is the convention; note however that it can introduce lookahead-bias
* `origin_alignment`: a shift to the reference timestamp from which the resampling intervals are aligned; the default reference timestamp is midnight with timezone America/Chicago

`resample_daily_trade_date` takes the following argument:

* `df`: the dataframe to be resampled; requires column `resolved_trade_date` as aggregation key

Both functions will return a resampled dataframe with three additional columns: n_minutes, first_bar, last_bar, indicating the number of bars used to resample/aggregate. This is particularly useful to identify partial bins/intervals. Empty bins with n_minutes=0 are dropped.

### Future Versions
Future versions may introduce more granular session-aware resampling, e.g. reset of origin if a 1h bar spans two trade dates.