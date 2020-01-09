The branch `bp2019/query_log_export` is a rather hacky way that emits queries and their names on the console when a benchmark is executed.

You can use it like that: `./hyriseBenchmarkTPCH -s 0.01 -r 100 > tpch_query_log.txt`
This would create 100 instances of each TPC-H query. The scale factor does not matter here (please check if this is also true for other benchmarks).

Besides, there is a simple Python script in the main folder named `extract_queries_from_log.py`.

Usage: `./extract_queries_from_log.py $PATH_TO/tpch_query_log.txt`

This script will generate a folder named `query_log_output` (which is deleted and recreated every time the script runs) and create files for each query.