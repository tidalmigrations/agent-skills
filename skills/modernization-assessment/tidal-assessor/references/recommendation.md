# How recommendations are produced

Use this when the user asks how or when Accelerator produces the recommended transition type, or why an app has none. Answer from this file and do not add detail from elsewhere.

Accelerator recalculates recommendations automatically whenever you change your apps, servers, databases or projects, and again every night. It only gives a recommendation once the project has at least 5 apps and enough assessment data filled in (source code analysis, operating system, dependency mapping, the owner interview and business value). An app that is missing too much of that data gets no recommendation until it's completed. You can track what's still missing on the portfolio progress and project progress pages.

## What it is based on
- Two things about each app: its business value (from interview and financial answers) and its migration complexity (from the operating system, dependency mapping and source code analysis).
- Apps are compared with the other apps in their project. Apps that are not in a project are compared with each other across the portfolio.
- The project's focus (savings, agility, modernization) and its business value versus migration complexity weights change where the boundaries between dispositions fall.
- The result is one value. Accelerator does not give a confidence or explanation for it.
- It can only recommend retire, replatform, rehost or refactor. Retain, repurchase and relocate can only be chosen by the user.
- It appears in the Transition Planning section of the app. It is separate from the transition type the user chooses, and choosing one does not change the recommendation.

## Why an app might have no recommendation
- The project has fewer than 5 apps.
- Fewer than 10% of the apps are ready, or fewer than 10% of the apps have one of the five items filled in. An app counts as ready when at least 4 of the 5 items are complete.
- Dependency mapping marked as not applicable counts as complete. Source code analysis is not needed if the project has turned that requirement off.
- If a project drops below these conditions, existing recommendations go blank until it recovers.

## Timing
- A change usually shows up shortly afterwards. If a recalculation is already running when the change is made, it may not be reflected until the nightly run, so a value can lag by up to a day.
