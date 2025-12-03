%% Use Case Diagram - CuidaMais
%% Generated from:
%% - lib/models/medic.dart
%% - lib/models/profile.dart
%% - lib/db/dbhelper.dart
%% - lib/screens/home_screen.dart
%% - lib/main.dart
%% - Functional Requirements (RF01-RF17)
%% - Class Diagram and ER Diagram

```mermaid
graph TB
    subgraph System["🏥 CuidaMais - Medication Control System"]
        direction TB
        
        %% Use Cases - Medication Management
        UC01["<b>UC01</b><br/>Cadastrar Medicamento<br/>(RF01)"]
        UC02["<b>UC02</b><br/>Validar Campos Obrigatórios<br/>(RF02)"]
        UC03["<b>UC03</b><br/>Editar Medicamento<br/>(RF03)"]
        UC04["<b>UC04</b><br/>Listar Medicamentos<br/>(RF04)"]
        UC05["<b>UC05</b><br/>Notificar Medicamento<br/>(RF05)"]
        UC06["<b>UC06</b><br/>Adicionar Descrição/<br/>Observações<br/>(RF06)"]
        UC07["<b>UC07</b><br/>Adicionar Imagem<br/>ao Medicamento<br/>(RF07)"]
        UC08["<b>UC08</b><br/>Excluir Medicamento<br/>(RF08)"]
        UC09["<b>UC09</b><br/>Visualizar Rotina<br/>em Calendário<br/>(RF09)"]
        
        %% Use Cases - Profile Management
        UC10["<b>UC10</b><br/>Criar Perfil<br/>(RF10)"]
        UC11["<b>UC11</b><br/>Selecionar Perfil Ativo<br/>(RF11)"]
        UC12["<b>UC12</b><br/>Excluir Perfil<br/>(RF12)"]
        
        %% Use Cases - Reporting
        UC13["<b>UC13</b><br/>Gerar Relatório de<br/>Doses Passadas<br/>(RF13)"]
        UC14["<b>UC14</b><br/>Exportar Relatório<br/>(RF14)"]
        
        %% Use Cases - System Management
        UC15["<b>UC15</b><br/>Criar Backup Completo<br/>(RF15)"]
        UC16["<b>UC16</b><br/>Restaurar Sistema<br/>de Backup<br/>(RF16)"]
        UC17["<b>UC17</b><br/>Reinicializar Aplicativo<br/>Reset Geral<br/>(RF17)"]
        
        %% Supporting Use Cases (Internal/System)
        UC_Auth["<b>UC_Auth</b><br/>Autenticar Usuário<br/>(Biometria/PIN)"]
        UC_Notify["<b>UC_Notify</b><br/>Agendar Notificações"]
        UC_Persist["<b>UC_Persist</b><br/>Persistir Dados<br/>em Banco Local"]
        UC_Load["<b>UC_Load</b><br/>Carregar Dados<br/>do Banco"]
    end
    
    %% Actors
    User["👤<br/><b>Usuário Principal</b><br/>(Paciente/Responsável)"]
    System_Actor["⚙️<br/><b>Sistema</b><br/>(Background Tasks)"]
    
    %% Relationships - User to Use Cases (Medication Management)
    User -->|inclui| UC01
    User -->|inclui| UC03
    User -->|inclui| UC04
    User -->|inclui| UC06
    User -->|inclui| UC07
    User -->|inclui| UC08
    User -->|inclui| UC09
    
    %% Relationships - User to Use Cases (Profile Management)
    User -->|inclui| UC10
    User -->|inclui| UC11
    User -->|inclui| UC12
    
    %% Relationships - User to Use Cases (Reports)
    User -->|inclui| UC13
    User -->|inclui| UC14
    
    %% Relationships - User to Use Cases (System)
    User -->|inclui| UC15
    User -->|inclui| UC16
    User -->|inclui| UC17
    
    %% System Actor Relationships
    System_Actor -->|executa| UC05
    System_Actor -->|executa| UC_Auth
    System_Actor -->|executa| UC_Notify
    System_Actor -->|executa| UC_Persist
    System_Actor -->|executa| UC_Load
    
    %% Include Relationships (Mandatory)
    UC01 -->|<<include>>| UC02
    UC01 -->|<<include>>| UC_Persist
    
    UC03 -->|<<include>>| UC02
    UC03 -->|<<include>>| UC_Persist
    
    UC04 -->|<<include>>| UC_Load
    
    UC06 -->|<<include>>| UC01
    UC06 -->|<<include>>| UC03
    
    UC07 -->|<<include>>| UC01
    UC07 -->|<<include>>| UC03
    
    UC08 -->|<<include>>| UC_Auth
    UC08 -->|<<include>>| UC_Persist
    
    UC09 -->|<<include>>| UC_Load
    
    UC10 -->|<<include>>| UC_Persist
    
    UC11 -->|<<include>>| UC_Load
    UC11 -->|<<include>>| UC04
    
    UC12 -->|<<include>>| UC_Auth
    UC12 -->|<<include>>| UC_Persist
    
    UC13 -->|<<include>>| UC_Load
    
    UC14 -->|<<include>>| UC13
    
    UC15 -->|<<include>>| UC_Persist
    
    UC16 -->|<<include>>| UC_Auth
    UC16 -->|<<include>>| UC_Persist
    
    UC17 -->|<<include>>| UC_Auth
    UC17 -->|<<include>>| UC_Persist
    
    %% Extend Relationships (Optional)
    UC01 -->|<<extend>>| UC06
    UC01 -->|<<extend>>| UC07
    
    UC03 -->|<<extend>>| UC06
    UC03 -->|<<extend>>| UC07
    
    UC05 -->|<<extend>>| UC_Notify
    
    %% Generalization Relationships
    UC06 -.->|specializes| UC01
    UC07 -.->|specializes| UC01

    %% Styling
    style UC01 fill:#e1f5ff,stroke:#01579b,stroke-width:2px,color:#000
    style UC02 fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    style UC03 fill:#e1f5ff,stroke:#01579b,stroke-width:2px,color:#000
    style UC04 fill:#e1f5ff,stroke:#01579b,stroke-width:2px,color:#000
    style UC05 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    style UC06 fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#000
    style UC07 fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#000
    style UC08 fill:#ffebee,stroke:#b71c1c,stroke-width:2px,color:#000
    style UC09 fill:#e0f2f1,stroke:#004d40,stroke-width:2px,color:#000
    style UC10 fill:#fce4ec,stroke:#880e4f,stroke-width:2px,color:#000
    style UC11 fill:#fce4ec,stroke:#880e4f,stroke-width:2px,color:#000
    style UC12 fill:#ffebee,stroke:#b71c1c,stroke-width:2px,color:#000
    style UC13 fill:#f1f8e9,stroke:#33691e,stroke-width:2px,color:#000
    style UC14 fill:#f1f8e9,stroke:#33691e,stroke-width:2px,color:#000
    style UC15 fill:#ede7f6,stroke:#311b92,stroke-width:2px,color:#000
    style UC16 fill:#ede7f6,stroke:#311b92,stroke-width:2px,color:#000
    style UC17 fill:#ffccbc,stroke:#bf360c,stroke-width:2px,color:#000
    
    style UC_Auth fill:#f5f5f5,stroke:#616161,stroke-width:1px,stroke-dasharray: 5 5,color:#000
    style UC_Notify fill:#f5f5f5,stroke:#616161,stroke-width:1px,stroke-dasharray: 5 5,color:#000
    style UC_Persist fill:#f5f5f5,stroke:#616161,stroke-width:1px,stroke-dasharray: 5 5,color:#000
    style UC_Load fill:#f5f5f5,stroke:#616161,stroke-width:1px,stroke-dasharray: 5 5,color:#000
    
    style User fill:#fff9c4,stroke:#f57f17,stroke-width:3px,color:#000
    style System_Actor fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px,color:#000
    style System fill:#ffffff,stroke:#0277bd,stroke-width:3px,color:#000

---

Ator Principal: Usuário Principal
Pré-condições:
  - Perfil ativo deve estar selecionado (UC11)
  
Fluxo Principal:
  1. Usuário clica em "Adicionar Medicamento"
  2. Sistema exibe formulário em HomeScreen._openForm()
  3. Usuário preenche: nome, dosagem, horários, dias
  4. Usuário pode adicionar descrição (UC06)
  5. Usuário pode adicionar imagem (UC07)
  6. Usuário clica "Salvar"
  7. Sistema valida campos (UC02)
  8. Sistema persiste medicamento (UC_Persist)
  9. Sistema agenda notificações (UC05, UC_Notify)
  10. Sistema atualiza lista (UC04)

Fluxo Alternativo (Validação Falha):
  - Em passo 7: Se validação falha, retorna erro e mantém formulário
  - Origem: home_screen.dart:305-315

Pós-condições:
  - Medicamento criado no banco de dados
  - Notificações agendadas para todos os dias/horários configurados
  - Lista de medicamentos atualizada na UI
  
Origem do Código:
  - home_screen.dart:165-200 (formulário)
  - home_screen.dart:230-270 (persistência)
  - dbhelper.dart:45-60 (inserção no banco)
  - main.dart:80-120 (agendamento de notificações)