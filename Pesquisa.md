NOMES: Sammuel Alves de Carvalho Dias e Renato Oliveira Cordeiro

# Pesquisa

1 INTRODUÇÃO
A qualidade de um sistema de software está diretamente relacionada à capacidade da equipe de desenvolvimento identificar e corrigir defeitos antes que o produto chegue ao usuário final. Nesse contexto, o teste de software se consolida como uma das etapas mais importantes do ciclo de vida de desenvolvimento, pois é por meio dele que se verifica se o sistema atende aos requisitos especificados e se comporta de maneira adequada em diferentes cenários de uso.
Este trabalho tem como objetivo apresentar os principais conceitos relacionados ao teste de software, com foco na distinção entre testes funcionais e testes não funcionais. São abordados o conceito geral de teste de software, o que caracteriza cada uma dessas categorias, seus objetivos, suas principais características, exemplos práticos e os tipos e categorias mais utilizados no mercado de tecnologia.

2 CONCEITO DE TESTE DE SOFTWARE
O teste de software pode ser entendido como o processo de execução de um sistema, ou de parte dele, com a finalidade de avaliar se seu comportamento corresponde ao que foi especificado e de identificar eventuais defeitos antes que o produto seja disponibilizado ao usuário. Segundo Pressman e Maxim (2016), o teste é uma etapa da engenharia de software cujo propósito é a descoberta de erros, sendo considerado bem-sucedido quando revela um defeito ainda não detectado.

Sommerville (2018) complementa que o objetivo dos testes não é apenas encontrar erros, mas também demonstrar que o software realiza aquilo para o qual foi projetado, aumentando a confiança de desenvolvedores e clientes quanto à sua adequação ao uso pretendido. O autor destaca ainda que o processo de teste envolve duas atividades distintas e complementares: a verificação, que avalia se o software está sendo construído corretamente segundo suas especificações, e a validação, que avalia se o software construído é, de fato, aquilo que o cliente deseja.

O teste de software compreende o conjunto de atividades de planejamento, preparação e avaliação de um produto de software, realizadas com o propósito de verificar se ele atende aos requisitos definidos, identificar defeitos e fornecer informações suficientes para que os interessados possam tomar decisões conscientes, principalmente sobre o nível de qualidade do sistema.

De forma geral, o teste de software é dividido em duas etapas complementares: os testes funcionais, que verificam “o que” o sistema faz, e os testes não funcionais, que verificam “como” o sistema realiza suas funções, avaliando atributos de qualidade como desempenho, segurança e usabilidade. 

3 TESTES FUNCIONAIS
3.1 O que são os testes funcionais

Os testes funcionais são aqueles que verificam se as funcionalidades de um sistema estão sendo executadas de acordo com os requisitos funcionais definidos na especificação do software. Esse tipo de teste analisa o comportamento do sistema ao uso do usuário e a resposta do sistema, sem se preocupar com a forma como o código foi construído.

Esse tipo de teste está diretamente relacionado à técnica de teste conhecida como caixa-preta, na qual o testador não tem conhecimento da estrutura interna do sistema e concentra sua análise exclusivamente nas funções que o software deve desempenhar, comparando os resultados obtidos com as respostas esperadas.

3.2 Objetivo dos testes funcionais

O principal objetivo dos testes funcionais é garantir que cada funcionalidade do sistema opere de acordo com os requisitos definidos pelo cliente ou pela equipe de negócio, garantindo que as regras de negócio, os fluxos de tela, os cálculos, para que produzam os resultados esperados. Busca-se, com esse tipo de teste, confirmar que o “que” o sistema deve fazer está sendo, de fato, cumprido.

3.3 Principais características

●	Baseiam-se nos requisitos funcionais e nas regras de negócio do sistema;
●	Utilizam, predominantemente, a técnica de caixa-preta, sem exigir conhecimento do código-fonte;
●	Avaliam entradas e saídas, comparando o resultado obtido com o resultado esperado;
●	Podem ser executados de forma manual ou automatizada;
●	Costumam ser guiados por casos de teste, cenários de uso e critérios de aceitação previamente definidos;
●	Estão presentes em praticamente todos os níveis do processo de teste, da unidade até a aceitação.

3.4 Exemplos de testes funcionais

A seguir são apresentados cinco exemplos práticos de testes funcionais aplicados a um sistema de software:
●	Teste de login: verificar se o sistema permite o acesso apenas quando o usuário informa usuário e senha válidos, e se bloqueia o acesso com credenciais incorretas;
●	Teste de cadastro de usuário: confirmar se todos os campos obrigatórios do formulário de cadastro são validados corretamente e se o registro é salvo no banco de dados;
●	Teste de cálculo de valores: verificar se um sistema de vendas calcula corretamente o valor total de um pedido, considerando descontos, impostos e frete;
●	Teste de navegação entre telas: checar se os botões e links do sistema direcionam o usuário para as páginas corretas;
●	Teste de exclusão de registro: confirmar se, ao excluir um item, ele deixa de ser exibido na listagem e é efetivamente removido da base de dados.

