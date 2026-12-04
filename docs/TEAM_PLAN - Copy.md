# Team plan: who owns what

Marks are adjusted by **individual contribution**, and in the **demo (20%)** each person is questioned on the code. So every student owns one clear slice, studies it until they can explain it without notes, commits it themselves, and makes at least one improvement of their own.

| Student | Owns | Files |
|---|---|---|
| **Student 1** | **Feature a**: session form, validation, confirmation dialog, plus the **GPS** extra | `ui/SessionFormActivity.java`, `layout/activity_session_form.xml`, `util/DateUtils.java`, `values/strings.xml`, `values/arrays.xml` |
| **Student 2** | **Feature b**: SQLite database, session list, edit/delete, search, plus the **dark mode** extra | `data/AstroDbHelper.java`, `model/*.java`, `ui/MainActivity.java`, `ui/SessionAdapter.java`, `ui/SessionDetailActivity.java`, `ui/SessionActions.java`, `util/ThemeHelper.java`, `AstroLogApp.java`, `values*/themes.xml`, `values*/colors.xml`, `layout/activity_main.xml`, `layout/item_session.xml`, `layout/activity_session_detail.xml` |
| **Student 3** | **Features c + d**: celestial objects, cloud upload, Supabase setup, plus the **photo** extra | `ui/ObservationFormActivity.java`, `ui/ObservationAdapter.java`, `util/PhotoUtils.java`, `network/CloudUploader.java`, `network/CloudConfig.java`, `network/HttpJson.java`, `backend/` (Supabase SQL + docs), `layout/activity_observation_form.xml`, `layout/item_observation.xml`, `xml/file_paths.xml`, `AndroidManifest.xml` |
| **Student 4** | **Feature e** and the hybrid extras: the whole .NET MAUI app | everything in `HybridApp/AstroExplorer/` |

Suggested contribution split for the CW Contribution Form: **25% each**, if that's what actually happens.
