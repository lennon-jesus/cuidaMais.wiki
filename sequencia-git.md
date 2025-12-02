# 1-

@startuml Authentication_and_Welcome
autonumber
actor User
participant "main.dart\n(App Initialization)" as MainApp
participant "SharedPreferences" as SharedPrefs
participant "WelcomeScreen" as Welcome
participant "HomeScreen" as Home

User -> MainApp: main()
activate MainApp
MainApp -> SharedPrefs: getBool("seenWelcome")
activate SharedPrefs
SharedPrefs --> MainApp: false (first time)
deactivate SharedPrefs

alt First Access
    MainApp -> Welcome: show WelcomeScreen()
    activate Welcome
    Welcome -> User: Display welcome message\n& logo
    User -> Welcome: Tap "Entrar" button
    Welcome -> MainApp: _goToHome(context)
    deactivate Welcome
    
    MainApp -> SharedPrefs: setBool("seenWelcome", true)
    activate SharedPrefs
    SharedPrefs --> MainApp: saved
    deactivate SharedPrefs
    
    MainApp -> Home: Navigate to HomeScreen
    activate Home
    Home -> User: Display home interface
    deactivate Home
else Returning User
    MainApp -> Home: show HomeScreen()
    activate Home
    Home -> User: Display home interface
    deactivate Home
end

deactivate MainApp

note over MainApp, Home
  **Source Files:**
  - lib/main.dart (lines 0-150)
  - WelcomeScreen class (lines 95-150)
  - MedApp.build() (lines 75-90)
end note
@enduml

# 2-

@startuml Medicine_Registration_Flow
autonumber
actor User
participant "HomeScreen\n(UI)" as UI
participant "home_screen.dart\n(_openForm)" as Controller
participant "ImagePicker" as ImagePicker
participant "DatabaseHelper" as DB
participant "NotificationService" as NotifService

User -> UI: Tap "Adicionar Medicamento"
activate UI

UI -> Controller: _openForm()
activate Controller

Controller -> UI: showDialog(AlertDialog)
activate UI
UI -> User: Display form fields\n(name, dose, times, days)

User -> UI: Enter medication details\nmedName, medDose, daysOfWeek
UI -> Controller: Update variables

User -> UI: Tap "Adicionar Imagem"
UI -> Controller: _pickImage()
activate Controller
Controller -> ImagePicker: ImagePicker.pickImage()
activate ImagePicker
ImagePicker --> Controller: image path
deactivate ImagePicker
Controller -> UI: Display selected image
deactivate Controller

User -> UI: Select times\n(medTimes list)
UI -> Controller: Update TimeOfDay list

User -> UI: Tap "Salvar"
deactivate UI

Controller -> Controller: Validate fields\n(medName, medTimes, maxDoses)
alt Validation fails
    Controller -> UI: Show error message
    UI -> User: Display validation errors
else Validation succeeds
    Controller -> DB: Insert/Update medicine
    activate DB
    DB -> DB: toMap() conversion
    DB --> Controller: medName saved
    deactivate DB
    
    Controller -> NotifService: scheduleNotification()\nfor each time
    activate NotifService
    NotifService -> NotifService: Configure notification\n(time, title, body)
    NotifService --> Controller: Notifications scheduled
    deactivate NotifService
    
    Controller -> UI: showSnackBar("Medicamento salvo")
    UI -> User: Display success message
    
    Controller -> Controller: Reload medicine list\n_loadMedicines()
end

deactivate Controller

note over Controller, NotifService
  **Source Files:**
  - lib/home_screen.dart (lines 157-400+)
  - _openForm() method
  - Medicine.toMap() (lib/models/medic.dart)
  - NotificationService.init() (lib/main.dart)
end note
@enduml

# 3-

