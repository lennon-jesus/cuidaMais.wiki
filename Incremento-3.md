# Requisitos Funcionais – Etapa Incremental

## RF13 – Seleção de Perfil Ativo

- *Função:*  
  Permitir que o usuário selecione um perfil previamente cadastrado para exibir e gerenciar apenas os medicamentos associados a este perfil.

- *Descrição:*  
  O sistema deve apresentar uma lista de perfis cadastrados, onde o usuário selecionará o perfil ativo. Após a seleção, o sistema carregará exclusivamente os medicamentos vinculados a este perfil, atualizando a interface e o estado da aplicação.

- *Entrada:*  
  Seleção do perfil pelo usuário no menu suspenso (DropDownButton).

- *Origem:*  
  Interface de usuário (HomeScreen), via evento onChanged do DropdownButton.

- *Saída:*  
  Lista de medicamentos vinculados ao perfil selecionado.

- *Destino:*  
  Interface de listagem de medicamentos (ListView da HomeScreen).

- *Ação (detalhada):*  
  1. O evento onChanged do DropdownButton dispara na HomeScreen.  
  2. A HomeScreen chama o método _loadMed(profileId).  
  3. _loadMed(profileId) invoca o DAO responsável (medicamentoDAO / DatabaseHelper) e executa a query SQL:
     sql
     SELECT * FROM medicamentos WHERE perfil_id = ?;
     
  4. Os resultados são convertidos em objetos Medicine e atribuídos à lista _medicine.  
  5. A tela é atualizada via setState() e ListView.builder() renderiza apenas os medicamentos retornados.

- *Pré-condição:*  
  Deve existir ao menos um perfil cadastrado no banco de dados (tb_perfis).

- *Pós-condição:*  
  O perfil selecionado torna-se o perfil ativo; operações de CRUD de medicamento passam a ser relativas a esse perfil.

- *Efeitos colaterais:*  
  A mudança de perfil descarrega a lista anterior e pode ocultar medicamentos pertencentes a outros perfis.

---

## RF14 – Configuração Personalizada de Notificações de Medicamentos

- *Função:*  
  Permitir que o usuário configure notificações personalizadas para cada medicamento cadastrado, incluindo opções de antecipar, atrasar ou desativar lembretes.

- *Descrição:*  
  O sistema deve oferecer ao usuário opções de como deseja ser notificado (no horário exato, antecipado, atrasado ou sem notificação). Essas configurações devem ser armazenadas no banco de dados e refletidas na programação de alertas locais.

- *Entrada:*  
  Seleção do tipo de notificação no formulário de cadastro/edição do medicamento (por exemplo: NotificationType.none, NotificationType.onTime, NotificationType.early, NotificationType.late).

- *Origem:*  
  Tela de cadastro/edição do medicamento (_openForm() / MedicamentoFormScreen).

- *Saída:*  
  Agendamento de notificação no dispositivo conforme as configurações escolhidas (ou cancelamento, se “sem notificação”).

- *Destino:*  
  Serviço de notificação local (NotificationService) e registros de agendamento do sistema de notificações.

- *Ação (detalhada):*  
  1. No formulário, o usuário seleciona a opção de notificação; o valor fica em notificationType.  
  2. Ao salvar (novo registro ou edição), a camada de persistência executa:
     sql
     INSERT INTO medicamentos (nome, dosagem, medTimes, daysOfWeek, notificationType, profile_id, ...)
     VALUES (?, ?, ?, ?, ?, ?, ...);
     
     ou
     sql
     UPDATE medicamentos SET ... WHERE id = ?;
     
     usando DatabaseHelper.insertMed(novoMed) ou DatabaseHelper.updateMed(med).  
  3. Após persistência bem-sucedida, o código chama NotificationService.scheduleWeeklyNotification(...) para cada horário/dia configurado; para adiantamento ou atraso o tempo é ajustado (ex.: time.subtract(Duration(minutes: 5)) ou time.add(Duration(minutes: 5))).  
  4. Se o usuário selecionar NotificationType.none, o sistema chama NotificationService.cancel(id) para remover agendamentos anteriores associados ao id do medicamento.

