# Study Planner Lecture 10

Download [StudyPlanner-Lab10.zip](StudyPlanner-Lab10.zip), extract it, and open the extracted StudyPlannerLab10 folder in Android Studio. Sync Gradle and run app. Requires Android SDK 37.1 and JDK 21; minimum device API 26.

The ZIP contains the full source, Gradle wrapper, resources, and tests. The original package sa.edu.iau.cshj.studyplannerlab8 is preserved.

## Features

- Add tasks; blank titles are ignored.
- Mark tasks done or unfinished.
- Persist tasks with Room and observe changes through Flow.
- Display Task added and Marked as done messages.
- Clear done deletes completed tasks only.

## Verification

On 2026-11-28, assembleDebug and testDebugUnitTest passed. Two instrumentation tests passed on Pixel 8 API 37. RoomPersistenceTest verifies ordered inserts, generated IDs, completion updates, persistence after closing and reopening the database, clear-done behavior, and deletion in a separate temporary database.

## Database Inspector

Run the app and open View > Tool Windows > App Inspection > Database Inspector. Select the app process and study_database > study_tasks. is_done is 1 for completed tasks and 0 otherwise.

See AI_USAGE.md for disclosure.
