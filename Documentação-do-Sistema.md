# Requisitos Funcionais

## RF01 – Cadastrar medicamento
**Função:**  
O sistema deve permitir que o usuário cadastre um novo medicamento informando nome, dosagem e horários de uso.

**Descrição:**  
O sistema deve permitir que o usuário insira os dados de um novo medicamento através de um formulário e persista essas informações como um novo registro na tabela de medicamentos do banco de dados local SQLite.

**Entradas:**  
- Nome do medicamento  
- Dosagem  
- Frequência  
- Horário(s)  

**Origem:**  
Formulário preenchido pelo usuário na interface do app.

**Saída:**  
Confirmação do cadastro e armazenamento no banco.

**Destino:**  
Banco de dados local/online do aplicativo.

**Ação:**  
1. Usuário: Aciona a função de "Adicionar Medicamento" na interface.  
2. Sistema: Apresenta a interface de entrada de dados.  
3. Usuário: Preenche os atributos do medicamento e submete o formulário.  
4. Sistema: Valida os dados (conforme RF02). Se válidos, executa uma transação `INSERT` no banco de dados SQLite. Após a confirmação, atualiza a interface de listagem (RF04).  

**Pré-condição:**  
Usuário logado e com acesso ao formulário de cadastro.

**Pós-condição:**  
O medicamento fica salvo no banco e pode ser listado ou notificado futuramente.

**Efeitos Colaterais:**  
Pode gerar duplicidade caso o mesmo medicamento seja cadastrado mais de uma vez sem validação extra.

---

## RF02 – Validar campos obrigatórios
**Função:**  
Garantir que todos os campos obrigatórios do sistema de administração de medicamentos sejam preenchidos antes de permitir o registro ou atualização de informações.

**Descrição:**  
O sistema deve aplicar regras de validação nos dados antes de qualquer operação de escrita (INSERT ou UPDATE) no banco de dados. Atributos como nome, dosagem e pelo menos um horário são mandatórios e não podem ser nulos ou vazios.

**Entradas:**  
Dados inseridos pelo usuário nos formulários de cadastro ou atualização de medicamentos.

**Origem:**  
Usuário.

**Saída:**  
Mensagem de erro ou destaque visual informando quais campos obrigatórios não foram preenchidos ou preenchidos incorretamente.

**Destino:**  
Interface do usuário (tela do formulário).

**Ação:**  
1. Usuário: Tenta persistir um registro de medicamento (via RF01 ou RF03).  
2. Sistema: Intercepta a submissão. Executa a validação dos campos obrigatórios.  
3. Sistema: Se a validação falhar, a transação com o banco de dados é abortada e uma notificação de erro é exibida na interface. Se for bem-sucedida, a transação prossegue.  

**Pré-condição:**  
O usuário deve estar autenticado e acessando uma tela de cadastro ou atualização de medicamento.

**Pós-condição:**  
Os dados só são salvos quando todos os campos obrigatórios forem validados com sucesso.

**Efeitos Colaterais:**  
Caso haja erro de validação, o usuário pode precisar inserir novamente alguns dados. Pode aumentar o tempo de preenchimento caso o usuário não tenha todas as informações disponíveis no momento.

---

## RF03 – Editar medicamento
**Função:**  
Permitir ao usuário alterar os dados de um medicamento já cadastrado.

**Descrição:**  
O sistema deve permitir a alteração dos atributos de um registro de medicamento previamente persistido. As modificações devem ser refletidas no banco de dados através de uma operação de atualização.

**Entradas:**  
ID do medicamento, novos dados (nome, dosagem, frequência, horários).

**Origem:**  
Formulário de edição acessado pelo usuário.

**Saída:**  
Confirmação da atualização dos dados.

**Destino:**  
Banco de dados (tabela medicamentos).

**Ação:**  
1. Usuário: Seleciona um registro na lista e aciona a função de edição.  
2. Sistema: Recupera os dados do registro selecionado do banco de dados e preenche a interface de edição.  
3. Usuário: Altera os dados e submete o formulário.  
4. Sistema: Valida os novos dados (RF02) e, se válidos, executa uma transação `UPDATE` no registro correspondente do banco de dados.  

**Pré-condição:**  
O medicamento deve existir no banco.

**Pós-condição:**  
O medicamento é atualizado e os novos valores são refletidos na listagem e notificações.

