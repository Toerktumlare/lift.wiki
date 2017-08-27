### Parameters

| type    	|      name     	|          values          	|   example  	|          description         	|
|---------	|:-------------:	|:------------------------:	|:----------:	|:----------------------------:	|
| string  	| date          	|                          	| 2017-06-05 	| date for the workout         	|
| int     	| work          	|                          	| 90         	| work time in seconds         	|
| int     	| rest          	|                          	| 30         	| rest time in seconds         	|
| int     	| sets          	|                          	| 3          	| number of sets               	|
| int     	| effort        	|                          	| 90         	| effort in percent            	|
| string  	| workoutType   	| EMOM, WITHIN, E2M, AMRAP 	| EMOM       	| predefined workout types     	|
| boolean 	| isAlternating 	|                          	| true       	| if alternating legs, or arms 	|
| array   	| sessions      	|                          	|            	| a list of session objects    	|

### Example

Json example model for adding workouts

```
{
  "date": "2017-05-02",
  "work": 120,
  "rest": 30,
  "sets": 15,
  "effort": 85,
  "sessions": [
    {
      "exerciseId": 1,
      "alternateSides": true
    },
    {
      "exerciseId": 2
    },
    {
      "exerciseId": 3,
      "forCal": true
    },
    {
      "exerciseId": 4,
      "forDistance": true
    },
    {
      "workoutType": "AMRAP",
      "sessions": [
        {
          "exerciseId": 5,
          "repsFrom": 5,
          "repsTo": 5,
          "alternateSides": true
        },
        {
          "exerciseId": 6,
          "distance": 30
        }
      ]
    }
  ]
}
```