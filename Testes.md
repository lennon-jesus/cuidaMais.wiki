# Testes - Cuida+

## TC01 – Apagando imagens
- **Tipo de Teste:** Funcional  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Deleção de uma imagem do aparelho do usuário que foi usada como imagem de algum medicamento no aplicativo.  
- **Resultado Esperado:** Aplicativo remove a imagem do medicamento ou mantém a imagem através do cache.  
- **Resultado Obtido:** Aplicativo mantém a imagem através do cache.  
- **Status:** Aprovado  

---

## TC02 – Apagando cache
- **Tipo de Teste:** Funcional  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Deleção do cache do aplicativo.  
- **Resultado Esperado:** Aplicativo remove todas imagens dos medicamentos.  
- **Resultado Obtido:** As imagens não são mais visíveis, pois uma mensagem de erro é exibida no lugar.  
- **Status:** Reprovado  

---

## TC03 – Emoji nos campos
- **Tipo de Teste:** Funcional  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Utilização de emojis nos campos de texto de nome, dosagem e observação dos medicamentos.  
- **Resultado Esperado:** Aplicativo reconhece e exibe os emojis corretamente sem causar erros no armazenamento dos dados.  
- **Resultado Obtido:** Aplicativo reconhece e exibe os emojis corretamente sem causar erros no armazenamento dos dados.  
- **Status:** Aprovado  

---

## TC04 – Imagem grande
- **Tipo de Teste:** Funcional  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Utilização de uma imagem exageradamente grande (96MB) como imagem de medicamento.  
- **Resultado Esperado:** Aplicativo exibe a imagem corretamente sem problemas.  
- **Resultado Obtido:** Impacto significativo na performance, podendo chegar a fechar forçadamente o aplicativo.  
- **Status:** Reprovado  

---

## TC05 – GIF animado
- **Tipo de Teste:** Funcional  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Utilização de GIFs animados como imagens de medicamentos.  
- **Resultado Esperado:** Aplicativo exibe o GIF corretamente, animado ou estático.  
- **Resultado Obtido:** Aplicativo exibe a animação completa do GIF.  
- **Status:** Aprovado  

---

## TC06 – Modo paisagem
- **Tipo de Teste:** Funcional  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Utilização do modo paisagem do celular durante a utilização do aplicativo.  
- **Resultado Esperado:** Aplicativo exibe as informações corretamente sem causar erros, tendo como rolar para exibir o que pode ter sido cortado pela alteração de resolução.  
- **Resultado Obtido:** A tela de boas-vindas mostra apenas parte da imagem planejada e mostra um erro.  
- **Status:** Reprovado  

---

## TC07 – Telas de tamanhos diferentes
- **Tipo de Teste:** Compatibilidade  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Utilização do aplicativo em dispositivos Android reais de tamanhos variados.  
- **Resultado Esperado:** Aplicativo redimensiona os elementos da tela para acomodar à resolução diferente.  
- **Status:** Em andamento  

---

## TC08 – Redimensionamento da tela de debug
- **Tipo de Teste:** Compatibilidade  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Redimensionamento da tela de debug do Microsoft Edge para testar o aplicativo.  
- **Resultado Esperado:** Aplicativo exibe as informações corretamente e redimensiona e move alguns elementos de acordo com o tamanho da tela.  
- **Resultado Obtido:** Aplicativo exibe as informações corretamente e redimensiona e move alguns elementos de acordo com o tamanho da tela. Melhorias podem ser feitas na tela de registro de medicamentos.  
- **Status:** Aprovado  

---

## TC09 – Teste de usabilidade: Bianca
- **Tipo de Teste:** Usabilidade  
- **Data da Execução:** 02/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Utilização do aplicativo por um usuário externo.  
- **Resultado Obtido:** Aplicativo cumpre as funções implementadas de maneira fácil e rápida.  
- **Status:** Aprovado  

---

## TC10 – Inserção de dados externamente
- **Tipo de Teste:** Integração  
- **Data da Execução:** 03/09/2025  
- **Responsável:** Lennon Jesus  
- **Teste:** Inserção de dados diretamente no banco de dados do aplicativo, sem utilização da interface para criação de medicamentos.  
- **Resultado Esperado:** Aplicativo exibe os medicamentos adicionados corretamente.  
- **Status:** Em andamento  
