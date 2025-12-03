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

---

## RF13 – Gerar Relatório de Doses Passadas

**Função:**
Permitir ao usuário visualizar um relatório completo das doses já administradas (histórico de medicações) para um perfil selecionado.

**Descrição:**
O sistema deve carregar e exibir uma lista com todas as doses registradas anteriormente para o perfil ativo. O relatório deve ser exibido mesmo sem internet e sempre filtrado pelo perfil selecionado. A ordenação deve exibir primeiro os registros mais recentes.

**Entrada:**
ID do perfil ativo selecionado na interface.

**Origem:**
Ação do usuário ao acessar a nova tela “Relatório de Medicação Passada” através da interface.

**Saída:**
Lista exibida contendo todos os registros históricos filtrados pelo perfil, em ordem decrescente de data/hora.

**Destino:**
Tela “Relatório de Medicação Passada”, que renderiza os itens via ListView ou widget equivalente.

**Ação:**
1. O usuário acessa o relatório pela IU.
2. A tela consulta o banco local (via DAO/DatabaseHelper ou SharedPreferences, conforme implementação de persistência).
3. Executa uma query similar a:
   ```sql
   SELECT *
   FROM historico_doses
   WHERE perfil_id = ?
   ORDER BY data DESC, hora DESC;
4. Os resultados são convertidos para objetos exibíveis contendo:

nome do medicamento

dose

data

horário

status (administrado, ignorado, atrasado, etc.)

5. Os itens são carregados em uma lista e renderizados na interface.

6. Caso não haja registros, a tela exibe mensagem apropriada, como:
"Nenhum histórico registrado para este perfil."

**Pré-condição:**
- Deve existir ao menos um perfil ativo previamente selecionado.

- Podem existir ou não registros históricos para o perfil.

**Pós-condição:**
A interface apresenta o relatório completo, ordenado corretamente e exibido em até 2 segundos.

**Efeitos colaterais:**
Nenhum. A operação apenas consulta dados locais, sem modificar o banco.

---

## RF14 – Exportar Relatório
**Função:**
Permitir que o usuário exporte o relatório de doses passadas para arquivo e compartilhe com outros aplicativos.

**Descrição:**
O sistema deve gerar um arquivo contendo o conteúdo exibido na tela do relatório, podendo ser exportado como .txt ou .json. O arquivo pode ser compartilhado por e-mail, WhatsApp, Drive ou salvo localmente usando o pacote share_plus ou equivalente.

**Entrada:**
Ação do usuário clicando em “Exportar relatório” na tela correspondente.

**Origem:**
Botão de exportação localizado na “Relatório de Medicação Passada”.

**Saída:**
Arquivo .txt ou .json contendo os mesmos dados exibidos na interface do relatório.

**Destino:**
Aplicativo de compartilhamento selecionado pelo usuário ou armazenamento local do dispositivo.

**Ação:**
1. O usuário clica em “Exportar”.

2. A tela recupera novamente os dados já carregados na lista.

3. Constrói uma estrutura de dados no formato selecionado:

Texto estruturado (.txt) ou

JSON (.json)

4. O arquivo temporário é criado no armazenamento local.

5. O método do pacote share_plus é acionado para disponibilizar opções de compartilhamento.

6. O usuário seleciona o destino (WhatsApp, Gmail, Drive, salvar arquivo, etc.).

7. O app realiza o envio, exibindo feedback visual.

**Pré-condição:**
- A tela do relatório deve estar carregada.

- Deve existir ao menos um registro ou o sistema deve exportar conteúdo vazio com aviso coerente.

**Pós-condição:**
Arquivo válido gerado e compartilhável com o conteúdo correspondente ao relatório.

**Efeitos colaterais:**
Criação temporária de arquivo no dispositivo.

---

## RF15 – Criar Backup Completo
**Função:**
Gerar um backup local contendo todos os dados do aplicativo, inclusive perfis, medicamentos, preferências e configurações.

**Descrição:**
O backup deve gerar um único arquivo com extensão .cuidabkp, contendo os dados serializados em formato JSON e compactados ou criptografados. O arquivo pode ser salvo localmente ou compartilhado pelo usuário.

**Entrada:**
Ação do usuário clicando em “Gerar Backup” na interface de configuração/gerenciamento.

**Origem:**
Botão da tela de configurações ou submenu equivalente.

**Saída:**
Arquivo .cuidabkp gerado com o conteúdo completo do estado atual do app.

**Destino:**
Armazenamento local do dispositivo e/ou compartilhamento externo.

**Ação:**
1. O usuário seleciona “Gerar Backup”.

2. O sistema coleta:

 - perfis cadastrados

 - medicamentos

 - horários e lembretes associados

 - preferências de tema

 - flags como seenWelcome

 - futuras tabelas, caso existam

3. Os dados são combinados em um único JSON.

4. O JSON é criptografado ou compactado.

5. Um arquivo .cuidabkp é criado no dispositivo.

6. O app exibe feedback visual via SnackBar ou AlertDialog.

7. Opcionalmente, o sistema oferece compartilhamento imediato.

**Pré-condição:**
Deve existir conteúdo previamente armazenado no app.

**Pós-condição:**
Arquivo .cuidabkp válido e restaurável futuramente.

**Efeitos colaterais:**
Geração de arquivo local contendo todos os dados armazenados.

---

## RF16 – Restaurar Sistema a partir de Backup
**Função:**
Restaurar completamente o conteúdo do app usando um arquivo .cuidabkp previamente criado.

**Descrição:**
O usuário seleciona um backup e o app deve restaurar integralmente o banco e configurações a partir dele. Antes da execução o sistema deve solicitar confirmação, informando que os dados existentes serão sobrescritos.

**Entrada:**
Seleção de um arquivo .cuidabkp.

**Origem:**
Ação do usuário na tela de configurações ou gerenciamento do sistema.

**Saída:**
Restabelecimento completo do estado do aplicativo.

**Destino:**
Banco de dados local e ambientes de configuração (SharedPreferences, tema, lista de perfis e medicamentos).

**Ação:**
1. Usuário escolhe “Restaurar Backup”.

2. O sistema abre o seletor do sistema operacional para escolher um arquivo .cuidabkp.

3. Antes de prosseguir, exibe diálogo de confirmação.

4. Após confirmação:

5. O arquivo é lido e descriptografado/descompactado.

6. Os dados existentes são excluídos do banco.

7. Os dados do backup são regravados no banco local.

8. Após inserção, o sistema:

9. Recarrega perfis e medicamentos.

10. Reconfigura preferências.

11. Caso existam notificações, agenda novamente.

**Pré-condição:**
- O usuário deve autorizar a substituição do estado atual.

**Pós-condição:**
O aplicativo volta exatamente ao estado salvo no backup.

**Efeitos colaterais:**
Perda permanente dos dados atuais caso não haja outro backup.

---

## RF17 – Reinicializar Aplicativo (Reset Geral)
**Função:**
Retornar o app ao estado inicial, como se estivesse sendo executado pela primeira vez.

**Descrição:**
O sistema deve remover todos os dados do aplicativo, incluindo perfis, medicamentos, preferências de tema, seenWelcome, e histórico. Após concluir, o app deve reiniciar exibindo novamente a tela de onboarding.

**Entrada:**
Ação explícita do usuário clicando em “Resetar Aplicativo”.

**Origem:**
Botão ou opção da tela de configurações.

**Saída:**
Aplicativo retornado ao estado padrão sem dados persistidos.

**Destino:**
Banco local e preferências (SharedPreferences).

**Ação:**
1. O usuário seleciona “Resetar Aplicativo”.

2. O sistema exibe uma caixa de confirmação.

3. Com confirmação: Todas as tabelas do banco são limpas (perfis, medicamentos, histórico, backups locais).

4. Preferências são zeradas:

dart
Copiar código
seenWelcome = false;
tema = default;
outrasVariáveis… 

5. O app recarrega a interface e volta a iniciar pelo fluxo de onboarding.

**Pré-condição:**
Usuário informado do impacto da ação.

**Pós-condição:**
Aplicativo volta ao estado de primeira instalação, sem dados anteriores.

**Efeitos colaterais:**
Processo irreversível sem backup.

---

## RF18 – Gerenciar Tela de Boas-vindas no Primeiro Acesso

**Função:**
O sistema deve exibir uma tela de boas-vindas (onboarding) apenas na primeira vez que o usuário abre o aplicativo, liberando o acesso direto à tela inicial nos acessos seguintes.

**Descrição:**
Ao iniciar o aplicativo, o sistema deve consultar o armazenamento local (SharedPreferences) para verificar se a tela de boas-vindas já foi exibida anteriormente. Caso seja o primeiro acesso, a tela de onboarding deve ser apresentada com informações introdutórias, permitindo ao usuário avançar pelas páginas e finalizar o processo. Ao concluir, o sistema deve registrar a informação seenWelcome = true e então navegar para a HomeScreen. Em acessos futuros, o aplicativo deve ignorar a tela de boas-vindas e ir diretamente para a tela principal.

**Entradas:**
Estado salvo da chave: seenWelcome

**Origem:**
Armazenamento interno (SharedPreferences) e ações do usuário na interface.

**Saída:**
- Exibição da tela de onboarding (se aplicável)
- Salvamento do estado seenWelcome = true
- Acesso à HomeScreen

**Destino:**
- Interface do usuário
- Armazenamento local (SharedPreferences)

**Ação:**

1. Sistema: Executa main() e inicializa configurações (tema, notificações, timezone).

2. Sistema: Consulta SharedPreferences.getBool("seenWelcome").

3. Se for false (primeiro acesso):
- Sistema exibe a OnboardingScreen.
- Usuário visualiza as páginas explicativas.
- Usuário conclui o onboarding (botão “Começar” ou “Pular”).
- Sistema grava setBool("seenWelcome", true).
- Sistema navega para a HomeScreen.

4. Se for true (usuário recorrente):
- Sistema navega diretamente para a HomeScreen.

**Pré-condição:**
Aplicativo iniciado corretamente e acesso ao SharedPreferences.

**Pós-condição:**
O status seenWelcome = true permanece persistido e o onboarding não é exibido novamente.

**Efeitos Colaterais:**
Caso o usuário limpe os dados do app ou reinstale, o onboarding será exibido novamente.

---

# Requisitos Não Funcionais

## Usabilidade
- O sistema deve possuir interface simples, clara e intuitiva, priorizando usuários com baixa familiaridade com tecnologia.  
- O sistema deve exibir mensagens curtas e objetivas.  

---

## Manutenibilidade
- O código deve conter comentários/documentação em pelo menos 80% das funções.  

---

## Desempenho
- O sistema deve permitir cadastro e exibição de até 100 medicamentos sem degradação perceptível de desempenho.  

---

## Portabilidade
- O sistema deve ser executável em dispositivos Android e iOS sem necessidade de conexão com a internet.  

---

## Acessibilidade
- O sistema deve utilizar fontes legíveis e contraste adequado, facilitando leitura para idosos e pessoas com limitações visuais. 

---

## Integridade do Backup

**Descrição:**
O arquivo de backup deve preservar integralmente todos os dados exportados.

**Especificações técnicas:**

- Estrutura em JSON padronizado.

- Validação de integridade antes da restauração (ex.: verificar campos obrigatórios).

- Arquivo deve possuir versão interna para compatibilidade futura.

**Critério de aceitação:**

Backup restaurado com sucesso mantém 100% dos dados.

## Segurança do Backup

**Descrição:**
O backup deve ser seguro para compartilhamento e armazenamento externo.

**Especificações técnicas:**

- Estrutura compactada ou criptografada.

- Não incluir dados sensíveis além do necessário.

- Nenhuma transmissão automática pela internet.

**Critério de aceitação:**

- Arquivo não legível sem ferramenta própria do app.

- Desempenho na geração e restauração

**Descrição:**
Backup e restauração devem ocorrer de forma eficiente.

**Especificações técnicas:**

Geração e restauração devem concluir em até:

3 segundos com até 100 medicamentos.

Operações assíncronas (async/await) para não bloquear UI.

**Critério de aceitação:**

Tempo máximo de 3 segundos em dispositivos de médio desempenho.

## Confiabilidade durante restauração e reinicialização

**Descrição:**
O sistema deve manter consistência dos dados mesmo após operações destrutivas.

**Especificações técnicas:**

Uso de transações SQLite para restauração total.

Tratamento de exceções e rollback em caso de falha.

Após reset ou restauração, notificações precisam ser reagendadas.

**Critério de aceitação:**

Nenhum estado parcial é permitido (ou restaura tudo ou refaz nada).

## Usabilidade nos novos fluxos

**Descrição:**
Operações de backup, restauração, relatório e reinicialização devem ser claras e fáceis de usar.

Especificações técnicas

Botões destacados com ícone e legenda.

Exibir alertas antes de ações críticas (restaurar/reset).

Apresentar feedback visual após cada operação.

**Critério de aceitação:**

Usuários identificam corretamente cada função sem instruções externas.

## Armazenamento local obrigatório

**Descrição:**
Todas as novas funcionalidades devem funcionar totalmente offline.

**Especificações técnicas:**

- Backup salvo via FilePicker ou armazenamento interno.

- Relatórios gerados localmente.

- Nenhuma requisição de rede.

**Critério de aceitação:**

- Teste em modo avião confirma funcionamento completo.

---
