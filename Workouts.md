## Workout

The workout object is the base object for creating a new workout or when fetching workouts. A workout usually contains some base parameters and then includes a series of different workout sessions.

### Parameters

|   type  	|      name        |   example  	|                    description                    	|
|:-------	|:-------------	   |:----------         |  :-------------------------------------------------	|
| string  	| date             | 2017-06-05 	| date for the workout                              	|
| int     	| work             | 90         	| work time in seconds                              	|
| int     	| rest             | 30         	| rest time in seconds                              	|
| int     	| sets             | 3          	| number of sets                                    	|
| int     	| effort           | 90         	| effort in percent                                 	|
| string  	| workoutType      | EMOM       	| predefined workout types EMOM, AMRAP, E2M, WITHIN 	|
| boolean 	| isAlternating    | true       	| if alternating legs, or arms                      	|
| array   	| sessions         |            	| a list of session objects                         	|

## Sessions

### Parameters

|   type  	|      name      	| example 	|                           description                          	|
|:-------:	|:--------------:	|:-------:	|:--------------------------------------------------------------:	|
| long    	| exerciseId     	| 1       	| id of the exercise this session referres too                   	|
| int     	| weight         	| 90      	| weight in kilos                                                	|
| int     	| distance       	| 30      	| distance in meters                                             	|
| int     	| calories       	| 11      	| number of sets                                                 	|
| int     	| repsFrom       	| 9       	| effort in percent                                              	|
| int     	| repsTo         	| 12      	| predefined workout types EMOM, AMRAP, E2M, WITHIN              	|
| boolean 	| forDistance    	| true    	| if alternating legs, or arms                                   	|
| boolean 	| forCal         	| true    	| a list of session objects                                      	|
| int     	| effort         	| 80      	| effort in percent                                              	|
| boolean 	| strapless      	| true    	| if rowing is strapless or not                                  	|
| int     	| damper         	| 3       	| damper setting for rower                                       	|
| boolean 	| alternateSides 	| true    	| if alternating right/left legs/arms                            	|
| string  	| workoutType    	| EMOM    	| one of the predefined workout types,  EMOM. E2M, WITHIN, AMRAP 	|
| array   	| sessions       	|         	| a session can contain multiple sessions                        	|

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