**Efeitos Colaterais:**  
Alterações de horário ou frequência podem modificar agendamentos e notificações futuras.

---

## RF04 – Listar medicamentos
**Função:**  
Exibir todos os medicamentos cadastrados do usuário.

**Descrição:**  
O sistema deve recuperar todos os registros da tabela de medicamentos do banco de dados local e exibi-los em uma lista ordenada na interface principal. A interface deve refletir o estado atual do banco de dados.

**Entradas:**  
Requisição de listagem pelo usuário.

**Origem:**  
Interface principal do aplicativo.

**Saída:**  
Lista de medicamentos com nome, dosagem, frequência e horários.

**Destino:**  
Tela do usuário.

**Ação:**  
1. Usuário: Acessa a tela principal de medicamentos.  
2. Sistema: Executa uma consulta `SELECT` no banco de dados SQLite para obter todos os registros de medicamentos.  
3. Sistema: Renderiza os dados recuperados em uma lista na interface. Deve apresentar um estado visual para o caso de a consulta não retornar registros.  

**Pré-condição:**  
Usuário logado e com medicamentos cadastrados.

**Pós-condição:**  
Usuário visualiza os medicamentos ativos no sistema.

**Efeitos Colaterais:**  
Caso haja muitos medicamentos, pode gerar demora no carregamento.

---

## RF05 – Notificar medicamento
**Função:**  
Enviar lembrete ao usuário no horário programado.

**Descrição:**  
Após uma operação de escrita bem-sucedida (INSERT ou UPDATE), o sistema deve interagir com a API de notificações do sistema operacional para agendar lembretes locais com base nos horários informados no registro do medicamento.

**Entradas:**  
Dados de horário e frequência do medicamento.

**Origem:**  
Banco de dados (registros agendados).

**Saída:**  
Alerta exibido no celular do usuário.

**Destino:**  
Interface do app / Sistema de notificações do dispositivo.

**Ação:**  
1. Sistema: Detecta a persistência bem-sucedida de um registro de medicamento.  
2. Sistema: Lê os horários do registro recém-salvo/atualizado.  
3. Sistema: Para cada horário, agenda uma notificação local recorrente via API nativa. Ao editar/excluir, o sistema deve primeiro cancelar as notificações antigas antes de agendar novas.  

**Pré-condição:**  
Medicamento cadastrado com horário válido.

**Pós-condição:**  
Usuário recebe a notificação.

**Efeitos Colaterais:**  
Se o celular estiver desligado ou sem permissões, a notificação pode não aparecer.

---

## RF06 – Adicionar descrição/observações ao medicamento
**Função:**  
Permitir que o usuário registre informações adicionais (descrições ou observações) associadas a um medicamento já cadastrado no sistema.

**Descrição:**  
O sistema deve prover um campo para a entrada de texto livre associado a um registro de medicamento. Este dado deve ser persistido em uma coluna dedicada na tabela de medicamentos.

**Entradas:**  
Texto digitado pelo usuário (descrição/observação).  
Identificação do medicamento selecionado.

**Origem:**  
Usuário.

**Saída:**  
Mensagem de confirmação do registro da observação.  
Armazenamento da descrição vinculada ao medicamento.

**Destino:**  
Banco de dados do sistema (armazenamento da observação).  
Interface do usuário (exibição da confirmação e posterior visualização da observação).

**Ação:**  
1. Usuário: Insere ou edita texto no campo "Observações" do formulário (RF01, RF03).  
2. Sistema: Persiste o conteúdo textual no atributo correspondente do registro no banco de dados durante a operação de INSERT ou UPDATE.  
3. Sistema: Armazena a observação vinculada ao medicamento no banco de dados.  
4. Sistema: Apresenta uma mensagem de confirmação ao usuário.  

**Pré-condição:**  
O medicamento já deve estar cadastrado no sistema.  
O usuário deve estar autenticado e autorizado a realizar alterações.

**Pós-condição:**  
A observação/descrição fica permanentemente vinculada ao medicamento, podendo ser consultada e editada posteriormente.

**Efeitos Colaterais:**  
Caso o campo de observação seja preenchido incorretamente (ex.: vazio ou ultrapasse limite), o sistema retorna uma mensagem de erro e não registra a informação.  
Caso o banco de dados esteja indisponível, a observação não será salva e o sistema deve informar o erro ao usuário.

