# Build and Installation

## Requirements

-   Android Studio
-   Android SDK required by the project
-   Compatible JDK / Gradle versions
-   Android emulator or physical device

## Open the project

1.  Clone or download the repository.
2.  Open its project directory in Android Studio.
3.  Wait for Gradle sync.
4.  Resolve SDK or plugin prompts using versions compatible with the
    checked-in Gradle configuration.

## Gemini configuration

The repository contains `.env.example` with a `GEMINI_API_KEY`
placeholder. Use your own key only if the relevant app functionality
requires it. Follow the project's secrets-plugin configuration and keep
the key out of Git.

## Run

Select a device in Android Studio and use Run.

## Signing

Review `app/build.gradle.kts` before producing a release build. The
original repository README mentions a debug signing configuration line
that may need adjustment for local execution. Do not remove or alter
signing configuration blindly; use a proper release signing setup for
distribution.

## Troubleshooting

-   If Gradle sync fails, check the Android Gradle Plugin, Gradle
    wrapper, and JDK compatibility.
-   If a secrets-related build step fails, verify local secret
    configuration.
-   If Firebase features fail, check Firebase project configuration and
    security rules.
