### Objects

|       User       |   Exercise   |       Session       |           Workout            |
|------------------|--------------|---------------------|------------------------------|
| id: ID           | id: ID       | id: ID              | id: ID                       |
| username: String | name: String | name: String        | exercise: String/Exercise Id |
| -                | -            | date: Date          | content: String              |
| -                | -            | location: String    | -                            |



### Descriptions

**User** contains the detail (only the username for the prototype), the exercise list, and the actual workout history of each user.

**Exercise** represents well... an exercise e.g. Bench press, Deadlift.

**Workout** is a realisation of an Exercise e.g. 3sets-8reps-100kg of Bench press.

**Session** is a group of Workouts, it also contains the other metadata such as the date and location of the workouts

### Diagram (MongoDB Schema)

Todo
