# ChargeWise AI

## Integrantes

- Miguel Piedade — RM572445
- Arthur de Oliveira — RM568986
- Rafael Zani — RM569033

---

## Sobre o Projeto

O ChargeWise AI é um chatbot inteligente desenvolvido para auxiliar condomínios que utilizam carregadores de veículos elétricos dentro do contexto do EV Challenge 2026 da GoodWe.

O projeto foi idealizado para solucionar problemas relacionados ao gerenciamento compartilhado de carregadores elétricos em ambientes residenciais, oferecendo suporte automatizado para moradores, síndicos e operadores.

---

## Problema Abordado

Com o crescimento do uso de veículos elétricos, muitos condomínios começaram a enfrentar dificuldades no gerenciamento das estações de recarga.

Os principais problemas encontrados são:

- Falta de controle sobre utilização dos carregadores;
- Ausência de registros organizados de recarga;
- Dificuldade no cálculo de cobrança individual;
- Falta de comunicação eficiente entre usuários e administração;
- Conflitos de agendamento;
- Falta de monitoramento operacional em tempo real.

Atualmente, muitos condomínios realizam esses processos manualmente, causando erros, atrasos e falta de transparência.

---

## Solução Proposta

O ChargeWise AI será um chatbot operacional integrado ao sistema EV ChargeOps da GoodWe.

Seu objetivo é automatizar o suporte e facilitar o gerenciamento das recargas elétricas dentro de condomínios.

O chatbot será capaz de:

- Informar disponibilidade dos carregadores;
- Mostrar histórico de utilização;
- Explicar cobranças e consumo;
- Auxiliar em falhas simples;
- Realizar suporte operacional;
- Orientar moradores e síndicos;
- Auxiliar no agendamento de recargas.

---

## Persona Principal

### Síndicos e moradores de condomínios

O projeto foi direcionado ao contexto condominial por apresentar um cenário mais próximo da realidade operacional da GoodWe.

Os síndicos precisam controlar custos, monitorar utilização e evitar conflitos.

Já os moradores precisam de suporte rápido, clareza nas cobranças e facilidade para utilizar os carregadores.

---

## Tecnologias Selecionadas

| Tecnologia | Finalidade | Justificativa |
|---|---|---|
| Python | Backend | Linguagem simples, robusta e muito utilizada em IA |
| FastAPI | API REST | Alta performance e fácil integração |
| OpenAI API | Modelo de IA | Excelente compreensão contextual |
| LangChain | Orquestração de IA | Gerenciamento de contexto e memória |
| PostgreSQL | Banco de Dados | Armazenamento seguro e escalável |
| GitHub | Versionamento | Organização e colaboração |

---

## Justificativa Técnica

A escolha do Python foi realizada devido à sua ampla compatibilidade com soluções de inteligência artificial e APIs.

O FastAPI foi escolhido pela facilidade de construção de APIs modernas e pela alta performance.

A OpenAI API foi selecionada pela capacidade avançada de compreensão de linguagem natural, permitindo respostas mais precisas e contextualizadas.

O LangChain será utilizado para controlar contexto, memória conversacional e integração entre o modelo de IA e os dados operacionais.

O PostgreSQL será responsável pelo armazenamento das informações dos usuários, sessões de recarga e registros operacionais.

---

## Fluxograma do Sistema

![Fluxograma](docs/fluxograma.png)

---

## Funcionamento do Chatbot

1. O usuário envia uma pergunta pelo aplicativo;
2. O backend recebe a solicitação;
3. O sistema valida o usuário;
4. O banco de dados é consultado;
5. O contexto é enviado ao modelo de IA;
6. O modelo gera uma resposta contextualizada;
7. A resposta retorna ao usuário;
8. Os logs são armazenados para monitoramento.

---

## Estrutura do Projeto

```
chargewise-ai/
│
├── README.md
├── docs/
│   ├── fluxograma.png
│   ├── modelo_testes.md
│   └── system_prompt.md
│
├── backend/
│   ├── main.py
│   ├── routes.py
│   └── database.py
│
└── frontend/
```

---

## Modelo de Testes

O modelo de testes utilizado encontra-se no arquivo:

```
/docs/modelo_testes.md
```

---

## Prompt Base do Sistema

O prompt utilizado para contextualizar o modelo encontra-se em:

```
/docs/system_prompt.md
```

---

## Objetivos da Sprint 1

- Explorar o contexto do EV Challenge 2026;
- Definir o escopo do chatbot;
- Selecionar tecnologias;
- Criar documentação inicial;
- Elaborar fluxo de funcionamento;
- Construir modelo inicial de testes;
- Definir o system prompt do projeto.

---

## Considerações Finais

O ChargeWise AI foi pensado como uma solução operacional real para condomínios que utilizam carregadores elétricos compartilhados.

A proposta busca aumentar a organização, reduzir conflitos e automatizar processos importantes relacionados à mobilidade elétrica.