---

## RF07 – Adicionar imagem ao medicamento
**Função:**  
Permitir que o usuário associe uma imagem ilustrativa ao medicamento cadastrado.

**Descrição:**  
O sistema deve possibilitar que o usuário selecione e faça upload de uma imagem (ex.: embalagem, comprimido, bula digitalizada) para ser vinculada ao medicamento, armazenando-a de forma organizada e acessível dentro do sistema.

**Entradas:**  
Arquivo de imagem nos formatos suportados (JPG, PNG).  
Seleção do medicamento ao qual a imagem será vinculada.

**Origem:**  
Usuário.

**Saída:**  
Confirmação de que a imagem foi associada com sucesso.  
Visualização da imagem vinculada ao medicamento.

**Destino:**  
Banco de dados do sistema (armazenamento da imagem e referência ao medicamento).

**Ação:**  
1. Usuário acessa a tela de gerenciamento de medicamentos.  
2. Seleciona um medicamento já cadastrado.  
3. Aciona a opção "Adicionar Imagem".  
4. Escolhe o arquivo no dispositivo.  
5. O sistema valida o formato e o tamanho da imagem.  
6. Caso seja válido, o sistema faz upload e associa a imagem ao medicamento.  
7. O sistema exibe a imagem cadastrada junto às informações do medicamento.  
8. Caso inválido, o sistema exibe mensagem de erro e orienta o usuário.  

**Pré-condição:**  
O medicamento deve estar previamente cadastrado no sistema.  
O usuário deve ter permissão de cadastro/edição.

**Pós-condição:**  
A imagem estará armazenada e vinculada ao medicamento selecionado.

**Efeitos Colaterais:**  
Caso o arquivo seja muito grande, o sistema pode apresentar lentidão no upload.  
Imagens inválidas (formato/tamanho não suportados) gerarão mensagens de erro.  
Espaço de armazenamento pode ser impactado com excesso de imagens.

---

## RF08 – Excluir medicamento
**Função:**  
Excluir o medicamento cadastrado pelo usuário.

**Descrição:**  
O sistema deve permitir que o usuário remova permanentemente um registro de medicamento do banco de dados local (SQLite). A ação deve solicitar uma confirmação antes de ser efetivada, para prevenir exclusões acidentais.

**Entradas:**  
Seleção de um medicamento específico para exclusão.  
Confirmação positiva do usuário para a exclusão.

**Origem:**  
Interface principal do aplicativo.

**Saída:**  
1. Lista de medicamentos atualizada (sem o item removido).  
2. Mensagem de confirmação da exclusão (ex: "Medicamento removido com sucesso.").  

**Destino:**  
Tela do usuário.

**Ação:**  
1. Usuário: Localiza o medicamento que deseja remover na lista e aciona a opção de exclusão (ex: ícone de lixeira).  
2. Sistema: Exibe um diálogo de confirmação, informando que a ação é irreversível.  
3. Usuário: Confirma a decisão de excluir o medicamento.  
4. Sistema: Executa uma consulta `DELETE` no banco de dados SQLite para remover permanentemente o registro selecionado.  
5. Sistema: Cancela quaisquer notificações futuras que estavam agendadas para o medicamento removido.  
6. Sistema: Atualiza a interface, removendo o item da lista e exibindo mensagem de sucesso temporária.  

**Pré-condição:**  
Usuário visualizando a lista de medicamentos cadastrados no sistema.

**Pós-condição:**  
O registro do medicamento é permanentemente removido do banco de dados. O usuário visualiza a lista de medicamentos atualizada.

**Efeitos Colaterais:**  
1. A perda dos dados do medicamento excluído é permanente e irreversível.  
2. Todas as notificações associadas ao medicamento são canceladas.  

---

## RF09 – Visualizar rotina de medicação no calendário
**Função:**  
Exibir a rotina de medicação do usuário em uma interface de calendário.

**Descrição:**  
O sistema deve apresentar uma interface de calendário que exibe os agendamentos diários de medicamentos. O usuário poderá interagir com o calendário para registrar as doses que já foram tomadas e, ao cadastrar um medicamento, definir uma data final para o tratamento, que será refletida visualmente no calendário.

**Entradas:**  
1. Acesso à tela do calendário.  
2. Seleção de um dia específico.  
3. Marcação de uma dose de medicamento como "tomada".  
4. Definição de uma "data de término do tratamento".  