3.5 Tipos de testes funcionais

Existem diversos tipos de testes funcionais que podem ser aplicados em diferentes momentos do ciclo de desenvolvimento, entre eles:
●	Teste de unidade (funcional): avalia isoladamente uma função, método ou componente específico do sistema, verificando se ele produz a saída esperada para determinadas entradas;
●	Teste de integração: verifica se diferentes partes do sistema, quando combinados, trocam informações corretamente entre si;
●	Teste de sistema: avalia o sistema como um todo, de ponta a ponta, verificando se ele atende ao conjunto completo de requisitos funcionais especificados;
●	Teste de regressão: reexecuta casos de teste já validados para garantir que novas alterações no código não comprometeram funcionalidades que já estavam funcionando corretamente;
●	Teste de aceitação: realizado com foco na perspectiva do cliente ou do usuário final, verifica se o sistema está pronto para ser entregue e utilizado em produção;
●	Teste de fumaça (smoke test): teste rápido e superficial aplicado logo após uma nova versão do sistema, com o objetivo de confirmar que as funcionalidades mais críticas continuam operacionais antes de se avançar para testes mais aprofundados.
Esses tipos de teste são geralmente organizados em níveis, formando um processo progressivo que vai da verificação de pequenas unidades de código até a validação completa do sistema integrado, o que contribui para a identificação de defeitos o mais cedo possível no ciclo de desenvolvimento.

4 TESTES NÃO FUNCIONAIS

4.1 O que são os testes não funcionais

Os testes não funcionais são aqueles que avaliam atributos de qualidade do sistema que não estão diretamente relacionados às suas funcionalidades, mas sim à forma como essas funcionalidades são executadas. Em vez de verificar “o que” o sistema faz, os testes não funcionais analisam “como” o sistema se comporta em determinadas condições, como volume elevado de usuários, tentativas de acesso indevido ou uso em diferentes dispositivos e navegadores.
Esses atributos de qualidade estão relacionados ao modelo de qualidade de produto de software estabelecido pela norma internacional ISO/IEC 25010, que substituiu a antiga norma ISO/IEC 9126 e ampliou o conjunto de características avaliadas, incluindo, entre outras, segurança e compatibilidade como características principais de qualidade.

4.2 Objetivo dos testes não funcionais

O objetivo central dos testes não funcionais é assegurar que o sistema, além de executar corretamente suas funções, o faça com qualidade suficiente para ser utilizado em condições reais de operação, oferecendo desempenho adequado, proteção contra acessos indevidos, facilidade de uso, estabilidade e capacidade de crescer conforme a demanda aumenta. Sem essa avaliação, um sistema pode cumprir todas as suas funções corretamente e, ainda assim, ser inutilizável na prática, por exemplo, por ser lento, inseguro ou de difícil operação.

4.3. Principais características

●	Avaliam atributos de qualidade e não funcionalidades específicas do sistema;
●	Costumam exigir ferramentas especializadas, como softwares de simulação de carga e de varredura de vulnerabilidades;
●	São, em geral, mais difíceis de mensurar do que os testes funcionais, pois envolvem critérios quantitativos (tempo de resposta, capacidade, disponibilidade) e critérios qualitativos (satisfação do usuário, clareza da interface);
●	Costumam ser executados em ambientes que simulam condições reais de uso, incluindo grande volume de dados e de acessos simultâneos;
●	Impactam diretamente a experiência do usuário e a confiabilidade do negócio, mesmo quando todas as funcionalidades estão corretas.

4.4 Exemplos de testes não funcionais

A seguir são apresentados cinco exemplos práticos de testes não funcionais aplicados a um sistema de software:
●	Teste de carga: verificar se um sistema de e-commerce continua respondendo dentro de um tempo aceitável quando milhares de usuários acessam simultaneamente durante uma promoção;
●	Teste de penetração (segurança): simular tentativas de invasão para identificar vulnerabilidades que possam expor dados sigilosos dos usuários;
●	Teste de usabilidade: avaliar, com usuários reais, se é fácil localizar a opção de finalizar uma compra em um aplicativo, medindo tempo de execução da tarefa e nível de satisfação;
●	Teste de compatibilidade: verificar se um site é exibido corretamente nos principais navegadores (Chrome, Firefox, Edge, Safari) e em diferentes resoluções de tela e sistemas operacionais;
●	Teste de recuperação (confiabilidade): desligar inesperadamente o servidor de um sistema durante seu funcionamento para verificar se ele é capaz de se recuperar sem perda de dados.

