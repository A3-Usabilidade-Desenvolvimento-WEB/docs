---
icon: house
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: false
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Planejamento da Solução

<h2 align="center"> Diagrama de arquitetura</h2>

<h2 align="center"> Arquitetura e Stack Tecnológica</h2>

<p align="center"> Proposta técnica para o MVP acadêmico </p>

<p align="center"></p>

O ComprasFit será desenvolvido como uma aplicação web full-stack responsiva, utilizando Next.js e TypeScript como tecnologias principais. A proposta prioriza uma arquitetura simples, moderna e adequada ao desenvolvimento assistido por IA, mantendo frontend, backend e regras de negócio em um único projeto.&#x20;

### Diagrama de Arquitetura

<figure><img src=".gitbook/assets/ChatGPT Image 29_09_2026, 23_34_31.png" alt=""><figcaption></figcaption></figure>

### Driagrama de Fluxo (MIRO)

[https://miro.com/app/board/uXjVHXEPvYU=/?share\_link\_id=552216435426](https://miro.com/app/board/uXjVHXEPvYU=/?share_link_id=552216435426)

### 1. Visão Geral da Arquitetura&#x20;

A escolha de uma arquitetura full-stack em Next.js reduz a quantidade de tecnologias diferentes que a equipe precisa manter e facilita o desenvolvimento colaborativo. A interface, as APIs e as regras de negócio ficam no mesmo repositório, enquanto o banco de dados e o serviço de inteligência artificial são acessados pelo servidor.&#x20;

USUÁRIO (Computador / Smartphone) \
&#x20;             \| \
&#x20;             v \
NEXT.JS - React + TypeScript + Tailwind CSS \
&#x20;             \| \
&#x20;             v \
CAMADA DE SERVIDOR \
Server Actions / Route Handlers \
Validação + Regras + Cálculos + Planejamento \
&#x20;         \|                 | \
&#x20;         v                 v \
PostgreSQL / Supabase    API de LLM \
Prisma ORM               Sugestões culinárias

&#x20;

### &#x20;2. Stack Tecnológica&#x20;

| Área            | Tecnologia                       | Finalidade                             |
| --------------- | -------------------------------- | -------------------------------------- |
| Framework       | Next.js                          | Aplicação full-stack                   |
| Linguagem       | TypeScript                       | Frontend, backend e regras de negócio  |
| Interface       | React                            | Construção da interface                |
| Estilização     | Tailwind CSS                     | Responsividade e estilização           |
| Componentes     | shadcn/ui                        | Componentes reutilizáveis              |
| Ícones          | Lucide React                     | Ícones da interface                    |
| Formulários     | React Hook Form                  | Gerenciamento de formulários           |
| Validação       | Zod                              | Validação e tipagem de entradas        |
| Backend         | Server Actions / Route Handlers  | Operações de servidor e APIs           |
| Banco           | PostgreSQL                       | Persistência dos dados                 |
| Banco em nuvem  | Supabase                         | PostgreSQL compartilhado pela equipe   |
| ORM             | Prisma                           | Acesso tipado ao banco                 |
| IA              | API de LLM                       | Sugestões culinárias e preparo         |
| Testes          | Vitest                           | Testes das regras críticas             |
| Deploy          | Vercel                           | Publicação da aplicação                |
| Versionamento   | Git + GitHub                     | Colaboração e histórico                |
| Documentação    | GitBook                          | Documentação acadêmica e técnica       |

### &#x20;3. Frontend&#x20;

Next.js + React + TypeScript&#x20;

A interface será construída com React através do Next.js, utilizando o App Router. As principais telas previstas são: página inicial, dashboard, novo planejamento, resultado do planejamento, lista de compras, refeições, controle de validade e histórico.&#x20;

O frontend seguirá métodos de UI/UX centrados no usuário: hierarquia visual clara, componentes reutilizáveis, feedback imediato, proteção contra ações inválidas, reconhecimento das informações e adaptação a diferentes tamanhos de tela. O fluxo foi planejado em uma sequência curta de decisões, evitando que o usuário precise informar dados irrelevantes antes de receber o plano semanal.&#x20;

As decisões foram validadas por meio de um mapeamento direto das telas do produto. Foram considerados o fluxo de onboarding, os estados selecionados e vazios, a leitura de informações financeiras, a navegação entre etapas e a visualização em dispositivo móvel.&#x20;

src/app/ \
├── page.tsx \
├── dashboard/page.tsx \
├── planejamento/ \
│   ├── page.tsx \
│   └── novo/page.tsx \
├── compras/page.tsx \
├── refeicoes/page.tsx \
└── validade/page.tsx&#x20;

### 4. Interface e Design&#x20;

Tailwind CSS: Será utilizado para estilização e responsividade, com abordagem mobile-first.&#x20;

shadcn/ui: Fornecerá componentes como Button, Card, Dialog, Input, Select, Checkbox, Progress, Tabs, Table, Badge, Alert, Toast e Skeleton.&#x20;

Lucide React: Será utilizado para ícones como carrinho, carteira, calendário, refeições, alertas e confirmações.&#x20;

#### Métodos de UI/UX aplicados ao frontend&#x20;

* **Design centrado no usuário:** o onboarding apresenta uma decisão por tela, com linguagem cotidiana e ação principal sempre evidente.&#x20;
* **Arquitetura da informação:** dados relacionados ao planejamento são agrupados em blocos — perfil, orçamento, cardápio, lista de compras e preferências.&#x20;
* **Hierarquia visual:** títulos, subtítulos, valores e ações usam pesos e tamanhos distintos para indicar prioridade.&#x20;
* **Estados de interação:** opções selecionadas apresentam borda ou preenchimento ativo; ações secundárias permanecem visíveis sem competir com o botão principal.&#x20;
* **Feedback de sistema:** carregamentos, etapas concluídas, contadores e itens marcados informam o estado da operação.&#x20;
* **Prevenção de erros:** limites, desabilitação de ações inválidas e validação dos campos evitam combinações incorretas.&#x20;
* **Acessibilidade:** a implementação deverá usar rótulos de leitor de tela, estados semânticos, contraste adequado, áreas clicáveis suficientes e suporte ao teclado.&#x20;
* **Consistência:** shadcn/ui, Tailwind CSS e Lucide serão usados como base para componentes, espaçamentos, cores e ícones repetíveis.&#x20;

#### Evidências das 8 heurísticas de Nielsen&#x20;

| Heurística | Evidência observada no frontend | Impacto para o usuário |
|---|---|---|
| 1. Visibilidade do status do sistema | Barra de progresso no onboarding, contador de itens, estado ocupado dos botões e indicação do planejamento em execução. | O usuário entende em qual etapa está e percebe quando uma ação está sendo processada. |
| 2. Correspondência com o mundo real | Uso de termos como supermercado, pessoas, dias, orçamento, lista de compras e refeições; valores em reais e ícones familiares. | Reduz o esforço de interpretação e aproxima a interface das tarefas reais de planejar e comprar. |
| 3. Controle e liberdade do usuário | Botão de voltar, cancelamento de edições, possibilidade de ajustar preferências e revisar decisões antes de concluir. | Permite corrigir escolhas sem reiniciar todo o processo. |
| 4. Consistência e padrões | Mesmo estilo para botões, chips, cartões, bordas, estados selecionados e navegação em todas as telas. | Facilita a aprendizagem e deixa ações semelhantes previsíveis. |
| 5. Prevenção de erros | Desabilitação do botão continuar, limites de pessoas e orçamento, seleção mínima de dias e confirmação para ações destrutivas. | Diminui decisões inválidas antes que elas gerem um erro visível. |
| 6. Reconhecimento em vez de memorização | Etapas numeradas, opções visíveis, dados já escolhidos e resumo do planejamento na tela inicial. | O usuário reconhece opções e contexto sem precisar recordar informações anteriores. |
| 7. Flexibilidade e eficiência de uso | Navegação adaptada a celular e computador, edição direta de preferências e ações rápidas em listas e receitas. | Iniciantes recebem orientação; usuários frequentes podem avançar ou ajustar diretamente. |
| 8. Design estético e minimalista | Uma decisão principal por etapa, poucos elementos concorrentes, cartões agrupados e espaços em branco. | A interface destaca o próximo passo e evita sobrecarga cognitiva. |

**Mapeamento visual das principais telas:**&#x20;

<figure><img src=".gitbook/assets/iphone-17-1.png" alt="Tela inicial do ComprasFit"><figcaption>Apresentação: título claro, proposta objetiva e ação principal “Começar”. Evidências das heurísticas 2 e 8.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-2.png" alt="Seleção de supermercado no onboarding"><figcaption>Escolha de supermercado com opções reconhecíveis e seleção visual. Evidências das heurísticas 4 e 6.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-3.png" alt="Seleção da quantidade de pessoas"><figcaption>Controle simples de quantidade com botões menos e mais. Evidências das heurísticas 3 e 5.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-4.png" alt="Seleção dos dias de refeição"><figcaption>Seleção múltipla de dias com contador e estado ativo. Evidências das heurísticas 1, 5 e 6.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-5.png" alt="Seleção do orçamento semanal"><figcaption>Controle de orçamento com valor atual, limite máximo e barra de ajuste. Evidências das heurísticas 1 e 2.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-6.png" alt="Seleção dos objetivos alimentares"><figcaption>Objetivos apresentados como cartões com ícones e texto, permitindo reconhecimento rápido. Evidências das heurísticas 2, 6 e 8.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-7.png" alt="Seleção de restrições alimentares"><figcaption>Restrições visualmente distintas e opção “nenhuma” destacada para evitar estados contraditórios. Evidências das heurísticas 4 e 5.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-8.png" alt="Seleção de equipamentos disponíveis"><figcaption>Seleção múltipla limitada à disponibilidade real do usuário. Evidências das heurísticas 5 e 6.</figcaption></figure>

<figure><img src=".gitbook/assets/iphone-17-9.png" alt="Tela de geração do planejamento"><figcaption>Estado de processamento com explicação breve das ações internas. Evidências das heurísticas 1 e 8.</figcaption></figure>

### 5. Responsividade&#x20;

A aplicação seguirá o conceito mobile-first. Em casa, o usuário poderá planejar as compras no computador ou celular; no supermercado, poderá consultar e marcar itens diretamente pelo celular.&#x20;

#### Estratégia responsiva&#x20;

* **Adaptação de navegação:** barra inferior em telas estreitas e barra lateral em telas amplas.&#x20;
* **Adaptação de conteúdo:** cartões e receitas empilhados em mobile e distribuídos em grades no computador.&#x20;
* **Espaçamento adaptativo:** áreas clicáveis maiores no celular e largura máxima em telas largas para evitar linhas excessivamente longas.&#x20;
* **Leitura operacional:** valores, contadores e itens da lista permanecem visíveis sem exigir que o usuário memorize resultados entre etapas.&#x20;
* **Padrão mobile-first:** estilos começam em telas pequenas e ganham áreas laterais, grades e densidade maior em larguras maiores.&#x20;

A responsividade será validada em pelo menos três cenários: smartphone na etapa de onboarding, celular no supermercado para marcar itens e computador para revisar o planejamento e o cardápio.&#x20;

### 6. Backend&#x20;

O próprio Next.js será utilizado como backend, evitando um projeto separado em Python/FastAPI. Server Actions serão utilizadas em operações internas e Route Handlers quando endpoints HTTP forem necessários.&#x20;

src/app/api/ \
├── produtos/route.ts \
├── receitas/route.ts \
├── planejamento/route.ts \
└── ia/ \
&#x20;   └── sugestao/route.ts&#x20;

### &#x20;7. Validação&#x20;

O Zod será utilizado para validar orçamento, período, quantidade de pessoas, preferências e demais entradas. Valores inválidos, como orçamento negativo, zero pessoas ou período inválido, serão rejeitados antes do processamento.&#x20;

### 8. Banco de Dados&#x20;

PostgreSQL + Supabase + Prisma&#x20;

O PostgreSQL será o banco principal. O Supabase poderá hospedar o banco compartilhado pela equipe, enquanto o Prisma será utilizado como ORM para consultas e relacionamentos tipados.&#x20;

Next.js \
&#x20;  \| \
&#x20;  v \
Prisma ORM \
&#x20;  \| \
&#x20;  v \
PostgreSQL (Supabase)&#x20;

Entidades iniciais sugeridas: User, Product, Price, Recipe, RecipeIngredient, Planning, PlanningMeal, ShoppingList, ShoppingItem e FoodExpiration.&#x20;

### 9. Regras de Negócio&#x20;

As regras críticas serão implementadas em TypeScript e não delegadas à IA. O sistema calculará quantidades, embalagens, subtotais, custo total, agrupamento de ingredientes, compatibilidade com o orçamento e ordenação por validade.&#x20;

Orçamento disponível \
&#x20;       \| \
&#x20;       v \
Receitas selecionadas \
&#x20;       \| \
&#x20;       v \
Ingredientes necessários \
&#x20;       \| \
&#x20;       v \
Agrupamento + preços + embalagens \
&#x20;       \| \
&#x20;       v \
Cálculo do custo total \
&#x20;       \| \
&#x20;       v \
Total <= orçamento? \
&#x20;  SIM          NÃO \
&#x20;   \|            | \
Planejamento   Ajustar opções&#x20;

src/lib/ \
├── budget/ \
│   ├── calculate-budget.ts \
│   ├── calculate-packages.ts \
│   └── validate-budget.ts \
├── planning/ \
│   ├── generate-planning.ts \
│   └── group-ingredients.ts \
└── expiration/ \
&#x20;   └── sort-by-expiration.ts&#x20;

### 10. Inteligência Artificial&#x20;

O uso de IA no ComprasFit ocorre em duas frentes: assistiu a construção do projeto e é utilizado de forma limitada pelo backend em recursos opcionais de sugestão e revisão. As decisões críticas de quantidade, preço, embalagem e orçamento não são delegadas a modelos generativos.

#### Assistência à construção e ao cardápio

Ferramentas de IA para desenvolvimento, como o GitHub Copilot, apoiaram a organização da arquitetura MVC em Next.js, a criação de controladores, repositórios, esquemas Zod, testes Vitest e documentação. Assistentes generativos também contribuíram na fase inicial da concepção dos nomes das refeições, dos ingredientes e dos passos de preparo.

Todo esse conteúdo passou por revisão humana. Depois da aprovação, as receitas foram transformadas em dados estruturados e fixos no seed da aplicação, com porções, ingredientes, quantidades e instruções controladas pelo sistema. Dessa forma, o modelo não cria livremente pratos ou nomes de produtos que possam ser enviados ao usuário durante a execução.

#### Implementação da IA no backend

O backend integra opcionalmente o Google Gemini em `src/lib/gemini.ts`. O provedor recebe o modelo configurado pela variável `GEMINI_MODEL`, usando `gemini-3.5-flash-lite` como padrão. A chave da API é mantida no servidor e não é exposta ao frontend.

O sistema oferece dois endpoints relacionados à IA:

* **`POST /api/ia/sugestao`:** recebe o contexto do planejamento do usuário e filtra o catálogo real de receitas. O controller em `src/controllers/suggestion.controller.ts` exclui receitas já utilizadas e verifica restrições alimentares, itens disponíveis e compatibilidade dos ingredientes. As opções são priorizadas pelo aproveitamento dos itens já presentes na lista atual e limitadas a até três sugestões. Esse recurso usa regras determinísticas; o modelo generativo não cria receitas, altera produtos ou calcula o orçamento em tempo de execução.
* **`POST /api/ia/revisao`:** recebe o planejamento validado e utiliza indicadores agregados, como cobertura das refeições, repetição e aproveitamento do orçamento. O backend monta uma lista interna de dicas já cadastradas no sistema e envia ao Gemini apenas os indicadores e os IDs dessas dicas. A resposta da IA é usada somente para escolher a ordem das dicas.

Os dados das requisições e das respostas são validados por schemas Zod em `src/schemas/ai.schema.ts`. Também é verificado se o usuário é proprietário do planejamento solicitado. Os nomes dos ingredientes são normalizados e comparados exatamente com o catálogo autorizado; nenhuma correspondência parcial ou aproximada é aceita.

#### Onde a IA não atua

Os cálculos principais continuam determinísticos e são executados em `src/lib/planning/generate-planning.ts` e nos módulos de orçamento:

* distribuição das receitas ao longo do planejamento;
* cálculo das quantidades necessárias de cada ingrediente;
* agrupamento dos ingredientes;
* aplicação de preços e embalagens inteiras;
* cálculo dos subtotais e do custo total;
* bloqueio de planejamentos cujo custo ultrapasse o orçamento;
* ordenação por validade e filtros de restrição alimentar.

A IA não altera esses resultados, não cria correspondências de produtos e não substitui as regras financeiras da aplicação. Assim, um resultado incorreto do modelo não pode introduzir um ingrediente ou uma receita fora do catálogo aprovado.

#### Validação, fallback e segurança

O fluxo de uma solicitação de IA é:

1. validar o corpo da requisição e os campos necessários;
2. verificar se o planejamento pertence ao usuário autenticado;
3. calcular dados agregados ou carregar o catálogo real no backend;
4. remover receitas já usadas e validar restrições e produtos disponíveis;
5. enviar ao Gemini somente os fatos agregados ou indicadores permitidos;
6. validar a resposta por Zod e limitar os IDs a dicas cadastradas;
7. retirar IDs inexistentes ou repetidos;
8. retornar a resposta validada ou utilizar a ordem padrão determinística.

```text
Planejamento e catálogo controlados
                  |
                  v
Backend aplica regras determinísticas
                  |
                  v
Envio opcional de fatos agregados ao Gemini
                  |
                  v
Validação estrita da resposta por Zod
                  |
                  v
Dicas validadas / sugestão controlada
                  |
                  v
Fallback seguro em caso de falha
```

Se não houver chave configurada, o provedor estiver indisponível, ocorrer timeout, a resposta estiver fora do formato ou IDs inválidos forem devolvidos, o backend utiliza seu fallback determinístico. Esse mecanismo mantém o planejamento funcional sem depender da disponibilidade da IA.

Os resultados da IA foram submetidos a revisão manual do código e das receitas, validação do catálogo, validação do formato das respostas, testes Vitest e verificações de orçamento e segurança. Os testes cobrem geração do planejamento, orçamento, receitas vegetarianas, embalagens, receitas inexistentes, fallback e respostas da integração de IA. Os resultados não substituem avaliação nutricional profissional: restrições médicas e alergias continuam exigindo confirmação humana.

### 11. Estrutura Recomendada do Projeto&#x20;

comprasfit/ \
├── prisma/ \
│   ├── schema.prisma \
│   └── seed.ts \
├── public/ \
├── src/ \
│   ├── app/ \
│   │   ├── dashboard/ \
│   │   ├── planejamento/ \
│   │   ├── compras/ \
│   │   ├── refeicoes/ \
│   │   ├── validade/ \
│   │   └── api/ \
│   ├── components/ \
│   │   ├── ui/ \
│   │   ├── layout/ \
│   │   ├── planning/ \
│   │   ├── shopping/ \
│   │   └── recipes/ \
│   ├── lib/ \
│   │   ├── prisma.ts \
│   │   ├── ai.ts \
│   │   ├── budget/ \
│   │   ├── planning/ \
│   │   └── expiration/ \
│   ├── actions/ \
│   ├── schemas/ \
│   └── types/ \
├── tests/ \
├── .env.example \
├── package.json \
├── tsconfig.json \
└── README.md&#x20;

### 12. Fluxo Principal da Aplicação&#x20;

Novo planejamento \
&#x20;      \| \
&#x20;      v \
Orçamento + período + preferências \
&#x20;      \| \
&#x20;      v \
Refeições disponíveis \
&#x20;      \| \
&#x20;      v \
Ingredientes necessários \
&#x20;      \| \
&#x20;      v \
Consulta de preços \
&#x20;      \| \
&#x20;      v \
Cálculo do orçamento \
&#x20;  /              \ \
Cabe             Não cabe \
\|                  | \
v                  v \
Salvar          Ajustar opções \
\| \
+--> Refeições \
\| \
+--> Lista de compras \
&#x20;       \| \
&#x20;       v \
&#x20;  Marcar produtos \
&#x20;       \| \
&#x20;       v \
Registrar validade&#x20;

### 13. Testes&#x20;

Vitest será utilizado para testar cálculo de orçamento, cálculo de embalagens, agrupamento de ingredientes, subtotais, validação de orçamento, seleção de refeições e datas de validade.&#x20;

Exemplo: orçamento de R$ 300 e custo de R$ 285 deve produzir um planejamento válido. Orçamento de R$ 300 e custo de R$ 325 deve produzir um planejamento inválido.&#x20;

### 14. Deploy&#x20;

A aplicação Next.js poderá ser publicada na Vercel. O GitHub ficará conectado ao serviço de deploy, permitindo que alterações aprovadas na branch principal gerem novas versões automaticamente. O PostgreSQL permanecerá no Supabase.&#x20;

Desenvolvedor → Git → GitHub → Vercel → ComprasFit online&#x20;

### 15. Desenvolvimento Assistido por IA&#x20;

A arquitetura foi pensada para facilitar o desenvolvimento assistido por ferramentas como GitHub Copilot. O projeto utiliza TypeScript em praticamente toda a aplicação, frontend e backend no mesmo repositório, componentes reutilizáveis, bibliotecas populares, estrutura previsível, schemas de validação Zod e testes automatizados Vitest.&#x20;

* A IA auxiliou na criação de componentes, rotas, schemas, testes, consultas, refatorações e documentação.&#x20;
* As regras críticas estão separadas da interface e da IA, incluindo cálculos de orçamento, embalagens e compatibilidade das receitas.&#x20;
* Todo código ou conteúdo sugerido por IA passou por revisão humana e por validações técnicas antes de ser incorporado à branch principal.&#x20;

### 16. Git e GitHub&#x20;

Para o MVP, será adotado um fluxo simples de branches, evitando complexidade desnecessária.&#x20;

main \
├── feature/interface \
├── feature/database \
├── feature/planning \
├── feature/shopping-list \
└── feature/ai&#x20;

### 17. Documentação no GitBook&#x20;

O GitBook deverá registrar definição do problema, entrevistas, requisitos, arquitetura, stack, banco de dados, protótipos, regras de negócio, decisões técnicas, uso de IA, heurísticas de Nielsen, testes, resultados, limitações e melhorias futuras.&#x20;

### 18. Arquitetura Resumida&#x20;

COMPRASFIT \
&#x20;   \| \
&#x20;   v \
NEXT.JS (React + TypeScript) \
&#x20;   \| \
&#x20;   +--> Interface: Tailwind CSS + shadcn/ui \
&#x20;   \| \
&#x20;   +--> Backend: Server Actions + Route Handlers \
&#x20;   \| \
&#x20;   +--> Regras: TypeScript + Zod \
&#x20;            \| \
&#x20;            v \
&#x20;        Prisma ORM \
&#x20;            \| \
&#x20;            v \
&#x20;    PostgreSQL / Supabase \
&#x20;            \| \
&#x20;            +--> Dados \
&#x20;            \| \
&#x20;            +--> API de IA (via servidor)&#x20;

### 19. Stack Final Recomendada&#x20;

* Framework: Next.js&#x20;
* Linguagem: TypeScript&#x20;
* Frontend: React&#x20;
* Estilização: Tailwind CSS&#x20;
* Componentes: shadcn/ui&#x20;
* Ícones: Lucide React&#x20;
* Formulários: React Hook Form&#x20;
* Validação: Zod&#x20;
* Backend: Next.js Server Actions + Route Handlers&#x20;
* Banco de dados: PostgreSQL&#x20;
* Banco em nuvem: Supabase&#x20;
* ORM: Prisma&#x20;
* IA: API de LLM acessada pelo servidor&#x20;
* Testes: Vitest&#x20;
* Deploy: Vercel&#x20;
* Versionamento: Git + GitHub&#x20;
* Documentação: GitBook&#x20;

### 20. Justificativa da Escolha&#x20;

A stack foi escolhida por permitir o desenvolvimento de praticamente toda a aplicação em TypeScript, diminuindo a quantidade de tecnologias que a equipe precisa manter. O Next.js concentra frontend e backend em uma única aplicação; Tailwind CSS e shadcn/ui aceleram a construção da interface; Prisma simplifica a comunicação com o PostgreSQL; e o Supabase disponibiliza um banco remoto compartilhado.&#x20;

A arquitetura favorece o desenvolvimento assistido por IA por utilizar tecnologias populares, amplamente documentadas e uma organização previsível. Ao mesmo tempo, as regras críticas do ComprasFit continuam separadas da interface e da IA, permitindo testes automatizados e validação objetiva dos resultados.&#x20;

A solução foi dimensionada para o MVP acadêmico, evitando complexidade desnecessária e mantendo espaço para evolução futura.
