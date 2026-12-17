# Code tour

Two projects, two different engineering questions. These links take you straight to the relevant source.

## StudyOrbit

**How do study materials, planning and focus history fit into one workspace?**

| Start here | What you’ll find |
| --- | --- |
| [Data models](https://github.com/dishasinha2/studyorbit/blob/main/prisma/schema.prisma) | The PostgreSQL model behind the workspace, starting with `UserProfile`. |
| [Authentication configuration](https://github.com/dishasinha2/studyorbit/blob/main/src/lib/auth-config.ts) | How the app sets up Firebase Authentication and checks for missing configuration. |
| [Integration checks](https://github.com/dishasinha2/studyorbit/tree/main/tests/integration) | The integration coverage in the repo. The test command is defined in [package.json](https://github.com/dishasinha2/studyorbit/blob/main/package.json). |

**Design detail:** Firebase handles sign-in; Prisma and PostgreSQL hold the application records. The [current repository](https://github.com/dishasinha2/studyorbit) is separate from the v2 roadmap.

## FitAI

**What happens when the workout recommender has rules and an optional model?**

| Start here | What you’ll find |
| --- | --- |
| [Workout routes](https://github.com/dishasinha2/fitai/blob/main/backend/routes/workouts.js) | The Express endpoints for sessions and recommendations. |
| [Recommendation engine](https://github.com/dishasinha2/fitai/blob/main/backend/services/recommendationEngine.js) | How fitness goals and workout history factor into the ranking. |
| [Model scorer](https://github.com/dishasinha2/fitai/blob/main/backend/services/mlRecommendationEngine.js) | How the service looks for a local model artifact and supports model scoring. |

**Design detail:** The Express app can use rules without requiring a training run. The optional Python pipeline is [separate from the API](https://github.com/dishasinha2/fitai/tree/main/backend/ml).

[Recruiter quick view](./RECRUITER.md) · [Repository index](./REPOS.md) · [Back to the profile](https://github.com/dishasinha2)
