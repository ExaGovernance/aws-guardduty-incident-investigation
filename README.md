
# 🛡️ AWS GuardDuty — Incident Investigation

![AWS](https://img.shields.io/badge/AWS-Cloud%20Security-FF9900)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Incident%20Response-blue)
![AI](https://img.shields.io/badge/AI-Prompt%20Engineering-purple)
![License](https://img.shields.io/badge/License-MIT-green)

## 🎯 Objetivo

Projeto desenvolvido como parte do Desafio Criativo da DIO, integrando Inteligência Artificial, segurança em nuvem e investigação de incidentes cibernéticos.

O objetivo é transformar achados do Amazon GuardDuty em investigações estruturadas, rastreáveis e fundamentadas em evidências.

## 🔍 Escopo da investigação

- Identificação e classificação de ameaças.
- Formulação de hipóteses de segurança.
- Coleta e correlação de evidências.
- Investigação de atividades suspeitas no IAM.
- Recomendações de contenção.
- Avaliação de impacto operacional.
- Prevenção de alucinações da IA.

## ⚙️ Tecnologias e conceitos

| Tecnologia | Finalidade |
|---|---|
| Amazon GuardDuty | Detecção de ameaças |
| AWS CloudTrail | Auditoria de atividades |
| AWS IAM | Gestão de identidades e acessos |
| Inteligência Artificial | Apoio à investigação |
| Prompt Engineering | Estruturação da análise |
| Incident Response | Resposta a incidentes |

## 🧠 Metodologia

```mermaid
graph TD
    A[Achado do GuardDuty] --> B[Contextualização]
    B --> C[Formulação de hipóteses]
    C --> D[Coleta de evidências]
    D --> E[Análise de riscos]
    E --> F[Contenção]
    F --> G[Conclusão da investigação]
```

## 📂 Prompt de investigação

[Acessar o prompt completo](./guardduty-prompt-investigacao.md)

## 🧪 Cenários de validação

A avaliação simulada contempla três situações:

- Uso suspeito das credenciais do usuário-raiz.
- Ausência de informações necessárias à investigação.
- Atividade administrativa legítima em contexto ambíguo.

## 🔐 Princípios de segurança

- Menor privilégio.
- Preservação de evidências.
- Responsabilidade compartilhada.
- Continuidade operacional.
- Supervisão humana.
- Decisões fundamentadas em evidências.

## ⚠️ Disclaimer

Este projeto possui finalidade educacional. Os cenários são simulados e não representam incidentes reais. Nenhuma ação de contenção deve ser executada sem autorização e validação humana.

## 👨‍💻 Autor

**Edisio Manoel do Nascimento Junior**

EXA Governance | Cybersecurity | AI Governance | Cloud Security

## 📄 Licença

Distribuído sob a licença MIT.
