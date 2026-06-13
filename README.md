# ATS Automation — Triagem Inteligente de Candidatos com IA Generativa

> Pipeline de automação event-driven integrado ao ERPNext que processa candidaturas em tempo real, avalia aderência à vaga com LLM e notifica o candidato automaticamente — sem intervenção humana.

---

## Problema resolvido

Triagem manual gera gargalo de RH e inconsistência de critério entre vagas. Recrutadores avaliam currículos de forma diferente dependendo do cansaço, volume e momento do dia. Esta automação padroniza o critério de avaliação com IA generativa, reduz o tempo de resposta ao candidato e libera o time para etapas de maior valor (entrevistas, avaliações técnicas).

---

## Como funciona

```
ERPNext (nova candidatura)
        │
        ▼
   Webhook n8n
        │
        ▼
 Validação defensiva
  ├── Tem currículo anexado?  → Não → Rejeita automaticamente
  └── Tem vaga vinculada?     → Não → Coloca em Hold
        │
        ▼
 Roteamento por tipo de arquivo
  └── PDF → Extração de texto
        │
        ▼
 Busca descrição da vaga no ERPNext
        │
        ▼
 Agente de IA (Gemini 2.0 Flash)
  └── Compara currículo × descrição da vaga
  └── Retorna: FitLevel · Score (0–100) · Rating (1–5) · Justificativa
        │
        ▼
 Salva resultado no ERPNext via API REST
        │
        ▼
 Score ≥ 80 → Aceito   → Notificação via WhatsApp
 Score < 80 → Rejeitado → Notificação via e-mail (Outlook)
```

---

## Decisões técnicas

### Validação em cascata antes de consumir o LLM
O fluxo usa controle condicional (IF/Switch) para verificar pré-requisitos antes de qualquer chamada ao modelo. Candidaturas inválidas são descartadas localmente — o LLM só é acionado quando os dados estão completos. Isso reduz custo de tokens e elimina chamadas desnecessárias à API.

### Roteamento por tipo de arquivo com branches extensíveis
Um nó Switch roteia o processamento por extensão de arquivo (.pdf, .doc, .jpg). Cada formato tem seu próprio branch isolado, permitindo adicionar novos tipos sem alterar o fluxo principal — padrão de extensibilidade aplicado a RPA.

### Prompt estruturado com saída parseável
O prompt instrui o agente a retornar um formato fixo com campos nomeados (FitLevel, Score, Rating, Justificativa). O threshold de 80 pontos separa aceite de rejeição, tornando o critério auditável pelo RH — transparência operacional como requisito de design, não só automação.

### Notificação multicanal desacoplada
Os canais de saída (WhatsApp Business API e Microsoft Outlook) são branches independentes após a decisão de score. Adicionar ou remover um canal não afeta o restante do pipeline.

---

## Stack técnica

| Categoria | Tecnologias |
|---|---|
| Automação / RPA | n8n |
| IA Generativa / LLM | Google Gemini 2.0 Flash, LangChain Agent |
| Engenharia de Prompt | Prompt estruturado com formato fixo de saída |
| ERP / Backend | ERPNext (Frappe Framework) |
| Integração | REST API, Webhook, HTTP Request |
| Processamento de documentos | PDF Extraction (n8n native) |
| Notificações | WhatsApp Business API, Microsoft Outlook API |

---

## Resultados

| Métrica | Resultado |
|---|---|
| Candidaturas processadas sem leitura humana | 100% na triagem inicial |
| Tempo do webhook até notificação ao candidato | < 30 segundos (end-to-end) |
| Chamadas ao LLM em entradas inválidas | 0 — validação defensiva anterior à IA |
| Canais de saída desacoplados | 3 (ERP, e-mail, WhatsApp) sem retrabalho de código |

---

## Estrutura do repositório

```
ats-triagem-candidatos/
├── README.md
├── flow/
│   └── ats_triagem.json     # Fluxo completo importável no n8n
└── docs/
    └── arquitetura.md       # Detalhamento das decisões de arquitetura
```

### Como importar o fluxo

1. Acesse sua instância do n8n
2. Vá em **Workflows → Import from file**
3. Selecione `flow/ats_triagem.json`
4. Configure as credenciais: ERPNext, Google Gemini, WhatsApp Business e Microsoft Outlook
5. Ative o webhook e configure o trigger no ERPNext (DocType: Job Applicant, evento: insert)

---

## Limites conhecidos e próximos passos

**Trade-offs conscientes nesta versão:**

- **PDFs escaneados (imagem)** não são suportados — branch de OCR com Google Vision API / AWS Textract está mapeado para a próxima versão
- **Saída do LLM parseada via regex** — migração para structured outputs com JSON schema planejada para eliminar fragilidade em mudanças de formato
- **Threshold hardcoded em 80 pontos** — candidato a variável de ambiente configurável por perfil de vaga
- **Sem tratamento de erro centralizado** — próxima versão inclui Error Trigger com notificação ao time de RH em caso de falha

---

## Sobre o projeto

Desenvolvido como parte do portfólio de automação e IA aplicada a processos de RH. O fluxo foi construído, analisado criticamente e documentado com foco em escalabilidade, rastreabilidade e manutenibilidade — não apenas funcionalidade imediata.