**Origem:**  
- Menu principal do aplicativo (para acessar o calendário).  
- Tela de listagem de medicamentos (para visualizar o progresso).  
- Tela de cadastro/edição de medicamentos (para definir a data de término).  

**Saída:**  
1. Visualização mensal do calendário com indicadores nos dias que possuem agendamentos.  
2. Detalhamento diário dos medicamentos e seus horários, com status visual (ex: checkbox).  
3. Indicação visual no calendário dos dias que estão fora do período de tratamento.  

**Destino:**  
Tela do calendário.

**Ação:**  
1. Usuário: Acessa a função "Calendário".  
2. Sistema: Executa uma consulta `SELECT` no banco para recuperar todos os medicamentos e seus horários/datas.  
3. Sistema: Renderiza uma visualização de calendário mensal com marcações.  
4. Usuário: Seleciona um dia específico.  
5. Sistema: Exibe medicamentos agendados para aquele dia, com horários e checkbox.  
6. Usuário: Marca checkbox de um medicamento para indicar dose tomada.  
7. Sistema: Executa `INSERT` ou `UPDATE` em uma tabela de histórico/log.  
8. Usuário: Define uma data de término de tratamento (opcional).  
9. Sistema: Persiste a data no registro do medicamento e limita sua exibição no calendário.  

**Pré-condição:**  
Usuário possui pelo menos um medicamento cadastrado com horários definidos.

**Pós-condição:**  
1. O sistema possui histórico das doses marcadas como tomadas.  
2. O usuário visualiza progresso e adesão ao tratamento.  
3. O período de tratamento é definido e representado visualmente.  

**Efeitos Colaterais:**  
1. Criação de tabela de histórico pode aumentar o tamanho do banco.  
2. Consultas ao calendário podem ficar mais lentas com grande volume de dados.  

---

## RF10 – Criar Perfil

**Função:**  
O sistema deve permitir que o usuário crie um novo perfil de uso no aplicativo.  

**Descrição:**  
O sistema deve permitir que o usuário informe um nome para o novo perfil, registrar essa informação no banco de dados local e disponibilizar o perfil criado na lista de perfis disponíveis para seleção futura.  

**Entradas:**  
- Nome do perfil  

**Origem:**  
Formulário de criação de perfil preenchido pelo usuário.  

**Saída:**  
- Confirmação da criação do perfil  
- Perfil exibido na lista de perfis ativos  

**Destino:**  
Tabela `profile` no banco de dados local SQLite.  

**Ação:**  
1. Usuário seleciona a opção **Criar Perfil**.  
2. Sistema solicita o nome do perfil.  
3. Usuário preenche e confirma.  
4. Sistema persiste o registro no banco de dados.  
5. Sistema atualiza a listagem de perfis disponíveis.  

**Pré-condição:**  
O aplicativo deve estar em execução.  

**Pós-condição:**  
O perfil é criado e aparece na lista de perfis disponíveis.  

**Efeitos Colaterais:**  
Perfis com nomes duplicados podem ser criados caso não haja validação extra.  

---

## RF11 – Selecionar Perfil Ativo

**Função:**  
O sistema deve permitir que o usuário selecione um perfil previamente criado como ativo.  

**Descrição:**  
O sistema deve permitir que o usuário escolha um perfil existente na lista de perfis, e a partir disso, o sistema deve carregar todos os medicamentos e dados relacionados a esse perfil para serem utilizados no contexto atual do aplicativo.  

**Entradas:**  
- Seleção de um perfil existente  

**Origem:**  
Ação do usuário na interface de listagem de perfis.  

**Saída:**  
- Confirmação de seleção  
- Carregamento dos medicamentos associados  

**Destino:**  
Contexto da sessão atual do usuário no aplicativo.  

**Ação:**  
1. Usuário acessa a lista de perfis.  
2. Usuário seleciona um perfil.  
3. Sistema define o perfil como ativo.  
4. Sistema carrega os medicamentos vinculados ao perfil.  

**Pré-condição:**  
Deve existir ao menos um perfil cadastrado.  

**Pós-condição:**  
O perfil ativo passa a ser o contexto das operações do sistema.  

**Efeitos Colaterais:**  
Troca de perfil pode gerar perda de dados temporários não salvos em outro perfil.  

