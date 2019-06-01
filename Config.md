## Config information

| Config Name       	| Default Value 	| Usage                                                                	|
|-------------------	|---------------	|----------------------------------------------------------------------	|
| delay             	| 300           	| Delay between each temperature reading in seconds, must 60 or above  	|
| gap               	| 3600          	| Delay between emails sent if the temperature falls out the range     	|
| threshold_max     	| 30            	| Maximum temperature in the range                                     	|
| threshold_min     	| -1            	| Minimum temperature in the range                                     	|
| graph_point_count 	| 12            	| Amount of points on graphs, calculate desired value with graph_point_count = (Length of time on graph in mins) / (delay / 60)                                	|