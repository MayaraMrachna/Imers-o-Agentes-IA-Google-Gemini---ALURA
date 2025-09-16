Agente de Triagem de Service Desk com LangGraph
Este projeto implementa um agente de triagem para um Service Desk de políticas internas da empresa Carraro Desenvolvimento, utilizando a biblioteca LangGraph para orquestrar um fluxo de trabalho.

Funcionalidades
O agente é capaz de:

Triar as mensagens dos usuários: Classifica as solicitações em três categorias:
AUTO_RESOLVER: Para perguntas que podem ser respondidas com base nas políticas disponíveis.
PEDIR_INFO: Quando a mensagem é vaga e requer mais informações.
ABRIR_CHAMADO: Para solicitações que exigem abertura de um chamado formal (exceções, aprovações, etc.).
Consultar políticas internas (RAG): Utiliza a técnica Retrieval Augmented Generation (RAG) para buscar informações relevantes em documentos PDF e gerar respostas para perguntas AUTO_RESOLVER.
Fornecer citações: Quando responde com base nas políticas, indica o documento e a página de onde a informação foi extraída.
Solicitar informações adicionais: Caso a mensagem seja vaga (PEDIR_INFO), o agente solicita os detalhes necessários.
Simular abertura de chamado: Para solicitações que exigem intervenção manual (ABRIR_CHAMADO), o agente simula a abertura de um chamado, indicando a urgência e a descrição.
Como funciona
O agente opera através de um grafo de estados definido com LangGraph:

Início (_start_): O fluxo começa com a mensagem do usuário.
Triagem (triagem): A mensagem do usuário é passada para o nó de triagem, que a classifica e determina a urgência.
Decisão Pós-Triagem (decidir_pos_triagem): Com base na decisão da triagem, o fluxo é direcionado para um dos próximos nós:
auto_resolver: Se a decisão for AUTO_RESOLVER.
pedir_info: Se a decisão for PEDIR_INFO.
abrir_chamado: Se a decisão for ABRIR_CHAMADO.
Auto-Resolver (auto_resolver): O agente tenta encontrar a resposta nas políticas internas usando RAG.
Decisão Pós Auto-Resolver (decidir_pos_auto_resolver): Após tentar resolver automaticamente:
Se a resposta foi encontrada nas políticas (rag_sucesso), o fluxo termina (END).
Se a resposta não foi encontrada, mas a pergunta contém palavras-chave que indicam a necessidade de abrir um chamado, o fluxo vai para abrir_chamado.
Caso contrário, o fluxo vai para pedir_info.
Pedir Informação (pedir_info): O agente informa ao usuário que precisa de mais detalhes. O fluxo termina (END).
Abrir Chamado (abrir_chamado): O agente simula a abertura de um chamado. O fluxo termina (END).
Fim (_end_): O fluxo de processamento da mensagem do usuário termina.
Configuração
Variáveis de Ambiente: É necessário configurar a chave da API do Google Generative AI. No Colab, utilize o menu "🔑" para adicionar a chave com o nome GEMINI_API_KEY.
Documentos de Política: Os documentos de política interna (em formato PDF) devem ser carregados no ambiente do Colab, preferencialmente na pasta /content/. O código atual lê todos os arquivos .pdf nesta pasta.
Bibliotecas Utilizadas
langchain: Para interagir com modelos de linguagem e construir cadeias.
langchain-google-genai: Integração com os modelos do Google Generative AI.
langgraph: Para definir e orquestrar o fluxo de trabalho do agente.
faiss-cpu: Para criação e busca em vetores de documentos (vectorstore).
langchain-text-splitters: Para dividir os documentos em pedaços menores (chunks).
pymupdf: Para carregar documentos PDF.
pydantic: Para definir a estrutura do output da triagem.
Como Rodar
Instale as bibliotecas necessárias executando as células com !pip install.
Configure sua chave de API do Google no Secrets do Colab.
Carregue os documentos PDF com as políticas na pasta /content/.
Execute as células em ordem para:
Carregar e processar os documentos.
Criar o modelo de embedding e a vectorstore.
Definir a lógica de triagem e as funções dos nós do grafo.
Construir e compilar o grafo com LangGraph.
Testar o agente com exemplos de perguntas.
Este README fornece uma visão geral do projeto e como ele funciona. Você pode expandir esta documentação com mais detalhes sobre cada componente, instruções de implantação (se aplicável) e exemplos adicionais.
