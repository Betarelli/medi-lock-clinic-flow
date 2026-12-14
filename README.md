<img width="1904" height="911" alt="image" src="https://github.com/user-attachments/assets/ee6b0dec-7b67-4fac-8af3-78d7ad76fbdb" /><p align="center">
  <a href="#português-pt-br"><strong>Português (PT-BR)</strong></a> &nbsp;|&nbsp;
  <a href="#english-en-us"><strong>English (EN-US)</strong></a>
</p>

---

# Português (PT-BR)

## MediLock — Copiloto Clínico com Acesso em Sala por Token Efêmero

> *"O histórico médico nas mãos do paciente; insights rastreáveis na tela do médico."*

Protótipo funcional desenvolvido durante o **Hack Inova OS 2.0 (HealthTech)** — Universidade Anhembi Morumbi (Campus Av. Paulista), respondendo ao **Desafio 04 — Copiloto Clínico Seguro**.

- **Protótipo Funcional Online:** [medi-lock-clinic-flow.lovable.app](https://medi-lock-clinic-flow.lovable.app/)

### O Problema e a Proposta

Em consultas médicas, pacientes frequentemente chegam com laudos e receitas fragmentados, enquanto profissionais têm pouco tempo para consolidar o histórico sem abrir mão de privacidade e confiabilidade.

O **MediLock** propõe uma experiência pré-consulta baseada em três pilares:

1. **Cofre sob controle do paciente:** envio prévio de exames e receitas para organização estruturada, mantendo os dados bloqueados antes do atendimento.
2. **Acesso presencial por token efêmero:** o médico visualiza o histórico apenas em sala, após o paciente informar um código temporário (ex.: `849-201`) ou QR Code.
3. **Copiloto rastreável com supervisão humana:** toda informação destacada aponta para o documento de origem, bloqueia inferências sem lastro em exames e mantém a decisão clínica 100% sob controle do médico. Ao encerrar a consulta, o token expira e o cofre volta a ser trancado.

### Validação com Usuários (N = 27)

Durante a maratona, realizamos pesquisa com 27 respondentes para validar o problema e o modelo de privacidade:

- **70,4%** perdem tempo relevante em consultas procurando exames ou repetindo histórico.
- **66,7%** já passaram por dificuldades por esquecer laudos ou receitas em papel.
- **88,9%** declararam intenção de uso do envio antecipado com liberação presencial por código.
- **51,9%** condicionaram a adesão à garantia explícita de que os dados fiquem inacessíveis fora da consulta.

### UI/UX, Acessibilidade e Prototipagem

- **Prototipagem Funcional:** interface construída com fluxo assistido por IA no **Lovable**, orientada a clareza de fluxos e separação visual entre **Modo Paciente** e **Modo Médico**.
- **Acessibilidade Nativa:** alto contraste, navegação por teclado e leitura em voz alta do token e dos alertas clínicos.
- **Conceito de Segurança Zero-Trust:** arquitetura planejada com banco relacional, *Row Level Security (RLS)* e registro de auditoria vinculado a sessões ativas.

### Telas do Protótipo

<img width="1904" height="911" alt="image" src="https://github.com/user-attachments/assets/2c3d3a23-1393-4375-9b74-91db20d73806" />
<img width="1897" height="908" alt="image" src="https://github.com/user-attachments/assets/b22a8a1a-8821-4d96-9d00-f2389fc50cfb" />



### Créditos Acadêmicos

Projeto desenvolvido no **Hack Inova OS 2.0** — Estudantes de Ciência da Computação, **Universidade Anhembi Morumbi**.

**Equipe (ordem alfabética):**
- Enrico Rodrigues da Silva
- Gustavo Betarelli Leite
- Leonardo Jorge Nobre de Lima

---

# English (EN-US)

## MediLock — Clinical Copilot with Ephemeral In-Room Token Access

> *"Medical history in the patient's hands; traceable insights on the doctor's screen."*

Functional prototype built during **Hack Inova OS 2.0 (HealthTech)** at Universidade Anhembi Morumbi (São Paulo, Brazil) for **Challenge 04 — Safe Clinical Copilot**.

- **Live Functional Prototype:** [medi-lock-clinic-flow.lovable.app](https://medi-lock-clinic-flow.lovable.app/)

### Problem & Solution

During medical appointments, patients often carry fragmented lab reports and prescriptions while clinicians have limited time to review history without compromising privacy or clinical accuracy.

**MediLock** introduces a pre-consultation workflow grounded in three principles:

1. **Patient-owned vault:** patients upload exams and prescriptions beforehand into a locked digital vault inaccessible outside the consultation.
2. **In-room ephemeral token handshake:** clinicians only access the timeline when the patient shares a short-lived numeric token (e.g., `849-201`) or QR Code in person.
3. **Traceable copilot with human-in-the-loop oversight:** every surfaced insight references its source document, discards unsupported suggestions, and keeps clinical decisions strictly with the physician. Once the visit ends, the token expires immediately.

### User Validation (N = 27)

A survey with 27 participants conducted during the hackathon validated both the pain point and the privacy model:

- **70.4%** lose significant consultation time searching for exams or repeating medical history.
- **66.7%** have experienced issues after forgetting paper reports or prescriptions.
- **88.9%** reported willingness to use pre-visit uploads unlocked via an in-room code.
- **51.9%** required explicit assurance that no third party can view their data outside the consultation.

### UI/UX, Accessibility & Prototyping

- **Functional Prototyping:** built using AI-assisted workflows in **Lovable**, focused on UX clarity and distinct visual modes for **Patient** and **Doctor** roles.
- **Built-in Accessibility:** high contrast, keyboard navigation, and speech synthesis for reading tokens and clinical alerts aloud.
- **Zero-Trust Architecture Concept:** designed around relational storage with Row Level Security (RLS) and session-scoped audit logging.

### Prototype Screens

<img width="1904" height="911" alt="image" src="https://github.com/user-attachments/assets/2c3d3a23-1393-4375-9b74-91db20d73806" />
<img width="1897" height="908" alt="image" src="https://github.com/user-attachments/assets/b22a8a1a-8821-4d96-9d00-f2389fc50cfb" />

### Academic Credits

Developed during **Hack Inova OS 2.0** — Computer Science students, **Universidade Anhembi Morumbi**.

**Team (alphabetical order):**
- Enrico Rodrigues da Silva
- Gustavo Betarelli Leite
- Leonardo Jorge Nobre de Lima
