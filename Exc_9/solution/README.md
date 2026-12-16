# **1.** Your design: 

## for each panel, where its work happens and which Pinot features do it, and why. One alternative you rejected, and why (a measurement if you tried it, an argument if not)

### **Crash report:**
Since every message needs to be scanned for Crashes, the work is now done at ingestion time (e.g.: when the records first arrive) via `CRASH_USER`.
This means that during a querry, only the already aggregated counts per user/interval will have to be added and filtered.
### **Error rate:**
Using `ROLLUP_INGESTION`, the counts are already computed during ingestion -> e.g.: same as Crash report
### **An alternative I rejected, and why:**
Text indexing would have helped the crash report, but the error rate would still have to look at every record.

## What it costs: what your tables store, and what you would have to change if the operations team wanted a new panel next month (for example crashes of any severity).

Pinot will use more recources at ingestion but spend a lot less on expensive querries.
-> e.g.: the heavy processing only happens once on ingest. (`logs` has stored all 2240000 records, but `logs_rollup` only has to store 13859 which reduces the computational effort considerably.)

For a new panel (e.g.: crashes of any severity), A simple querry could be made on the original logs Table if it is not used very often.
Otherwise, creating a new Rollup table with no severity filter and populating it with previous logs from Kafka would work. (alternatively, including severity in the current rollup table is also an option.)



# **2.** Inside Pinot, with your three screenshots:

## how much less work does your faster panel do than the example's, and which operator of the plan does it?

| Crash report | Filter entries scanned | Documents read | Total touched |
| --- | --- | --- | --- |
| Original query | 2,033,376 | 6,620 | 2,039,996 |
| Rollup query | 10,041 | 9,825 | 19,866 |
| Rollup query (UI) | 13,859 | 13,559 | 27,418 |

(99% fewer records touched)
![.](ui-stats.png)

-> The `Filter_FULL_SCAN` checks every rollup row for a nonempty crash user.
This is relatively cheap, because the searches have already been done during ingestion (which has combined the records).
`PROJECTS` then selects the three columns and `GROUP_BY` sums it up per interval and user.
`COMBINE_GROUP_BY` then merges partial groups and `BROKER_REDUCE` applies the threshhold (e.g.: 2 crashes + Limit)
![.](ui-plan.png)


## Where does Pinot remember how far it has read the topic (which architecture of Exercise 7 is that)?
The sealed segments metadata shows `segment.realtime.startOffset = 300000` and `segment.realtime.endOffset = 400000`. (aka it stores 300000 to 40000)

-> Lake of truth, since Pinot can look up its progress from the stored segments+metadata.
![.](ui-segment.png)

## Why are late records counted without a watermark, and what does that cost compared with Exercise 8?
Pinot uses the event timestamp to assign the records to intervals. If a crash is late, it can enter a newer segment with an older interval.
-> The Querry will still group them to the same group, so all available data is used.

The Historic data will have to be retained since it is querried.
This also means that previous output can change (e.g.: when doing a querry later, it might give a different result as compared to excercise 8 where the interval is discarded once a result is done.)
Additionally, the querry does the scan and agregation, so it will get computationally more expensive with time as more intervals come in.

# **3.** The output of check_all.
~~~text
tables logs, logs_rollup created; Pinot reads the topic `logs` (2,120,000 records) into them
  ...   0 s  records read: logs: 125,207, logs_rollup: 14,166
  ... all of the topic read after 12 s
   16 s  writing 2,000 live records/s into `logs` for 60 s; from 5 s on, 50 screens refresh the dashboard every 5 s (10 refreshes/s, both panels)
   66 s  450 dashboard refreshes done; waiting for the last answers
   76 s  120,000 live records written (6,019 late); waiting until Pinot has read them

THE CHECK: Pinot read the topic (2,120,000 records before the check) into logs, logs_rollup in 12 s;
           then 120,000 live records in 60 s, 6,019 of them late (by up to 30 s),
           while 50 screens refreshed the dashboard every 5 s (10 refreshes/s, both panels).
THE TRUTH: counted over every live record written, late ones included, in 5 complete 10-second intervals:
           141 problems (crash report) and 15 rows (error rate).

FAST: each panel answers in at most 100 ms (p95), at 10 refreshes/s
  crash report: time per answer, 50 screens refreshing      p50 5 ms · p95 6 ms               MET
    time per answer alone (one query, nothing else running) 11 ms
  error rate: time per answer, 50 screens refreshing        p50 3 ms · p95 4 ms               MET
    time per answer alone (one query, nothing else running) 4 ms

SCALES: each panel touches at most 1,000,000 records per query (scanned to find the rows + read),
        so that it stays fast when the log grows
  crash report: records touched per query                   19,866                            MET
    values scanned to find the rows (filter)                10,041
    records read (the rows found)                           9,825
    values read to count them (aggregate)                   29,475
  error rate: records touched per query                     10,041                            MET
    values scanned to find the rows (filter)                0
    records read (the rows found)                           10,041
    values read to count them (aggregate)                   30,123

FRESH: a record counts on the dashboard at most 5 s after it was written (p95)
  delay until a live record counts (error rate)             p50 0.1 s · p95 0.1 s             MET

CORRECT: at least 99 % of the rows of each panel right, late records included
  crash report: rows right                                  141 of 141 (100.0 %)              MET
  error rate: rows right                                    15 of 15 (100.0 %)                MET

NEW QUESTIONS: answered from the table `logs` within 5 s, without changing any table
  what happened to one user? (their last 20 failures)       7 ms                              MET
  which IP addresses caused the most vulnerability alerts?  262 ms                            MET

COST: what the tables store
  logs: rows                                                2,240,000
  logs: size of its sealed segments                         424 MB
  logs_rollup: rows                                         13,859
  logs_rollup: size of its sealed segments                  none sealed yet

RESULT: fast · scales · fresh · correct · new questions answered
~~~
