# Project Structure

The public repository lists these notable files and directories:

  -------------------------------------------------------------------------
  Path                                  Purpose / note
  ------------------------------------- -----------------------------------
  `App/`                                Listed directory; web listing does
                                        not expose its contents

  `About/`                              Listed directory; web listing does
                                        not expose its contents

  `build.gradle.kts`                    Top-level Gradle plugin
                                        configuration

  `settings.gradle.kts`                 Gradle project settings

  `gradle.properties`                   Gradle properties

  `.env.example`                        Gemini API key placeholder example

  `metadata.json`                       App name, description, and declared
                                        major capability

  `generate_dashboard.py`               Python script containing generated
                                        Kotlin dashboard UI source

  `update_firebase.py`                  Helper that inserts a Firestore
                                        dependency in the app Gradle file

  `update_vm_sync.py`                   VM/sync-related helper script
                                        (implementation should be reviewed)

  `update_detail_features.py`           Detail-screen update helper

  `add_chart_ui.py`                     Chart UI update helper

  `Digital Soft Book.7z`                Project archive

  `khata_project.zip`                   Project archive

  `Digital Soft Book_1.0 (1) (1).apk`   Android APK
  -------------------------------------------------------------------------

The root listing is not a complete representation of the Android source
tree. Inspect the archives or clone the repository to review all module
files.
