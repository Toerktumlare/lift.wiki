### Parameters

Long id
LocalDate date
int work
int rest
int sets
int effort
WorkoutType workoutType     EMOM, WITHIN, E2M, AMRAP
boolean isAlternating
List<Session> sessions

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