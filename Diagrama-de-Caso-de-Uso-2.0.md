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