 Material Didático gerado pela IA e revisado — Analisando Domínios de Negócio
## Baseado no Capítulo 1 de "Learning Domain-Driven Design" (Vlad Khononov)

---

## 1. Objetivo do capítulo

O primeiro capítulo do livro estabelece a base conceitual do DDD (Domain-Driven Design) antes de entrar em padrões técnicos: entender **o negócio antes do software**. A ideia central é que um sistema bem projetado nasce da compreensão profunda do domínio de negócio que ele serve — e não o contrário.

---

## 2. O que é um "domínio de negócio"

- **Domínio** é a área de conhecimento e atividade em torno da qual a organização opera — o "negócio" em si, com suas regras, processos e objetivos.
- Toda empresa atua em pelo menos um domínio principal, mas normalmente lida com **múltiplas áreas de conhecimento** que precisam trabalhar juntas para que o negócio funcione (ex.: uma seguradora lida com subscrição de apólices, mas também com RH, contabilidade, TI etc.).
- Para o software, entender o domínio significa entender **por que** o sistema existe, não apenas **o que** ele deve fazer.

---

## 3. Subdomínios: dividindo para entender

Um domínio de negócio complexo é decomposto em **subdomínios** — partes menores e mais coesas do problema. Essa decomposição é essencial porque nenhuma equipe consegue modelar um negócio inteiro de uma vez.

O capítulo apresenta três tipos de subdomínios:

### 3.1 Core Domain (Domínio Central)
- É a razão de existir da empresa — a atividade que gera **vantagem competitiva**.
- É onde a empresa deve investir mais esforço de modelagem e engenharia, pois é o diferencial em relação aos concorrentes.
- Tende a mudar com frequência, pois reflete a estratégia e a inovação do negócio.

### 3.2 Supporting Subdomain (Subdomínio de Apoio)
- Necessário para o negócio funcionar, mas **não é fonte de vantagem competitiva**.
- Costuma ter regras específicas da empresa, mas relativamente simples.
- Não compensa investir grande sofisticação técnica aqui — o retorno é baixo.

### 3.3 Generic Subdomain (Subdomínio Genérico)
- Resolve um problema **comum a qualquer empresa do setor** (ex.: autenticação, envio de e-mails, processamento de pagamentos).
- Já existem soluções prontas e maduras no mercado.
- A recomendação prática é **comprar ou usar soluções existentes** em vez de desenvolver do zero.

> **Ideia-chave:** nem todo código merece o mesmo nível de cuidado. Reconhecer em qual tipo de subdomínio você está trabalhando ajuda a decidir onde investir tempo de design e onde simplesmente reaproveitar soluções prontas.

### 3.4 Visualizando a diferenciação x complexidade

A figura abaixo ilustra como os três tipos de subdomínio se posicionam em relação a dois eixos: **diferenciação de negócio** (o quanto aquilo é fonte de vantagem competitiva) e **complexidade da lógica** (o quanto aquela lógica exige modelagem sofisticada).

![Matriz de diferenciação de negócio x complexidade da lógica, mostrando Core domain no canto de alta diferenciação e alta complexidade, Supporting subdomain em posição intermediária de baixa diferenciação, e Generic subdomain com baixa diferenciação e menor complexidade](/images/matriz-subdominios.svg)

Quanto mais um subdomínio se aproxima do canto superior direito (alta diferenciação + alta complexidade), maior o retorno de investir em um modelo de domínio rico e em uma equipe dedicada — esse é o território do Core Domain. Os subdomínios de apoio e genéricos, por ficarem mais à esquerda e mais abaixo, pedem soluções mais simples ou prontas.

---

## 4. Domain Expert (Especialista de Domínio)

- É a pessoa que detém o conhecimento aprofundado do negócio — não necessariamente um cargo técnico.
- Pode ser um usuário experiente do sistema atual, um gestor de área, um analista de processos etc.
- O papel do time de desenvolvimento é **extrair e traduzir** esse conhecimento em modelos de software, e isso exige diálogo constante, não apenas documentos de requisitos.

---

## 5. Por que isso importa para quem desenvolve software

- Investir esforço de modelagem sofisticado em um subdomínio genérico é desperdício.
- Não investir o suficiente no domínio central é um risco estratégico — é aí que está o diferencial do negócio.
- Entender essa classificação ajuda times a **priorizar** onde aplicar padrões táticos de DDD (como agregados, entidades ricas etc.) e onde simplesmente integrar ferramentas de terceiros.

---

