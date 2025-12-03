```mermaid
classDiagram
    direction TB

    class Profile {
      - int? id
      - String name
      + Profile(name: String)
      + Map<String,dynamic> toMap()
      + static Profile fromMap(Map<String,dynamic> map)
    }

    class Medicine {
      - int? id
      - int profileId
      - String medName
      - String medDose
      - List<TimeOfDay> medTimes
      - List<bool> daysOfWeek
      - int maxDoses
      - Map<String,int> takenDoses
      - String? imagePath
      - String? observations
      + Medicine(medName:String, medDose:String, medTimes:List<TimeOfDay>, daysOfWeek:List<bool>, maxDoses:int, profileId:int)
      + Map<String,dynamic> toMap()
      + static Medicine fromMap(Map<String,dynamic> map)
      + void addTimeOfDay(TimeOfDay time)
      + void removeTimeOfDay(TimeOfDay time)
      + void setDayOfWeek(int day, bool selected)
      + void markDoseTaken(DateTime date)
      + String getFormattedTimes()
      + String getFormattedDays()
    }

    class DatabaseHelper {
      - static Database? _db
      - static final DatabaseHelper _instance
      + static DatabaseHelper getInstance()
      + Future<Database> getDatabase()
      - Future<Database> _initDb()
      + Future<int> insertProfile(Profile profile)
      + Future<List<Profile>> getProfiles()
      + Future<int> deleteProfile(int id)
      + Future<int> insertMed(Medicine medicine)
      + Future<List<Medicine>> getMedsByProfile(int profileId)
      + Future<int> updateMed(Medicine medicine)
      + Future<int> deleteMed(int id)
    }

    class NotificationService {
      - static final NotificationService _instance
      - FlutterLocalNotificationsPlugin _notifications
      + static NotificationService getInstance()
      + Future<void> init()
      + Future<void> scheduleWeeklyNotification(int id, String title, String body, TimeOfDay time, int weekday)
      - TZDateTime _calculateScheduledDate(TimeOfDay time, int weekday)
    }

    class HomeScreen {
      - List<Medicine> _medicine
      - Profile? activeProfile
      - List<Profile> profiles
      - ImagePicker _picker
      - DatabaseHelper _dbHelper
      - NotificationService _notificationService
      - LocalAuthentication _localAuth
      + Future<bool> authenticateUser()
      + void loadProfiles()
      + void _showAddProfileDialog()
      + Future<void> _loadMed()
      + Future<String?> _pickImage()
      + List<DateTime> _getTwoWeeks()
      + void _openForm(Medicine? med)
      + Future<void> _markDose(Medicine med, DateTime date, bool taken)
      + Future<void> _removeMed(Medicine med)
      + Future<void> deleteProfile(Profile profile)
      + Widget build(BuildContext context)
    }

    class WelcomeScreen {
      + Future<void> _goToHome(BuildContext context)
      + Widget build(BuildContext context)
    }

    class MedApp {
      - bool showWelcome
      + Widget build(BuildContext context)
    }

    %% Relationships
    Profile "1" o-- "*" Medicine : contains
    HomeScreen "1" --> "*" Medicine : manages/displays
    HomeScreen "1" --> "*" Profile : manages/uses
    DatabaseHelper -- Profile : persists
    DatabaseHelper -- Medicine : persists
    NotificationService -- Medicine : schedules
    HomeScreen --> DatabaseHelper : uses (singleton)
    HomeScreen --> NotificationService : uses (singleton)
    WelcomeScreen --|> HomeScreen : precedes/related (navigation)
    MedApp --> HomeScreen : launches
    MedApp --> WelcomeScreen : conditionally displays
```

---

## Dicionário de Dados

### Classe: Profile
Fonte: lib/models/profile.dart (lines 1-30), lib/db/dbhelper.dart (lines 15-20), lib/screens/home_screen.dart (ex.: lines ~110-130)

- id
  - Tipo: int?
  - Restrições: chave primaria, auto-increment 
  - Descrição: Identificador único do perfil.
  - Fonte: dbhelper.dart:16

- name
  - Tipo: String
  - Restrições: não nulo, tamanho prático <=255
  - Descrição: Nome do perfil (usuário ou familiar)
  - Fonte: profile.dart:1-30, home_screen.dart:113

Métodos principais:
- toMap(): Map<String,dynamic>
  - Serializa {id, name} para persistência.
  - Fonte inferida: profile.dart (construtor/serialização padrão).
- fromMap(map): Profile
  - Desserializa registro do DB em objeto Profile.

Pre-condições:
- CREATE: name não deve ser vazio (home_screen.dart:113)
- DELETE: pode exigir autenticação (home_screen.dart:80)

---

### Classe: Medicine
Fonte: lib/models/medic.dart (lines 1-70), lib/db/dbhelper.dart (lines 21-30), lib/screens/home_screen.dart (ex.: lines 150-750)

- id
  - Tipo: int?
  - Restrições: chave primaria, auto-increment
  - Descrição: Identificador único do medicamento.
  - Fonte: dbhelper.dart:22

