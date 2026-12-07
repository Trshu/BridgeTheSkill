# Performance and release evidence

A clean rebuild of the sample catalog produced five roles, 24 skills, and 20 courses. All 13 existing automated tests passed. The integrated Python analysis for Data Analyst with SQL returned four missing skills and three recommendations.

The warm Data Analyst + SQL analysis function was timed over 10 sequential calls against the sample catalog. Median latency was 1.68 ms and the 95th percentile was 1.87 ms. These timings exclude the browser, network, startup, and concurrent load.

## Release records 

Screenshot of the final app showing the Data Analyst + SQL input and results are displayed in the PowerPoint presentation. 



