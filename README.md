# Weekly Workout Planner

Plan a week of workouts in React and see the sets, reps and weights for each exercise. The planner uses the browser's native HTML Drag and Drop API for both workouts and individual exercises.

## Try it

1. Click **+** beside a date to create a workout.
2. Click **+** inside the workout card to add a sample exercise.
3. Drag the workout by its header onto an empty area of another day to move the entire session.
4. Drag an exercise onto another workout card to move just that exercise.

The calendar starts with [sample training data](src/mockData.js). Changes live in React state and reset on refresh.

## Run locally

From the repository root, run

```bash
npm ci
npm start
```

[App.js](src/App.js) handles the calendar and drop events. [Workouts.js](src/component/Workouts.js) and [Exercise.js](src/component/Exercise.js) render the two draggable levels. Run `npm run build` to create a production bundle.