@startuml Dose_Tracking_Flow
autonumber
actor User
participant "HomeScreen\n(UI)" as UI
participant "home_screen.dart\n(_markDose)" as Controller
participant "Medicine Model" as Model
participant "DatabaseHelper\n(CRUD)" as DB
participant "LocalAuth" as Auth

User -> UI: View medicine details\nExpansionTile
activate UI

UI -> User: Display medication info\n(times, doses remaining)

User -> UI: Tap "Marcar como Tomado"
activate UI

UI -> Controller: _markDose(med, DateTime.now(), true)
activate Controller

alt Requires Biometric Auth
    Controller -> Auth: LocalAuthentication.authenticate()
    activate Auth
    Auth -> User: Request fingerprint/face
    User -> Auth: Provide biometric
    Auth --> Controller: true (authenticated)
    deactivate Auth
else Auth disabled
    Controller -> Controller: Skip authentication
end

Controller -> Model: Update takenDoses map\n{'2025-09-23': 1}
activate Model
Model -> Model: Parse DateTime key
deactivate Model

Controller -> DB: Update medicine record\n(updateMedicine)
activate DB
DB -> DB: Execute SQL UPDATE\n(takenDoses field)
DB --> Controller: Update successful
deactivate DB

Controller -> UI: showSnackBar\n("Medicamento marcado como tomado")
deactivate Controller

UI -> User: Display success feedback
deactivate UI

Controller -> Controller: Reload _medicine list\n(refresh UI state)

note over Controller, DB
  **Source Files:**
  - lib/home_screen.dart (lines 616-670)
  - _markDose() method
  - lib/models/medic.dart (takenDoses)
  - lib/db/dbhelper.dart (updateMedicine)
  - LocalAuth integration (line 22-25)
end note
@enduml

# 4-

@startuml Database_Operations
autonumber
participant "Controller\n(home_screen.dart)" as Controller
participant "DatabaseHelper\n(Singleton)" as DBHelper
participant "SQLite\nDatabase" as SQLite
participant "Medicine Model" as Model

Controller -> DBHelper: getInstance() or new()
activate DBHelper
note over DBHelper: Singleton pattern\n_instance

DBHelper -> DBHelper: get database property
activate DBHelper

alt First access
    DBHelper -> SQLite: openDatabase('medic.db')
    activate SQLite
    SQLite -> SQLite: CREATE TABLE IF NOT EXISTS\nprofiles, medicine
    SQLite --> DBHelper: Database instance
    deactivate SQLite
    DBHelper -> DBHelper: Set _db property
else Cached
    DBHelper --> DBHelper: Return existing _db
end
deactivate DBHelper
DBHelper --> Controller: Database ready
deactivate DBHelper

Controller -> DBHelper: insertMedicine(medicine)
activate DBHelper

DBHelper -> Model: medicine.toMap()
activate Model
Model --> DBHelper: Map<String, dynamic>
deactivate Model

DBHelper -> SQLite: INSERT INTO medicine\nVALUES (medName, medDose,...)
activate SQLite
SQLite -> SQLite: Generate auto-increment id
SQLite --> DBHelper: id
deactivate SQLite

DBHelper --> Controller: Future<int> (id)
deactivate DBHelper

Controller -> DBHelper: getMedicines(profileId)
activate DBHelper

DBHelper -> SQLite: SELECT * FROM medicine\nWHERE profileId = ?
activate SQLite
SQLite --> DBHelper: List<Map>
deactivate SQLite

DBHelper -> Model: Medicine.fromMap() x N
activate Model
Model --> DBHelper: List<Medicine>
deactivate Model

DBHelper --> Controller: medicines
deactivate DBHelper

Controller -> DBHelper: updateMedicine(medicine)
activate DBHelper

DBHelper -> Model: medicine.toMap()
DBHelper -> SQLite: UPDATE medicine\nSET medName=?, medDose=?...
activate SQLite
SQLite --> DBHelper: rowsAffected
deactivate SQLite

DBHelper --> Controller: Future<void>
deactivate DBHelper

