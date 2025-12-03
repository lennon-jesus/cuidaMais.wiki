## RF01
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