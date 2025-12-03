
```mermaid
---
title: Diagrama de Classes - App Cuida+ (Alinhado aos RFs)
---
classDiagram
    direction LR

  class Profile {
    +int id
    +String name
  }

  class Medicine {
    +int id
    +String medName
    +String medDose
    +List<TimeOfDay> medTimes
    +String? imagePath
    +String? observations
    +List<bool> daysOfWeek
    +int maxDoses
    +int profileId
  }

  class DatabaseHelper {
    +insertProfile(Profile)
    +getProfiles() List<Profile>
    +deleteProfile(int id)
    +getMedsByProfile(int profileId) List<Medicine>
  }

  class HomeScreen {
    -List<Profile> profiles
    -Profile? activeProfile
    +loadProfiles()
    +deleteProfile(Profile)
    +_showAddProfileDialog()
  }

  Profile "1" --> "*" Medicine : possui
  DatabaseHelper --> Profile
  DatabaseHelper --> Medicine
  HomeScreen --> Profile
  HomeScreen --> DatabaseHelper
```