Controller -> DBHelper: deleteMedicine(id)
activate DBHelper

DBHelper -> SQLite: DELETE FROM medicine\nWHERE id = ?
activate SQLite
SQLite --> DBHelper: rowsAffected
deactivate SQLite

DBHelper --> Controller: Future<void>
deactivate DBHelper

note over DBHelper, Model
  **Source Files:**
  - lib/db/dbhelper.dart (complete)
  - Database initialization (lines 10-30)
  - CRUD operations (lines 32-90)
  - lib/models/medic.dart (toMap/fromMap)
  - Tables: profiles, medicine
end note
@enduml

# 5 -

@startuml Notification_System_Flow
autonumber
participant "main.dart\n(App Startup)" as Main
participant "NotificationService" as NotifService
participant "FlutterLocalNotifications" as FlutterNotif
participant "Timezone Service" as TZ
participant "Medicine Model" as Model
participant "User Device\n(OS)" as OS
participant "User" as User

Main -> Main: main() async
activate Main

Main -> TZ: initializeTimeZones()
activate TZ
TZ -> TZ: Load timezone database
TZ --> Main: done
deactivate TZ

Main -> TZ: FlutterTimezone.getLocalTimezone()
activate TZ
TZ --> Main: timezone_name (e.g., 'America/Sao_Paulo')
deactivate TZ

Main -> TZ: tz.setLocalLocation()
activate TZ
TZ --> Main: Local timezone set
deactivate TZ

Main -> NotifService: NotificationService().init()
activate NotifService

NotifService -> FlutterNotif: initializationSettings\n(Android + iOS)
activate FlutterNotif

FlutterNotif -> FlutterNotif: AndroidInitializationSettings\n(importance: max, priority: high)
FlutterNotif -> FlutterNotif: DarwinInitializationSettings

FlutterNotif -> NotifService: Plugin initialized
deactivate FlutterNotif

NotifService --> Main: init() complete
deactivate NotifService

deactivate Main

... (User interacts with app, adds medicines) ...

Main -> NotifService: scheduleNotification()\nfor each medicine time
activate NotifService

NotifService -> Model: medicine.medTimes[i]
activate Model
Model --> NotifService: TimeOfDay (e.g., 08:00)
deactivate Model

NotifService -> TZ: Create tz.TZDateTime\nfor notification
activate TZ
TZ -> TZ: Convert TimeOfDay to\ndaily recurring schedule
TZ --> NotifService: tz.TZDateTime
deactivate TZ

NotifService -> FlutterNotif: zonedScheduleFromUrl()\nwith matchDateTimeComponents\n(DateTimeComponents.dayOfWeekAndTime)
activate FlutterNotif

FlutterNotif -> OS: Register notification\nwith Android/iOS scheduler
activate OS

OS -> OS: Schedule recurring daily\nnotification

OS --> FlutterNotif: Notification ID
deactivate OS

FlutterNotif --> NotifService: notificationId
deactivate FlutterNotif

NotifService --> Main: scheduled
deactivate NotifService

== At Scheduled Time ==

OS -> OS: Wake up at scheduled time
OS -> User: Display notification\n(title: "Medicamento",\nbody: "Hora de tomar...")

User -> OS: Tap notification
OS -> Main: onSelectNotification callback
activate Main

Main -> Main: Handle notification\n(open app, show details)

Main --> User: App brought to foreground
deactivate Main

note over NotifService, OS
  **Source Files:**
  - lib/main.dart (lines 23-65)
  - NotificationService class
  - init() method
  - scheduleNotification() calls
  - Dependencies:
    - flutter_local_notifications: ^18.0.0
    - timezone: ^0.9.2
    - flutter_timezone: ^4.1.1
  - Android config: AndroidScheduleMode.exactAllowWhileIdle
  - Importance: Importance.max, Priority.high
end note
@enduml


