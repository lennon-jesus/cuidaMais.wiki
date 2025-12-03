

```mermaid
flowchart TD
    %% Definição dos atores
    subgraph A [Atores]
        direction TB
        Usuário[Usuário<br>Paciente/Cuidador]
        Sistema[Sistema<br>Notificações]
    end

    %% Casos de uso do sistema
    subgraph CU [Casos de Uso]
        direction TB
        
        subgraph Gerenciamento_Medicamentos [Gerenciamento de Medicamentos]
            RF01[RF01 - Cadastrar medicamento]
            RF02[RF02 - Validar campos obrigatórios]
            RF03[RF03 - Editar medicamento]
            RF04[RF04 - Listar medicamentos]
            RF05[RF05 - Notificar medicamento]
            RF06[RF06 - Adicionar descrição]
            RF07[RF07 - Adicionar imagem]
            RF08[RF08 - Excluir medicamento]
        end

        subgraph Gerenciamento_Perfis [Gerenciamento de Perfis]
            RF10[RF10 - Criar Perfil]
            RF11[RF11 - Selecionar Perfil Ativo]
            RF12[RF12 - Excluir Perfil]
        end

        subgraph Relatorios_Backup [Relatórios e Backup]
            RF13[RF13 - Gerar Relatório]
            RF14[RF14 - Exportar Relatório]
            RF15[RF15 - Criar Backup]
            RF16[RF16 - Restaurar Backup]
        end

        subgraph Sistema_Config [Sistema e Configurações]
            RF09[RF09 - Visualizar calendário]
            RF17[RF17 - Reinicializar App]
            RF18[RF18 - Gerenciar onboarding]
        end
    end

    %% Relações entre casos de uso (includes/extends)
    RF01 -.->|inclui| RF02
    RF03 -.->|inclui| RF02
    RF16 -.->|inclui| RF02
    
    RF05 -.->|depende de| RF01
    RF05 -.->|depende de| RF03
    RF09 -.->|depende de| RF04
    RF13 -.->|depende de| RF11
    
    RF06 -.->|opcional em| RF01
    RF06 -.->|opcional em| RF03
    RF07 -.->|opcional em| RF01
    RF07 -.->|opcional em| RF03

    %% Conexões Atores -> Casos de Uso
    Usuário --> Gerenciamento_Medicamentos
    Usuário --> Gerenciamento_Perfis
    Usuário --> Relatorios_Backup
    Usuário --> Sistema_Config
    
    Sistema --> RF05
    
    %% Estilização
    classDef actor fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#000
    classDef useCase fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    classDef subsystem fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px,color:#000
    
    class Usuário,Sistema actor
    class RF01,RF02,RF03,RF04,RF05,RF06,RF07,RF08,RF09,RF10,RF11,RF12,RF13,RF14,RF15,RF16,RF17,RF18 useCase
    class Gerenciamento_Medicamentos,Gerenciamento_Perfis,Relatorios_Backup,Sistema_Config subsystem
    
    %% Legenda
    subgraph Legend [Legenda]
        direction LR
        L1[Actor]:::actor
        L2[Caso de Uso]:::useCase
        L3[Subsistema]:::subsystem
    end
```

---