
# Diagrama de Classes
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

---

# Diagrama Relacional
```mermaid
erDiagram
  PROFILE {
    int id PK
    string name
  }

  MEDICINE {
    int id PK
    string medName
    string medDose
    string imagePath
    string observations
    int maxDoses
    int profileId FK
  }

  PROFILE ||--o{ MEDICINE : "possui"
```


---

# Diagrama de Caso de Uso
```mermaid
---
title: Diagrama de Caso de Uso - App de Gerenciamento de Medicamentos
---
flowchart LR
 subgraph subGraph0["Gerenciar Medicamentos"]
  direction TB
   UC1("Cadastrar Medicamento")
   UC2("Consultar Medicamentos")
   UC3("Editar Medicamento")
   UC4("Excluir Medicamento")
 end

 subgraph subGraph1["Funções de Suporte"]
  direction TB
   S1("Validar Campos")
   S2("Adicionar Observações")
   S3("Adicionar Imagem")
 end

 subgraph subGraph2["Módulos Adicionais"]
  direction TB
   M1("Consultar Calendário")
   M2("Notificar Medicamento")
 end

 subgraph subGraph4["Gerenciar Perfis"]
  direction TB
   P1("Criar Perfil")
   P2("Selecionar Perfil Ativo")
   P3("Excluir Perfil")
 end

 subgraph subGraph3["Sistema Cuida+"]
    subGraph0
    subGraph1
    subGraph2
    subGraph4
 end

  Usuário["Usuário"] -- "RF01" --> UC1
  Usuário -- "RF04" --> UC2
  Usuário -- "RF03" --> UC3
  Usuário -- "RF08" --> UC4
  Usuário -- "RF09" --> M1
  Usuário -- "RF10" --> P1
  Usuário -- "RF11" --> P2
  Usuário -- "RF12" --> P3
  
  UC1 -. "RF02" .-> S1
  UC1 -. "RF06" .-> S2
  UC1 -. "RF07" .-> S3
  
  UC3 -. "RF02" .-> S1
  UC3 -. "RF06" .-> S2
  UC3 -. "RF07" .-> S3
  
  UC1 -- "RF05" --> M2
  UC3 -- "RF05" --> M2
  UC4 -- "RF05" --> M2
  
  M2 ----> Notifier["Sistema de Notificações"]

```

---

# Diagramas de Sequência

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
        Interface ->> Usuario: Mostra mensagem de erro
    else Dados válidos
        Controlador ->> BancoDados: INSERT medicine
        BancoDados -->> Controlador: Confirmação
        Controlador ->> NotificationService: scheduleNotification()
        NotificationService -->> Controlador: notificationId
        Controlador ->> Interface: Cadastro bem-sucedido
        Interface ->> Usuario: Confirmação exibida
    end
```

---

## RF05

```mermaid
sequenceDiagram
    actor Usuario
    participant Interface
    participant Controlador
    participant BancoDados
    participant NotificationService

    Usuario ->> Interface: _openForm()
    Interface ->> Controlador: _loadMed()
    Controlador ->> BancoDados: INSERT/UPDATE medicine
    BancoDados -->> Controlador: medName
    Controlador ->> NotificationService: scheduleNotification()
    NotificationService -->> Controlador: notificationId

    rect rgb(230,230,230)
    Note over NotificationService,Usuario: No horário programado
    NotificationService ->> Usuario: Exibe alerta
    Usuario ->> Interface: Interage com notificação
    Interface ->> Controlador: checkPermission()
    Controlador ->> BancoDados: UPDATE status notificação
    end
```

---

## RF12

```mermaid
sequenceDiagram
  participant U as Usuário
  participant UI as HomeScreen
  participant A as LocalAuth
  participant DBH as DatabaseHelper
  participant DB as Banco de Dados

  U ->> UI: Solicita exclusão do perfil
  UI ->> A: Autenticar usuário
  alt Autenticação válida
    A -->> UI: Autenticado
    UI ->> DBH: deleteProfile(profileId)
    DBH ->> DB: DELETE FROM profile WHERE id=?
    DB -->> DBH: Confirma exclusão
    DBH -->> UI: Sucesso
    UI -->> U: Perfil excluído
  else Falha
    A -->> UI: Autenticação falhou
    UI -->> U: Perfil não removido
  end
```

---

DIAGRAMA ENTIDADE-RELACIONAMENTO (DER) - INCREMENTO 4

+------------------+
|      PERFIL      |
+------------------+
| perfil_id (PK)   |
| nome             |
| idade            |
| observacoes      |
+------------------+
          |
          | 1:N
          |
+--------------------------+
|      MEDICAMENTO         |
+--------------------------+
| medicamento_id (PK)      |
| perfil_id (FK)           |
| nome                     |
| dose                     |
| quantidade               |
| tipo                     |
| observacoes              |
+--------------------------+
          |
          | 1:N
          |
+-----------------------------+
|      HORARIO_MEDICACAO      |
+-----------------------------+
| horario_id (PK)             |
| medicamento_id (FK)         |
| hora                        |
| repeticao_dias (lista bool) |
+-----------------------------+
          |
          | 1:N (novos incrementos)
          |
+--------------------------------+
|     HISTORICO_DOSES            |
+--------------------------------+
| historico_id (PK)              |
| perfil_id (FK)                 |
| medicamento_id (FK)            |
| data                           |
| hora                           |
| status (tomado, ignorado, etc) |
+--------------------------------+


+----------------------+
|     CONFIG_APP       |
+----------------------+
| config_id (PK)       |
| tema                 |
| seenWelcome (bool)   |
+----------------------+


+--------------------------+
|     BACKUP_ARQUIVO       |
+--------------------------+
| backup_id (PK)           |
| caminho_arquivo          |
| data_criado              |
| tipo (JSON compactado)   |
+--------------------------+