---

## RF12 – Excluir Perfil

**Função:**  
O sistema deve permitir que o usuário exclua um perfil previamente criado, mediante autenticação.  

**Descrição:**  
O sistema deve solicitar autenticação biométrica ou via PIN antes de excluir definitivamente um perfil e todos os seus medicamentos associados do banco de dados local.  

**Entradas:**  
- Seleção de perfil a ser excluído  
- Autenticação biométrica ou PIN  

**Origem:**  
Ação do usuário na interface de gerenciamento de perfis.  

**Saída:**  
- Confirmação de exclusão  
- Remoção do perfil e dos medicamentos associados  

**Destino:**  
Banco de dados local SQLite.  

**Ação:**  
1. Usuário seleciona a opção **Excluir Perfil**.  
2. Sistema solicita autenticação biométrica ou PIN.  
3. Se autenticado, o sistema remove o perfil e seus medicamentos associados do banco de dados.  
4. Sistema atualiza a interface removendo o perfil da listagem.  

**Fluxo Alternativo:**  
- Se a autenticação falhar → o perfil **não é removido**.  

**Pré-condição:**  
Deve existir ao menos um perfil cadastrado.  

**Pós-condição:**  
O perfil e seus medicamentos associados são removidos definitivamente.  

**Efeitos Colaterais:**  
A exclusão é irreversível; pode causar perda permanente de dados do perfil. 

RF13 – Apresentar Tela Inicial de Boas-Vindas (WelcomeScreen)

Função
Exibir uma primeira tela de apresentação quando o aplicativo for aberto pela primeira vez.

Descrição
O sistema deve identificar se o usuário já abriu o app antes usando a chave seenWelcome em SharedPreferences.
Caso o valor seja false ou inexistente, a WelcomeScreen será exibida. Caso seja true, o app abre diretamente na HomeScreen.

Entrada
Valor booleano armazenado em SharedPreferences com chave seenWelcome.

Origem
Função main() após SharedPreferences.getInstance().

Saída
Exibição da WelcomeScreen ou diretamente da HomeScreen.

Destino
Tela principal do MaterialApp, no parâmetro home: do widget MedApp.

Ação (detalhada)

main() chama SharedPreferences.getInstance().

Executa prefs.getBool("seenWelcome") ?? false.

O valor resultante é passado ao construtor MedApp(showWelcome: !seenWelcome).

No método build(), se showWelcome == true, o MaterialApp define home: WelcomeScreen().

Caso contrário, home: HomeScreen() será usado.

A tela renderiza normalmente via framework Flutter.

Pré-condição
Aplicativo executado com sucesso até o runApp().

Pós-condição
O usuário vê a tela correta conforme seu estado de primeira execução.

Efeitos colaterais
Nenhum relevante além da leitura de preferências antes do carregamento da UI.

RF14 – Registrar Primeira Entrada do Usuário

Função
Definir permanentemente que o usuário já acessou o aplicativo pelo menos uma vez.

Descrição
Ao pressionar “Entrar” na WelcomeScreen, o sistema grava em SharedPreferences a chave seenWelcome = true e redireciona o usuário para a HomeScreen.

Entrada
Clique no botão “Entrar”.

Origem
Botão da WelcomeScreen que chama _goToHome(context).

Saída
Navegação para a HomeScreen.

Destino
Widget HomeScreen() carregado via Navigator.pushReplacement().

Ação (detalhada)

O método _goToHome(context) é acionado pelo botão.

Executa SharedPreferences.getInstance().

Chama prefs.setBool("seenWelcome", true).

Em seguida, executa

Navigator.pushReplacement(
  context,
  MaterialPageRoute(builder: (_) => const HomeScreen()),
);


A HomeScreen é apresentada ao usuário.

Pré-condição
Aplicativo renderizando a WelcomeScreen.

Pós-condição
seenWelcome == true passa a evitar que a tela de boas-vindas seja exibida novamente.

Efeitos colaterais
Persistência permanente da informação até desinstalação ou limpeza manual.

RF15 – Inicializar Notificações Locais no Boot

Função
Garantir que o serviço de notificações seja configurado antes da interface do aplicativo ser exibida.

Descrição
O aplicativo deve inicializar a instância NotificationService e executar init() antes de chamar runApp().

