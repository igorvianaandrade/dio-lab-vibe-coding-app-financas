# Educador Financeiro Inteligente

Aplicativo de educação financeira desenvolvido a partir de um PRD criado com apoio do Copilot e prototipado utilizando o Lovable.

## Resultado Final

🔗 **Protótipo:** https://papo-do-bolso.lovable.app

---

# 1. PRD Utilizado

## PRD Refinado no Copilot Web

O projeto foi construído a partir de um Product Requirements Document (PRD) detalhado, refinado com apoio do Copilot, contendo requisitos funcionais, acessibilidade, experiência conversacional, gestão financeira, metas, OCR e integração com IA.

> O PRD completo utilizado para geração do protótipo encontra-se neste repositório.
https://github.com/igorvianaandrade/dio-lab-vibe-coding-app-financas/blob/main/PRD.md
---

# 2. Interações com IA

## BMC(Business Model Canvas)

https://github.com/igorvianaandrade/dio-lab-vibe-coding-app-financas/blob/main/BMC.md 

## Prompt Utilizado no Lovable

```text
Criar um prototipo para um app de finanças pessoais com base no seguinte PRD(Product Requirements Document): {PRD}
```

## Resultado Gerado pelo Lovable

### Tela Inicial
![Tela Inicial](https://github.com/user-attachments/assets/5b66f9aa-6818-4bf2-8229-0aa7d525d432)
![Tela Inicial](https://github.com/user-attachments/assets/18a64b98-5650-4fd5-ac55-a150ee3394ab)

### Dashboard Adaptativa

#### SIMPLES
![Dashboard Adaptativa](https://github.com/user-attachments/assets/9d7f2dcc-3814-459b-8444-9a1165706ca0)

#### INTERMEDIÁRIO
![Dashboard Adaptativa](https://github.com/user-attachments/assets/fe969b65-50c4-4034-ba32-2b28dfef1355)

#### AVANÇADO
![Inicio da tela](https://github.com/user-attachments/assets/7d0f8cec-f1f0-46b6-9893-5c381522cdb1)
![Fim da tela](https://github.com/user-attachments/assets/951e774a-4d23-4b92-9e39-60ee9604cc18)

### Experiência Conversacional
![Experiência Conversacional](https://github.com/user-attachments/assets/fdd6a1a7-6587-4426-bfb5-96f1acdfb35e)

### Receitas e Gastos
![Receitas e Gastos](https://github.com/user-attachments/assets/65312216-b11e-460f-95c4-684084339b48)

### Metas
![Metas](https://github.com/user-attachments/assets/5f1b2f1c-1ccb-4978-b09f-76f3290d9c9d)

### Alertas Inteligentes
![Alertas Inteligentes](https://github.com/user-attachments/assets/ebe9242b-5ad7-4924-9c5b-80b087bd5ed2)

### Perfil do Usuário - Configuração Financeira

<img width="1906" height="682" alt="image" src="https://github.com/user-attachments/assets/c91a43aa-8a16-4613-86e6-5e0aea868865" />
<img width="1896" height="842" alt="image" src="https://github.com/user-attachments/assets/27de0aff-ec42-473e-b925-0727fcfba3e8" />


### Modal de Lançamento de Gastos
![Lançamento de Gastos](https://github.com/user-attachments/assets/7191d073-a40c-49a9-a049-f71469f2b60e)

### Modal de Nova Meta
![Nova Meta](https://github.com/user-attachments/assets/677aa6f1-915b-41bc-b421-acece73e2918)

### Modal de Nova Conta
![Nova Conta](https://github.com/user-attachments/assets/e553cb8c-6241-40e4-b0ee-e8e38605c7d4)

---

# 3. Resumo do Aplicativo

O Educador Financeiro Inteligente é um aplicativo de educação financeira que auxilia usuários a organizar receitas, despesas, metas financeiras e reservas de emergência por meio de uma experiência conversacional baseada em IA.

O objetivo é simplificar a gestão financeira pessoal utilizando uma interface acessível, intuitiva e educativa.

## Principais Funcionalidades

### Assistente Financeiro com IA

- Registro de receitas e despesas por conversa
- Respostas educativas e personalizadas
- Orientações financeiras em linguagem simples

### Gestão Financeira

- Controle de entradas e saídas
- Histórico financeiro
- Categorização automática de gastos

### Dashboard Inteligente

- Visão consolidada da situação financeira
- Modos Simplificado, Intermediário e Avançado
- Indicadores e evolução financeira

### Gestão de Metas

- Reserva de emergência
- Planejamento para quitação de dívidas
- Objetivos financeiros personalizados

### Alertas Inteligentes

- Contas próximas do vencimento
- Contas em atraso
- Acompanhamento de metas

### OCR Financeiro

- Leitura automática de boletos, contas e notas fiscais
- Extração de valores, vencimentos e categorias

### Recomendações Personalizadas

- Sugestões educacionais adaptadas ao perfil financeiro do usuário
- Conteúdo voltado para organização financeira e investimentos

---

# 4. Exemplos de Conversas com a IA

Um dos diferenciais do projeto foi a estrutura das respostas da IA baseada em três pilares:

- Minha Situação Financeira Atual
- Minha Situação Financeira Futura Ideal
- Como Estou Indo?

### Exemplo de Conversa
- Minha Situação Financeira Atual
![tela part 1](https://github.com/user-attachments/assets/7554ae50-da11-465b-9173-7d21d9ff3628)
- Minha Situação Financeira Futura Ideal
![tela part 2](https://github.com/user-attachments/assets/89dbf9ae-d158-4662-af10-ebeee8e7e19e)
- Como Estou Indo?
![tela part 3](https://github.com/user-attachments/assets/74ec900f-65f5-400d-a498-029e6b14695a)

---

# 5. Reflexão Sobre o Processo

## O que funcionou bem?

Apesar do PRD ter se tornado bastante extenso após o refinamento realizado no Copilot, o Lovable conseguiu gerar, em uma única interação, um resultado funcional e suficiente para validar grande parte das funcionalidades propostas.

## O que não funcionou como o esperado?

A IA não mantém consistência total entre os dados exibidos e as informações registradas no sistema.

Alguns exemplos observados:

- Diferenças entre saldo apresentado e movimentações registradas
- Pagamentos de metas não impactam os gastos do mês
- O dashboard exibe apenas dados do mês atual
- Não é possível consultar facilmente períodos anteriores
- Algumas funcionalidades ficaram incompletas durante a geração do código

Esses pontos mostram que aplicações mais complexas ainda exigem acompanhamento técnico e validação manual além do processo de vibecoding.

## O que aprendi sobre conversar com IAs?

O principal aprendizado foi perceber como a qualidade do resultado está diretamente relacionada à qualidade do contexto fornecido.

Um PRD detalhado permitiu que a IA entendesse não apenas as funcionalidades desejadas, mas também a experiência esperada para o usuário.

Também me chamou atenção a forma como o Educador Financeiro estruturou as respostas utilizando:

- Minha Situação Financeira Atual
- Minha Situação Financeira Futura Ideal
- Como Estou Indo?

Essa organização tornou as respostas mais úteis, educativas e fáceis de entender, aproximando a experiência de um verdadeiro orientador financeiro digital.