- *Pré-condição:*  
  O medicamento deve possuir ao menos um horário configurado e um id (quando edição).

- *Pós-condição:*  
  Notificações são agendadas/canceladas de acordo com a escolha do usuário.

- *Efeitos colaterais:*  
  Alterações sobrescrevem agendamentos anteriores; discrepâncias no relógio do dispositivo podem causar disparos fora do horário esperado.

---

## RF15 – Troca de Tema do Aplicativo (Claro, Escuro e Automático)

- *Função:*  
  Permitir ao usuário selecionar o tema de exibição do aplicativo entre modo claro, escuro ou automático (baseado no sistema operacional).

- *Descrição:*  
  O sistema oferece uma interface de seleção de tema, salvando a preferência localmente e aplicando-a imediatamente em todas as telas.

- *Entrada:*  
  Escolha do tema pelo usuário (opções: system, light, dark).

- *Origem:*  
  Tela de configurações (SettingsScreen) / método _changeTheme().

- *Saída:*  
  Interface atualizada com o tema selecionado.

- *Destino:*  
  MaterialApp (via ThemeData e themeMode).

- *Ação (detalhada):*  
  1. Usuário seleciona um RadioListTile em SettingsScreen.  
  2. SettingsScreen retorna o novo tema via Navigator.pop(context, _selectedTheme).  
  3. MedApp._changeTheme(AppThemeMode mode) é chamado; persiste em SharedPreferences:
     dart
     prefs.setInt('themeMode', mode.index);
     
  4. setState() na MedApp atualiza _themeMode e MaterialApp aplica ThemeMode.light / ThemeMode.dark / ThemeMode.system.

- *Pré-condição:*  
  O app deve estar em execução e SharedPreferences acessível.

- *Pós-condição:*  
  Tema salvo e aplicado; persistido para reinicializações.

- *Efeitos colaterais:*  
  Alterações visuais imediatas podem causar desconforto; algumas telas podem apresentar contraste diferente até recarregar.

---

## RF16 – Exibição de Tela de Boas-Vindas (Primeiro Acesso)

- *Função:*  
  Exibir uma tela de boas-vindas na primeira execução do aplicativo, apresentando um breve tutorial e opções de configuração inicial.

- *Descrição:*  
  O sistema deve verificar se é a primeira inicialização. Caso positivo, exibe uma tela introdutória com mensagens de boas-vindas, resumo das funcionalidades e opção de pular ou continuar.

- *Entrada:*  
  Primeira execução do aplicativo no dispositivo.

- *Origem:*  
  Rotina de inicialização no main() que consulta SharedPreferences (seenWelcome).

- *Saída:*  
  Exibição da tela WelcomeScreen com botão “Entrar” / “Pular”.

- *Destino:*  
  WelcomeScreen → ao finalizar, grava seenWelcome = true e navega para HomeScreen.

- *Ação (detalhada):*  
  1. main() lê:
     dart
     final prefs = await SharedPreferences.getInstance();
     final seenWelcome = prefs.getBool('seenWelcome') ?? false;
     
  2. Se seenWelcome == false, MedApp inicia com showWelcome = true e WelcomeScreen é exibida.  
  3. Ao pressionar “Entrar”, WelcomeScreen._goToHome() executa:
     dart
     await prefs.setBool('seenWelcome', true);
     Navigator.pushReplacement(... HomeScreen ...);
     

- *Pré-condição:*  
  Nenhuma; aplica-se apenas na primeira execução.

- *Pós-condição:*  
  seenWelcome fica true e a tela não é exibida novamente.

- *Efeitos colaterais:*  
  A primeira inicialização pode demorar um pouco mais; uso de memória temporário.

---

## RF17 – Compartilhamento de Informações de Medicamento

- *Função:*  
  Permitir o compartilhamento das informações de medicamentos por texto, via aplicativos externos (ex.: WhatsApp, e-mail).

- *Descrição:*  
  O sistema deve gerar automaticamente uma mensagem com o nome do medicamento, dose, horário e data, permitindo o envio via aplicativos de terceiros.

- *Entrada:*  
  Ação do usuário sobre o botão “Compartilhar medicamento” (ícone Icons.share).

