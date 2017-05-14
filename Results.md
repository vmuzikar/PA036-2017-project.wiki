# Performance tests
## Simple performance tests
* time is in `milliseconds`
### Results for customers single action
| Test case  |  NONE | POLICY | VIEW |
|------------|-------|--------|------|
| SELECT     | 2.300 | 2.746  |      |
| INSERT     | 3.409 | 3.048  |      |
| UPDATE     | 9.631 | 6.227  |      |
| DELETE     | 5.360 | 7.094  |      |


### Results for customers 1000 actions
| Test case  |  NONE | POLICY   |  VIEW  |
|------------|--------|---------|--------|
| SELECT     | 98.938 | 181.459 |        |
| INSERT     |107.505 | 116.835 |        |
| UPDATE     |2239.055|2453.616 |        |
| DELETE     |1914.195|1973.129 |        |
### Results for orders single action
| Test case  |  NONE | POLICY | VIEW |
|------------|-------|--------|------|
| SELECT     | 2.009 | 49.101 |      |
| INSERT     | 3.835 | 5.420  |      |
| UPDATE     | 8.603 | 29.420 |      |
| DELETE     | 11.105| 18.554 |      |

### Results for orders 1000 actions
| Test case  |  NONE | POLICY   |  VIEW  |
|------------|--------|---------|--------|
| SELECT     | 74.132 |28846.285|        |
| INSERT     | 80.374 | 92.354  |        |
| UPDATE     |4987.627|5001.773 |        |
| DELETE     |4878.543|4800.903 |        |

***
