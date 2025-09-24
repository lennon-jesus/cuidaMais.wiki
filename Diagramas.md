
# Diagrama de Classes
```mermaid
---
title: Diagrama de Classes - App Cuida+ (Alinhado aos RFs)
---
classDiagram
    direction LR

    class Usuario {
        -idUsuario
        -nome
    }

    class Medicamento {
        -idMedicamento
        -nome
        -dosagem
        -dataInicio
        -dataFim
        -observacoes 
        -caminhoImagem 
        +salvar() 
        +excluir() 
        +listarTodos()
        +validarCampos() 
    }

    class Horario {
        -idHorario
        -hora: string
    }

    class HistoricoDose {
        -idHistorico
        -dataHoraTomada: datetime
        +marcarComoTomada()
    }

    class Notificacao {
        -idNotificacao
        -mensagem: string
        -dataHoraAgendada: datetime
        +agendar()
        +cancelar()
    }

    Usuario "1" -- "0..*" Medicamento : 
    Medicamento "1" -- "1..*" Horario : 
    Medicamento "1" -- "0..*" HistoricoDose :  
    Horario -- Notificacao :  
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
 subgraph subGraph3["Sistema Cuida+"]
    subGraph0
    subGraph1
    subGraph2
 end
  Usuário["Usuário"] -- "RF01" --> UC1
  Usuário -- "RF04" --> UC2
  Usuário -- "RF03" --> UC3
  Usuário -- "RF08" --> UC4
  Usuário -- "RF09" --> M1
  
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