## RF01

```mermaid
sequenceDiagram
    actor Usuario
    participant Interface
    participant Controlador
    participant BancoDados
    participant NotificationService

    Usuario ->> Interface: _openForm()
    Interface ->> Usuario: showDialog()
    Usuario ->> Interface: TextField(), _pickImage()
    Interface ->> Controlador: medName, medTimes, medDose
    Controlador ->> Controlador: Validar Campos (RF02)

    alt Dados inválidos
        Controlador ->> Interface: Retorna erro
        Interface ->> Usuario: Exibe mensagem de erro
    else Dados válidos
        Controlador ->> BancoDados: INSERT/UPDATE medicine
        BancoDados -->> Controlador: Confirmação
        Controlador ->> NotificationService: scheduleNotification()
        NotificationService -->> Controlador: notificationId
        Controlador ->> Interface: Cadastro bem-sucedido
        Interface ->> Usuario: Exibe confirmação
    end
```

---

## RF03

```mermaid
sequenceDiagram
    actor Usuario
    participant Interface
    participant Controlador
    participant BancoDados
    participant Autenticacao as LocalAuth
    participant Modelo as MedicineModel

    Usuario ->> Interface: Abrir detalhes do medicamento
    Interface ->> Usuario: Exibe horários e doses restantes

    Usuario ->> Interface: Tap "Marcar como Tomado"
    Interface ->> Controlador: _markDose(med, dataAtual)

    alt Exige biometria
        Controlador ->> Autenticacao: authenticate()
        Autenticacao ->> Usuario: Solicita biometria
        Usuario ->> Autenticacao: Fornece biometria
        Autenticacao -->> Controlador: Autorizado
    else Biometria desativada
        Controlador ->> Controlador: Prossegue sem autenticação
    end

    Controlador ->> Modelo: Atualizar takenDoses
    Modelo -->> Controlador: OK

    Controlador ->> BancoDados: UPDATE medicine (takenDoses)
    BancoDados -->> Controlador: Atualizado

    Controlador ->> Interface: showSnackBar("Tomado")
    Interface ->> Usuario: Exibe confirmação

```

---

## RF04

```mermaid
sequenceDiagram
    participant Controlador
    participant DBHelper
    participant SQLite
    participant Modelo as MedicineModel

    Controlador ->> DBHelper: getInstance()

    alt Primeiro acesso
        DBHelper ->> SQLite: openDatabase("medic.db")
        SQLite ->> SQLite: CREATE TABLE IF NOT EXISTS
        SQLite -->> DBHelper: Instância criada
    else Banco já carregado
        DBHelper -->> Controlador: Retorna instância existente
    end

    Controlador ->> DBHelper: insertMedicine(medicine)
    DBHelper ->> Modelo: toMap()
    Modelo -->> DBHelper: Map
    DBHelper ->> SQLite: INSERT medicine
    SQLite -->> DBHelper: id
    DBHelper -->> Controlador: id

    Controlador ->> DBHelper: getMedicines(profileId)
    DBHelper ->> SQLite: SELECT * FROM medicine
    SQLite -->> DBHelper: Lista
    DBHelper ->> Modelo: fromMap() x N
    Modelo -->> DBHelper: Objetos
    DBHelper -->> Controlador: Lista de medicamentos

    Controlador ->> DBHelper: updateMedicine(medicine)
    DBHelper ->> Modelo: toMap()
    DBHelper ->> SQLite: UPDATE medicine
    SQLite -->> DBHelper: OK
    DBHelper -->> Controlador: OK

    Controlador ->> DBHelper: deleteMedicine(id)
    DBHelper ->> SQLite: DELETE FROM medicine WHERE id = ?
    SQLite -->> DBHelper: OK
    DBHelper -->> Controlador: OK
```

---

## RF05

```mermaid
sequenceDiagram
    participant Aplicacao as Main
    participant NotificationService
    participant FlutterNotif as FlutterLocalNotifications
    participant TZ as TimezoneService
    participant Modelo as MedicineModel
    participant OS
    actor Usuario

    Aplicacao ->> TZ: initializeTimeZones()
    TZ -->> Aplicacao: OK

    Aplicacao ->> TZ: getLocalTimezone()
    TZ -->> Aplicacao: timezone_name

    Aplicacao ->> TZ: setLocalLocation()
    TZ -->> Aplicacao: OK

    Aplicacao ->> NotificationService: init()
    NotificationService ->> FlutterNotif: initializationSettings()
    FlutterNotif -->> NotificationService: Plugin inicializado
    NotificationService -->> Aplicacao: init() concluído

    Aplicacao ->> NotificationService: scheduleNotification()
    NotificationService ->> Modelo: medTimes[i]
    Modelo -->> NotificationService: TimeOfDay

    NotificationService ->> TZ: Criar TZDateTime
    TZ -->> NotificationService: Data agendada

    NotificationService ->> FlutterNotif: zonedSchedule()
    FlutterNotif ->> OS: Registrar notificação
    OS -->> FlutterNotif: ID
    FlutterNotif -->> NotificationService: OK
    NotificationService -->> Aplicacao: Notificação agendada

    OS ->> Usuario: Exibe notificação
    Usuario ->> OS: Tap
    OS ->> Aplicacao: onSelectNotification()
    Aplicacao ->> Usuario: App aberto com detalhes

```

---

## RF18
```mermaid
sequenceDiagram
    actor Usuario
    participant Aplicacao
    participant Armazenamento as SharedPreferences
    participant Interface as WelcomeScreen
    participant InterfaceHome as HomeScreen

    Usuario ->> Aplicacao: main()
    Aplicacao ->> Armazenamento: getBool("seenWelcome")
    Armazenamento -->> Aplicacao: false

    alt Primeiro acesso
        Aplicacao ->> Interface: show WelcomeScreen()
        Interface ->> Usuario: Exibe mensagem e logo
        Usuario ->> Interface: Tap "Entrar"
        Interface ->> Aplicacao: _goToHome()

        Aplicacao ->> Armazenamento: setBool("seenWelcome", true)
        Armazenamento -->> Aplicacao: OK

        Aplicacao ->> InterfaceHome: Navegar para HomeScreen
        InterfaceHome ->> Usuario: Exibe interface inicial
    else Usuário recorrente
        Aplicacao ->> InterfaceHome: show HomeScreen()
        InterfaceHome ->> Usuario: Exibe interface inicial
    end
```

---
