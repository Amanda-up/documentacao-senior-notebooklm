📘 Caderno Temático: Integração Arquitetural entre Senior HCM e Philips Tasy
🎯 Contexto e Objetivos
Este repositório foi criado como parte do desafio de projeto da DIO para explorar o uso de Inteligência Artificial (NotebookLM) como ferramenta de aprendizagem ativa.
Assunto de Interesse: Arquitetura de integração de sistemas corporativos, especificamente o cruzamento de dados financeiros, contábeis e assistenciais entre o sistema Gestão de Pessoas | HCM (Senior) e o sistema de gestão hospitalar Tasy (Philips).
Objetivos de Estudo:
Compreender as restrições técnicas da integração nativa via banco de dados (Oracle DbLink)
.
Explorar alternativas de arquitetura customizada via APIs (SOAP/REST) e desenvolvimento de middlewares (Python/Node.js) para contornar limitações de bancos híbridos (SQL Server vs. Oracle Cloud)
.
Estudar os mecanismos nativos do Senior (Gerador de Relatórios e orquestrador Senior Flow)
.

--------------------------------------------------------------------------------
📚 Curadoria de Fontes
O NotebookLM foi alimentado com documentos técnicos reais, manuais e monografias acadêmicas. As principais fontes utilizadas foram:
Documentação Senior - Integração Tasy: Manuais técnicos descrevendo as regras de processo (100, 102), objetos necessários (WHEB_INTEGR_SEN_CONTAB) e a dependência do Oracle
.
Technical Architecture and Integration Framework of the Senior X Platform: Documento abordando métodos de autenticação, Senior Flow, status codes HTTP e requisições SOAP baseadas em tokens
.
Monografia UFRN (Hospital Unimed Natal): Uma API para integrar informações dos sistemas Tasy e HCM... Estudo de caso real utilizando Node.js (TypeScript, Express e TypeORM) para cruzar bases do Tasy e do HCM sem a integração nativa
.
Documentação Senior - Modelo Gerador de Relatórios: Material técnico detalhando como injetar comandos SQL customizados utilizando o evento de Pré-Seleção
.

--------------------------------------------------------------------------------
🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Durante a interação com a IA, diversas abordagens foram testadas. Abaixo documento os desafios enfrentados (cicatrizes) e o raciocínio utilizado:
Teste 1: Consultas genéricas de banco
Prompt: "Como posso fazer um select distinct no gerador de relatórios?"
Resultado e Cicatriz: A IA me respondeu que a documentação da Senior não contemplava a instrução DISTINCT, listando apenas os comandos disponíveis, como InsClauSqlWhere e SubstituiFrom
. Aprendizado: A IA foi fiel às fontes e não "alucinou" funções SQL que não existem na ferramenta nativa.
Teste 2: O Desafio do Scraping e Busca Ativa
Prompt: "Essa fonte que citei: [URL] é sobre a integração com tasy. Poderia me explicar como funciona?"
Resultado e Cicatriz: O documento PDF/Texto importado da URL estava incompleto (trouxe apenas cabeçalhos do site)
. Solução (Troubleshooting): Solicitei que a IA utilizasse sua ferramenta de busca na internet para resgatar o conteúdo correto. Com os novos dados em mãos, a IA explicou a restrição tecnológica ao uso exclusivo de bancos Oracle via DbLink
.
Teste 3: Pivotando a Arquitetura (A Pergunta Estratégica)
Prompt: "Os bancos de dados ficam em servidores diferentes Tasy: Oracle Cloud e Senior: Sql Server. Eu tenho acesso ao bd, seria mais viável fazer essa integração via Python conectando nos bancos?"
Resultado: A IA cruzou minha limitação arquitetural com o caso de sucesso da UFRN/Unimed. Validou que criar uma API/Middleware em Python (ou Node.js) era a melhor solução para integrar bancos distintos, alertando-me para não fazer INSERT direto no Tasy, mas sim consumir suas APIs ou executar Stored Procedures via Python
.

--------------------------------------------------------------------------------
📖 Miniguia de Estudo consolidado
📝 Resumos Estruturados do Assunto
1. A Limitação da Integração Nativa (HCM x Tasy): A integração padrão da Senior envia títulos financeiros (folha, rescisão, férias) e lotes contábeis ao Tasy. O grande desafio técnico é que ela só funciona em bases Oracle (exige Stored Procedures com parâmetros IN OUT) e demanda a criação de um DbLink nomeado "Wheb" entre os servidores
. Se o cliente utilizar bancos mistos (ex: SQL Server para o HCM e Oracle Cloud para o Tasy), a solução padrão falha.
2. A Solução Customizada (APIs e Middlewares): Para contornar servidores incompatíveis, o mercado adota a construção de Middlewares (feitos em Node.js com TypeORM, ou Python)
. Essa camada intermédia se conecta no banco SQL Server para ler os dados e utiliza Web Services SOAP/REST para gravar no Tasy
. Para ler as pendências geradas pela folha de pagamento, utiliza-se a porta ConsultarPendencias do Web Service com.senior.g5.rh.hr.integracoes
.
3. Orquestração e Relatórios: O tratamento lógico para evitar timeouts em conexões pesadas de API é feito utilizando o Senior Flow (motor nativo da plataforma Senior X) que hoje suporta esperas superiores a 30 segundos
. Internamente, ajustes de visualização e manipulação de SQL via sistema ocorrem nos eventos de Inicialização (para variáveis) e Pré-Seleção (para injetar filtros WHERE e ORDER BY) do Modelo Gerador de relatórios
.
📚 Glossário
DbLink: Objeto de banco de dados nativo do Oracle usado para que um banco consulte tabelas e dispare procedures localizadas em outro servidor físico
.
Stored Procedures: Sub-rotinas gravadas no banco de dados. Na integração da Philips, objetos como a gerar_ctb_movimentoRUBI centralizam as regras de negócio de inserção contábil
.
Senior Flow: Ferramenta de BPM (Business Process Management) da plataforma Senior X, utilizada para orquestrar etapas lógicas de sistemas, transformações de dados e consumo de APIs externas com altos limites de timeout
.
SOAP Envelope (Autenticação X Platform): Estrutura XML utilizada para requisições de sistemas legados. A Senior adaptou o padrão para aceitar autenticação moderna via Token JWT na tag <password>, exigindo que a tag <encrypted> receba o valor 3
.
TypeORM: Um ORM (Object-Relational Mapping) utilizado no ecossistema Node.js/TypeScript que permite às aplicações (como Middlewares de integração) conectar e transacionar em bancos heterogêneos (SQL Server e Oracle) utilizando classes em vez de SQL puro
.
💡 Prompts Reutilizáveis (Para Revisão Futura)
Use os prompts abaixo no seu assistente de IA para revisar conceitos profundos sobre esse tipo de integração:
"Quais são os mecanismos de segurança (tokens e envelopes XML) exigidos para consumir a porta de ConsultarPendencias via Web Service SOAP na plataforma Senior X?"
"Aja como um Arquiteto de Software: Monte uma tabela comparando os prós e contras de usar o 'Senior Flow' nativo VERSUS criar um middleware Node.js/TypeORM para integração entre Senior HCM e o Tasy Oracle Cloud."
"Crie um checklist de implantação detalhando as diferenças de configuração de banco de dados (procedures e DbLinks) entre um ambiente 100% Oracle e um ambiente híbrido na integração Tasy."