Entrada
Nenhuma entrada direta do usuário.

Origem
Função main().

Saída
Plugin FlutterLocalNotificationsPlugin configurado para uso.

Destino
Objeto _notifications, membro interno de NotificationService.

Ação (detalhada)

main() executa:

WidgetsFlutterBinding.ensureInitialized()

tz.initializeTimeZones()

FlutterTimezone.getLocalTimezone()

Define o fuso local com tz.setLocalLocation(...).

Chama await NotificationService().init().

O método init() executa:

Define AndroidInitializationSettings('@mipmap/ic_launcher').

Cria InitializationSettings(android: ...).

Executa _notifications.initialize(settings) com sucesso.

Pré-condição
Aplicativo iniciado com código executando o main() corretamente.

Pós-condição
Sistema apto a agendar notificações com horário e fuso corretos.

Efeitos colaterais
Pequeno atraso inicial durante configuração do plugin.

RF16 – Agendar Notificação Semanal

Função
Permitir que o sistema dispare um lembrete semanal em horário programado pelo usuário.

Descrição
O app deve agendar uma notificação local usando scheduleWeeklyNotification, permitindo definir ID, título, mensagem, horário e dia da semana.

Entrada
Parâmetros:

int id

String title

String body

TimeOfDay time

int weekday

Origem
Chamada direta de código, oriunda da tela de cadastro/edição de lembretes.

Saída
Notificação agendada no sistema operacional.

Destino
Instância _notifications de NotificationService.

Ação (detalhada)

Código chama:

NotificationService().scheduleWeeklyNotification(...)


O método:

Obtém o horário atual via tz.TZDateTime.now(tz.local).

Calcula a próxima ocorrência do dia da semana e horário informados.

Garante ajuste para semana seguinte se o horário já passou.

Chama _notifications.zonedSchedule(...) com parâmetros:

androidScheduleMode: AndroidScheduleMode.exactAllowWhileIdle

matchDateTimeComponents: DateTimeComponents.dayOfWeekAndTime

O agendamento é gravado pelo SO e executará automaticamente.

Pré-condição
NotificationService().init() já executado.

Pós-condição
Lembrete será disparado semanalmente no dia e horário definidos.

Efeitos colaterais
Notificações múltiplas podem ser acumuladas se IDs não forem organizados com cautela.

RF17 – Formatar Dias da Semana para Texto

Função
Converter o vetor de booleans de dias da semana para um texto exibível na interface.

Descrição
O sistema deve transformar uma lista de List<bool> onde cada posição representa um dia da semana (Seg → Dom) em uma string legível como “Seg, Qua, Sex”.

Entrada
Lista List<bool> days.

Origem
Chamadas diretas de telas que apresentam informações dos lembretes.

Saída
Texto com dias selecionados ou indicações como “Nenhum dia” ou “Todos os dias”.

Destino
Interface visual (textos de telas, cards, grupos de informações).

Ação (detalhada)

Função formatarDias(List<bool> days) é chamada pela UI.

Ela verifica:

Se todos os valores são false, retorna "Nenhum dia".

Se todos são true, retorna "Todos os dias".

Caso contrário, monta uma lista de strings usando os nomes:

const nomes = ['Seg', 'Ter', 'Qua', 'Qui', 'Sex', 'Sáb', 'Dom'];


Percorre o vetor e adiciona à lista apenas os dias em que o valor é true.

Retorna a string final com join(', ').

Pré-condição
A lista deve ter exatamente 7 posições.

Pós-condição
A aplicação recebe uma string formatada para exibição correta.

Efeitos colaterais
Nenhum.

---

# Requisitos Não Funcionais

### Usabilidade
- O sistema deve possuir interface simples, clara e intuitiva, priorizando usuários com baixa familiaridade com tecnologia.  
- O sistema deve exibir mensagens curtas e objetivas.  

### Manutenibilidade
- O código deve conter comentários/documentação em pelo menos 80% das funções.  

### Desempenho
- O sistema deve permitir cadastro e exibição de até 100 medicamentos sem degradação perceptível de desempenho.  

### Portabilidade
- O sistema deve ser executável em dispositivos Android e iOS sem necessidade de conexão com a internet.  

### Acessibilidade
- O sistema deve utilizar fontes legíveis e contraste adequado, facilitando leitura para idosos e pessoas com limitações visuais.  

---
