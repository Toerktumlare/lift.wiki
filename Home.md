# Lift basics
Crossfit workouts can be quite complicated. To model them in a persistant environment is even more complicated. 

A workout isn't as simple as going to the gym and record your repetitions of a certain exercise. After that leave with a smile on your face. It's a bit trickier than that.

## Basics of a crossfit workout
A Crossfit workout can be one or multiple exercises performed during a number of repetitions, during a period of time or a combination of both.

Take for example a simple exercise like the "air squat". You can perform this exercise in multiple ways.

```During 1 minute do as many air squats as you can
Do 10 air squats during one minute, rest the rest of the time.
Do 5 the first 30 seconds, then 5 the next 30 seconds.
Perform 10 air squats during 1 minute using the tempo:
3 seconds down
0 sec hold at bottom `
1 sec pushing up
1 sec pause
then repeat (also known as 3011 tempo in CF
```

As you can see there are many ways of performing the same exercise during the same timeframe. Combinate this with multiple different exercises and it starts to get tricky.

## Getting a bit more complicated
So what could a full crossfit workout look like? Well it could be a combination of performing one or multiple exercises for time or for reps in a specific combination. This will give us an infinite number of permutations of a single workout.

Here is a couple of examples crossfit exercises:
```
Workout Jackie
FOR TIME
1000 meter row
Thruster 45 lbs (50 reps)
Pull-ups (30 reps)
```

```
Workout Chelsea
EMOM 30min (Every minute on the minute for 30 minutes)
5 Pull-ups
10 Push-ups
15 Squats
```

So how do we model this?

## The Session Node
Like our brain by using small tiny objects that can adapt to be anything so does Lift work. By using a single ```SessionEntity``` that can contain itself we can model complex workouts by stacking these together in different combinations the reach endless combinations.

We start out with a simple Workout object and an exercise object. We connect these with a session object.
```[Workout]--[Session]--[Exercise]```

Our ```Workout``` contains the metadata about the workout. Date, time, what type (for time, emom, every 90 sec). Our ```Exercise```contains the basic exercise being performed. Like an "Air squat".
We connect these with the ```Session```object that contains all the metedata needed to determine how this exercise should be performed. As in the case above it could contain the tempo described (3011).

## More complicated Sessions
Lets say we want to perform two exercises in concession to each other each starting every minute with a certain tempo? Simple we build a ```Session``` out of multiple ```Session```s.
```
[Workout]--[Session]--[Session]--[Exercise]
               \------[Session]--[Exercise]
```

```Workout``` contains metadata about the workout. And each session contains metadata that applies to either itself or its children.