4.5. Principais categorias de testes não funcionais

Os testes não funcionais podem ser organizados em categorias, cada uma relacionada a uma característica de qualidade do modelo ISO/IEC 25010. As principais categorias utilizadas no mercado são apresentadas a seguir.

4.5.1 Desempenho

Os testes de desempenho avaliam o tempo de resposta, a utilização de recursos (processamento, memória, rede) e a capacidade do sistema sob diferentes níveis de carga. Costumam ser subdivididos em teste de carga, que verifica o comportamento do sistema sob uma carga esperada de uso, teste de estresse, que avalia o sistema em condições extremas ou acima da capacidade planejada, e teste de pico, que analisa a resposta do sistema diante de aumentos de demanda.

4.5.2 Segurança

Os testes de segurança verificam a capacidade do sistema de proteger dados e funcionalidades contra acessos não autorizados, ataques e vazamentos de informação. De acordo com o modelo de qualidade ISO/IEC 25010, essa característica engloba subatributos como confidencialidade, integridade, responsabilização e autenticidade dos dados e das operações realizadas no sistema.

4.5.3 Usabilidade

Os testes de usabilidade avaliam a facilidade com que um usuário consegue aprender a utilizar o sistema, executar tarefas e compreender as informações apresentadas na interface. Envolvem critérios como clareza, acessibilidade, eficiência de uso e satisfação do usuário, sendo frequentemente conduzidos por meio de observação de usuários reais interagindo com o sistema.

4.5.4 Compatibilidade

Os testes de compatibilidade verificam se o sistema funciona corretamente em diferentes ambientes, como navegadores, sistemas operacionais, dispositivos móveis, resoluções de tela e versões de hardware e software, além de avaliar sua capacidade de coexistir com outros sistemas sem gerar conflitos.

4.5.5 Confiabilidade

Os testes de confiabilidade avaliam a capacidade do sistema de manter um desempenho estável ao longo do tempo, mesmo diante de falhas, medindo aspectos como disponibilidade, tolerância a falhas e capacidade de recuperação após interrupções, sem perda de dados ou de integridade das informações.

4.5.6 Escalabilidade

Os testes de escalabilidade verificam a capacidade do sistema de suportar o crescimento da demanda, seja pelo aumento do número de usuários, do volume de dados armazenados ou da quantidade de transações processadas, sem que isso comprometa o desempenho, a disponibilidade ou a estabilidade da aplicação.

5 CONSIDERAÇÕES FINAIS

A partir da pesquisa realizada, foi possível compreender que o teste de software é um processo essencial para garantir a qualidade de um sistema, sendo dividido em etapas complementares. Os testes funcionais garantem que o sistema execute corretamente aquilo para o qual foi projetado, enquanto os testes não funcionais garantem que essa execução ocorra com desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade adequados.
Verificou-se, ainda, que ambos os tipos de teste são indispensáveis e se complementam: de nada adianta um sistema executar todas as suas funcionalidades corretamente se ele for lento, inseguro ou de difícil utilização, assim como de nada adianta um sistema rápido e seguro se ele não cumprir as funções para as quais foi desenvolvido. Dessa forma, conclui-se que um processo de teste de software completo deve contemplar tanto os aspectos funcionais quanto os não funcionais do sistema, a fim de entregar um produto de qualidade ao usuário final.

REFERÊNCIAS

INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO/IEC 25010:2011: systems and software engineering — systems and software quality requirements and evaluation (SQuaRE) — system and software quality models. Geneva: ISO, 2011.
ISTQB. Glossário padrão de termos usados em teste de software. [S. l.]: International Software Testing Qualifications Board, [2024]. Disponível em: https://glossary.istqb.org/pt_BR/home. Acesso em: 01 set. 2026.
PRESSMAN, Roger S.; MAXIM, Bruce R. Engenharia de software: uma abordagem profissional. 8. ed. Porto Alegre: AMGH, 2016.
SOFIST. Guia completo da norma ISO/IEC 25010 de software. [S. l.]: Blog da Sofist, 2026. Disponível em: https://www.sofist.co/blog/iso-iec-25010. Acesso em: 01 set. 2026.
SOMMERVILLE, Ian. Engenharia de software. 10. ed. São Paulo: Pearson Education do Brasil, 2018.
TI ESPECIALISTAS. Qualidade de software em 2026: ISO/IEC 25010, ISO 25000 e o legado da ISO 9126. [S. l.]: TI Especialistas, 2026. Disponível em: https://www.tiespecialistas.com.br/qualidade-de-software-iso-25010-iso-25000-iso-9126/. Acesso em: 01 set. 2026.