- profileId
  - Tipo: int
  - Restrições: foreign key → Profile.id, não nulo
  - Descrição: Perfil proprietário do registro.
  - Fonte: dbhelper.dart:27, home_screen.dart:180

- medName
  - Tipo: String
  - Restrições: não nulo, min 1 char, max ~255
  - Descrição: Nome comercial/generico do medicamento.
  - Fonte: dbhelper.dart:23, home_screen.dart:305

- medDose
  - Tipo: String
  - Restrições: não nulo, ex.: "500mg", "2 pills"
  - Descrição: Dosagem/instrução de dose.
  - Fonte: dbhelper.dart:24, home_screen.dart:310

- medTimes
  - Tipo: List<TimeOfDay> (serializado como JSON array no DB)
  - Restrições: pelo menos 1 horário, máximo prático ~10
  - Descrição: Horários do dia em que a dose deve ser tomada.
  - Fonte: dbhelper.dart:25, home_screen.dart:315, home_screen.dart:380

- daysOfWeek
  - Tipo: List<bool> (7 elementos)
  - Restrições: índice 0=Seg .. 6=Dom, pelo menos 1 true
  - Descrição: Dias da semana selecionados para administração.
  - Fonte: dbhelper.dart:26, home_screen.dart:170

- maxDoses
  - Tipo: int
  - Restrições: >=0
  - Descrição: Número máximo de doses (por período/contexto do app).
  - Fonte: dbhelper.dart:28, home_screen.dart:172

- takenDoses
  - Tipo: Map<String,int>  (ex.: {"2025-12-01":1})
  - Restrições: chaves datas ISO yyyy-mm-dd, valores inteiros >=0
  - Descrição: Contador de doses tomadas por data para rastrear adesão.
  - Fonte: medic.dart, home_screen.dart:560 (decremento/registro de doses)

- imagePath
  - Tipo: String?
  - Restrições: caminho/URI local válido
  - Descrição: Caminho local da imagem do medicamento.
  - Fonte: dbhelper.dart:24, home_screen.dart:540, home_screen.dart:635

- observations
  - Tipo: String?
  - Restrições: max ~500 chars (UI)
  - Descrição: Observações adicionais sobre o medicamento.
  - Fonte: dbhelper.dart:25, home_screen.dart:490, home_screen.dart:640

Métodos principais:
- toMap() / fromMap(map)
  - Serialização/desserialização para persistência JSON/SQLite.
  - Fonte: medic.dart
- addTimeOfDay(time), removeTimeOfDay(time)
  - Modificam medTimes; garantem unicidade.
  - Fonte: medic.dart
- setDayOfWeek(day, selected)
  - Ajusta daysOfWeek[day] = selected.
  - Fonte: medic.dart
- markDoseTaken(date)
  - Registra increment/decrement em takenDoses e atualiza maxDoses se aplicável.
  - Fonte: home_screen.dart:560
- getFormattedTimes(), getFormattedDays()
  - Retornam representações legíveis para UI.
  - Fonte: medic.dart/home_screen.dart

Pre-condições e regras de negócio (resumido):
- medTimes não pode estar vazio ao salvar um medicamento (home_screen.dart:315,380).
- daysOfWeek deve ter ao menos 1 dia selecionado (home_screen.dart:170).
- Ao marcar dose como tomada, takenDoses é atualizado e, dependendo da lógica, maxDoses é decrementado (home_screen.dart:560).
- Imagem é opcional; ao selecionar, path salvo em imagePath (home_screen.dart:540).

Rastreabilidade:
- medName → dbhelper.dart:23, home_screen.dart:305
- medTimes → dbhelper.dart:25, home_screen.dart:315,380
- takenDoses / marcação → home_screen.dart:560

---

### Classe: DatabaseHelper 
Fonte: lib/db/dbhelper.dart (lines 1-120)

- Responsabilidade: Singleton responsável por criar/abrir DB, CRUD de Profile e Medicine.
- Principais tabelas: profiles, medicines (colunas conforme atributos acima).
- Observações: funções retornam Future<> para operações assíncronas com SQLite.

---

### Classe: NotificationService 
Fonte: inferido dos arquivos listados (notification schedule mention)

- Responsabilidade: inicializar plugin local de notificações e agendar notificações semanais baseadas em medTimes e daysOfWeek.
- Método importante: scheduleWeeklyNotification(...) — calcula próxima data útil e agenda.

---

### Classe: HomeScreen 
Fonte: lib/screens/home_screen.dart (lines 1-750+)

- Responsabilidade: UI principal; carrega perfis, medicamentos, permite CRUD, captura imagens, autenticação biométrica para ações sensíveis e registra doses tomadas.
- Usa DatabaseHelper (singleton) para persistência.
- Usa NotificationService para agendamento de lembretes.
- Regras UX importantes: criação de perfil bloqueada por nome vazio; exclusão de perfil pode limpar activeProfile; telas de confirmação para remoção.

---