- *Origem:*  
  ListTile / ExpansionTile do medicamento na HomeScreen.

- *Saída:*  
  Texto formatado com as informações da medicação.

- *Destino:*  
  Aplicativo de compartilhamento escolhido pelo usuário (através do share_plus).

- *Ação (detalhada):*  
  1. Usuário pressiona o botão de compartilhar; gerarTextoCompartilhamento(Medicine med) é chamado.  
  2. A função monta a String com data/hora formatadas:
     dart
     final String texto = "Olá, ${profile.name}. Você possui agendada a medicação ${med.medName} (${med.medDose}) às ${horarios} do dia ${data}.";
     
  3. Chama Share.share(texto) do pacote share_plus.  
  4. Não há alteração em banco de dados (nenhuma query SQL).

- *Pré-condição:*  
  O medicamento deve estar cadastrado e carregado na lista.

- *Pós-condição:*  
  O texto é enviado ao aplicativo de terceiros; nenhuma modificação de dados internos.

- *Efeitos colaterais:*  
  Possível exposição de dados sensíveis se compartilhado sem consentimento.

---

## RF18 – Confirmação de Cancelamento de Ação

- *Função:*  
  Evitar o cancelamento acidental de operações críticas (como cadastro, edição ou exclusão).

- *Descrição:*  
  O sistema deve solicitar confirmação do usuário antes de cancelar uma ação em andamento, como fechamento de formulário sem salvar ou exclusão de medicamento.

- *Entrada:*  
  Interação do usuário ao pressionar “Cancelar” ou “Excluir”.

- *Origem:*  
  Interface do aplicativo (AlertDialog disparado em _openForm() ou em ações de exclusão).

- *Saída:*  
  Cancelamento confirmado ou abortado (procedimento prossegue ou é interrompido).

- *Destino:*  
  Fluxo de execução da tela atual (ex.: Navigator.pop(context) ou DatabaseHelper.deleteMed(id)).

- *Ação (detalhada):*  
  1. Ao tentar cancelar/voltar, o app exibe AlertDialog com “Sim” e “Não”.  
  2. Se "Sim" em cancelamento de edição: chama Navigator.pop(context) (descarta alterações).  
  3. Se "Sim" em exclusão: chama o DAO:
     dart
     await DatabaseHelper.deleteMed(med.id);
     
     que executa:
     sql
     DELETE FROM medicamentos WHERE id = ?;
     
  4. Se "Não", apenas fecha o diálogo e mantém o formulário aberto.

- *Pré-condição:*  
  A tela deve conter operação não finalizada ou um medicamento selecionado.

- *Pós-condição:*  
  A ação só é executada após confirmação explícita.

- *Efeitos colaterais:*  
  Confirmação positiva pode causar perda permanente de dados ou descarte de alterações não salvas.

---

Aqui está o conteúdo formatado em **Markdown**, pronto para ser usado na **Wiki do GitHub** (com títulos, listas e formatação legível):

---



# Requisitos Não Funcionais – Etapa Incremental

---

## **RNF01 – Usabilidade**

### **Descrição**

A interface do aplicativo deve ser simples, direta e adequada para usuários com baixa familiaridade tecnológica (público-alvo: idosos).

### **Especificações técnicas**

* Fluxos principais (cadastrar, editar, excluir, marcar dose) devem exigir no máximo **3 telas/etapas**.
* Botões e áreas de toque com dimensão mínima **48×48 dp**.
* Mensagens curtas (≤ **80 caracteres**) exibidas via `SnackBar` ou `AlertDialog`.
* Navegação consistente: **Home → Formulário → Confirmação → Home**.
* Tema e contraste respeitados (ver **RNF05**).

### **Critério de aceitação**

* **80%** dos usuários do teste de usabilidade conseguem cadastrar um medicamento **sem ajuda** em ≤ **1 minuto**.

### **Status**

**Implementado parcialmente** — telas e fluxos já funcionais; recomenda-se testes de usabilidade e ajustes de tamanho/legenda conforme resultados.

---

## **RNF02 – Manutenibilidade**

### **Descrição**

