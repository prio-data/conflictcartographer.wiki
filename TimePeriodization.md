
# Time Periodization Specification

The conflict cartographer system revolves around a periodization spec. that
divides the year into N fractions. Until now, the system has used a quarterly
division scheme, where the year is divided into quarters of three months.

## ccsched

Scheduling is handled by the [ccsched](https://github.com/prio-data/ccsched)
service. This service is configured with a fraction with which the year is
divided into partitions, that other services can then query to get actual-date
start and end points. Fractions are queried by shift numbers, where 0
corresponds to the current fraction (based on the current date), -1 corresponds
to the previous fraction, 1 corresponds to the subsequent fraction, and so on.

The ccsched service returns the information about the fractions in this format:

```
{
   "start":           "YYYY-mm-dd",
   "end":             "YYYY-mm-dd",
   "duration_months": int,
}
```

Many services throughout the conflict cartographer system query the ccsched
service for information about the bounds of the current, previous and next
fractions, which can then be used for further querying, for example when
fetching predictions and actuals for computing metrics.