O código deve ser modular, bem documentado e organizado para facilitar manutenção e evolução.

### **Especificações técnicas**

* Arquitetura modular separada:

  ```
  models/   → classes de dados  
  db/       → acesso ao SQLite (DatabaseHelper)  
  screens/  → telas e UI  
  services/ → notificações, autenticação, etc.  
  ```
* Comentários em formato **DartDoc (///)** em ≥ **80%** dos métodos públicos.
* Convenção de nomes: `camelCase` para variáveis e `UpperCamelCase` para classes.
* Operações SQL encapsuladas em `DatabaseHelper` (`insertMed`, `updateMed`, `deleteMed`, `getMedsByProfile`).

### **Critério de aceitação**

* Um novo desenvolvedor localiza o método que insere um medicamento em ≤ **10 minutos**.
* **80%** dos métodos públicos estão documentados.

### **Status**

**Parcial** — arquitetura modular implementada; recomenda-se aumentar cobertura de comentários e incluir README resumido por módulo.

---

## **RNF03 – Desempenho**

### **Descrição**

As operações de CRUD e a renderização da lista de medicamentos devem ser ágeis e sem travamentos.

### **Especificações técnicas**

* Consultas ao SQLite executadas de forma **assíncrona** (`await DatabaseHelper.get...`) para não bloquear a UI.
* Tempo máximo de renderização da lista com **100 registros**: ≤ **1 s**.
* Operações de escrita (INSERT/UPDATE/DELETE): ≤ **1 s**.
* Criar índices para colunas usadas em filtros:

  ```sql
  CREATE INDEX IF NOT EXISTS idx_medicamento_perfil 
  ON tb_medicamentos(perfil_id);
  ```

### **Critério de aceitação**

* Teste de carga com **100 registros**: tempo de listagem ≤ **1 s** e operações CRUD ≤ **1 s** em média.

### **Status**

**Parcial** — consultas assíncronas presentes; necessário validar índices e medir desempenho em dispositivos reais.

---

## **RNF04 – Portabilidade e Operação Offline**

### **Descrição**

O aplicativo deve funcionar integralmente em Android e iOS, mesmo sem conexão com a internet.

### **Especificações técnicas**

* Desenvolvido em **Flutter**, com builds para **Android** e **iOS**.
* Persistência local via **SQLite (DatabaseHelper)** para todos os dados funcionais.
* Preferências armazenadas com **SharedPreferences** (`tema`, `seenWelcome`).
* Notificações locais via **flutter_local_notifications** com suporte a fusos horários (pacote `timezone`).

### **Critério de aceitação**

* Todas as funcionalidades (**CRUD**, notificações locais, temas e perfis) devem operar **sem internet**.
* Build testado em **Android API 29+ (Android 10)** e **iOS 13+**.

### **Status**

**Implementado** — app funciona offline; recomenda-se teste de compatibilidade multiplataforma em dispositivos reais.

---

## **RNF05 – Acessibilidade**

### **Descrição**

Garantir legibilidade e interação adequadas a pessoas com limitações visuais e motoras.

### **Especificações técnicas**

* Fonte mínima: **14 sp**, respeitando escala do sistema (`MediaQuery.textScaleFactor`).
* Contraste mínimo texto/fundo **4.5:1** (padrão WCAG 2.1).
* Elementos interativos com rótulos semânticos (`Semantics`) para leitores de tela (**TalkBack / VoiceOver**).
* Botões com área de toque adequada e espaçamento claro entre elementos.

### **Critério de aceitação**

* Ferramenta de acessibilidade (ex.: **Accessibility Scanner**) sem erros críticos.
* **80%** dos usuários com leitores de tela conseguem realizar tarefas básicas.

### **Status**

**Parcial** — suporte visual adequado; faltam `Semantics` e testes com leitores de tela.

---

## **RNF06 – Segurança e Privacidade Local**

### **Descrição**

Proteger os dados do usuário localmente, evitando exposição indevida.

### **Especificações técnicas**

* Nenhuma comunicação de rede externa por design.
* `SharedPreferences` usado apenas para preferências **não sensíveis** (`tema`, `seenWelcome`).
* Operações críticas (remoção de perfil/medicamento) podem requerer **autenticação local** (`local_auth` biometria/PIN).
* Exclusão executada com:

  ```sql
  DELETE FROM tb_medicamentos WHERE id = ?;
  ```

### **Critério de aceitação**

* Auditoria de tráfego confirma **ausência de conexões externas**.
* Exclusões requerem autenticação quando aplicável.

### **Status**

**Parcial** — autenticação para exclusão implementada; falta documentar política de privacidade no repositório.

---

## **RNF07 – Confiabilidade e Robustez**

### **Descrição**

Garantir persistência de dados e comportamento previsível após falhas ou reinicializações.

### **Especificações técnicas**

* Operações de escrita envoltas em `try/catch`, com feedback ao usuário (`SnackBar`, `AlertDialog`).
* Dados persistidos recarregados no `initState()` via `_loadMed()`.
* Notificações agendadas com `NotificationService` e compatibilidade com `timezone`; re-agendamento quando aplicável.

### **Critério de aceitação**

* Após **10 reinícios forçados**, **100%** dos registros persistidos anteriormente são recarregados.
* Notificações mantidas ou reprogramadas conforme documentação.

### **Status**

**Parcial** — persistência e recarga confirmadas; reforçar tratamento de erros em todas operações DAO e documentar comportamento pós-reboot (dependente da plataforma).

---

## **RNF08 – Auditabilidade (Logs Locais)**

### **Descrição**

Registrar todas as operações críticas para rastreabilidade e diagnóstico.

### **Especificações técnicas**

Implementar tabela `tb_logs` com os campos:

```sql
id_log      INTEGER PK,
timestamp   DATETIME,
operation   TEXT (INSERT, UPDATE, DELETE),
entity      TEXT (nome da tabela),
entity_id   INTEGER (ID do registro afetado),
details     TEXT (descrição adicional)
```

* Inserção automática de logs a cada operação CRUD executada via `DatabaseHelper`.

### **Critério de aceitação**

* Cada operação **INSERT**, **UPDATE** ou **DELETE** gera um registro em `tb_logs`.

### **Status**

**Planejado** — ainda não implementado; recomendado incluir para auditoria e depuração futura.

---

# Dicionário de Dados

---

## Tabela: profiles

- Campo | Tipo    | Restrição                 | Descrição
- id    | INTEGER | PRIMARY KEY AUTOINCREMENT | Identificador único do perfil
- name  | TEXT    | NOT NULL                  | Nome do perfil

---

## Tabela: medicine

- Campo            | Tipo    | Restrição                 | Descrição
- id               | INTEGER | PRIMARY KEY AUTOINCREMENT | Identificador único do medicamento
- medName          | TEXT    | —                         | Nome do medicamento
- medDose          | TEXT    | —                         | Dosagem do medicamento
- medTimes         | TEXT    | —                         | Horários em que o medicamento deve ser tomado (armazenado como string)
- imagePath        | TEXT    | —                         | Caminho da imagem do medicamento
- observations     | TEXT    | —                         | Observações adicionais sobre o medicamento
- daysOfWeek       | TEXT    | —                         | Dias da semana em que o medicamento deve ser tomado (armazenado como string)
- maxDoses         | INTEGER | —                         | Quantidade máxima de doses disponíveis
- takenDoses       | TEXT    | —                         | Doses já tomadas (armazenado como string)
- profileId        | INTEGER | FK → profiles.id          | Identifica a quem pertence o medicamento
- notificationType | TEXT    | —                         | Tipo de notificação (ex: imediata, adiada, silenciosa etc.)

--- 

# DER (Diagrama Entidade-Relacionamento)

```mermaid

erDiagram
    PROFILES {
        INTEGER id PK
        TEXT name
    }

    MEDICINE {
        INTEGER id PK
        TEXT medName
        TEXT medDose
        TEXT medTimes
        TEXT imagePath
        TEXT observations
        TEXT daysOfWeek
        INTEGER maxDoses
        TEXT takenDoses
        INTEGER profileId FK
        TEXT notificationType
    }

    PROFILES ||--o{ MEDICINE : possui


```