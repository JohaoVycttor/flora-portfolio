# Flora — Agente de IA para atendimento via WhatsApp

Projeto de Engenharia de Software aplicado à automação de atendimento odontológico. A Flora auxilia no atendimento inicial, preserva o contexto da conversa, responde dúvidas gerais e encaminha solicitações para a equipe humana.

Esta é uma **versão de portfólio baseada no workflow v0.4.1 preservado em novembro de 2026**, uma referência da versão usada em produção. Não é o ambiente de produção, uma cópia do banco de clientes ou uma confirmação do estado atual do servidor.

## Principais funcionalidades

- Integração via webhooks com a Evolution API para receber e enviar mensagens pelo WhatsApp.
- Normalização e agrupamento de mensagens para evitar respostas isoladas quando o cliente envia vários textos.
- Agente OpenAI conectado a memória persistente em PostgreSQL.
- Transcrição de mensagens de áudio, com tratamento do caminho de erro.
- Registro estruturado de solicitações de atendimento humano por ferramenta SQL.
- Controle de estado do atendimento e verificação de permissão antes da chamada à IA e antes do envio da resposta, para reduzir interferências no atendimento humano.
- Registro das mensagens, cancelamento e agendamento de follow-up de conversa quando se espera uma resposta.

## Arquitetura

```mermaid
flowchart TD
    A[WhatsApp] --> B[Evolution API]
    B --> C[Webhook n8n]
    C --> D[Normalização e estado do atendimento]
    D --> E{Mensagem de áudio?}
    E -->|Sim| F[Transcrição]
    E -->|Não| G[Agrupamento]
    F --> G
    G --> H{IA autorizada?}
    H -->|Sim| I[Agente OpenAI]
    I <--> J[(Memória PostgreSQL)]
    I --> K[Ferramenta de handoff]
    K --> L[(Estado e solicitações no PostgreSQL)]
    I --> M{Envio autorizado?}
    L --> M
    M -->|Sim| N[Resposta via Evolution API]
    M -->|Não| O[Não enviar]
    N --> P[Registro e follow-up]
```

## O que está neste repositório

- `workflows/flora-portfolio-v0.4.1.json` — workflow preservado de 47 nós, com a estrutura e conexões originais. Mantém os nós de integração e os sete nós de depuração, que estão desativados por segurança. Remove chaves, referências de credenciais, identificadores do ambiente e endpoints privados. Os IDs e sessões de testes são substituídos por valores fictícios configuráveis. O prompt e as orientações da ferramenta foram generalizados para uma clínica fictícia. O workflow está inativo por padrão.
- Este README documenta o fluxo, as decisões de arquitetura e os limites da versão de portfólio.

## Como explorar

1. Prepare uma instância local e isolada do n8n, PostgreSQL e Evolution API (Docker Compose é uma opção). Não reutilize banco ou instância de produção.
2. Importe o JSON no n8n. O workflow vem desativado; mantenha assim durante a configuração.
3. Nos nós PostgreSQL, selecione uma credencial do banco de testes. Crie tabelas de demonstração compatíveis com as consultas, incluindo `atendimento_status`, `atendimento_handoffs`, `pending_messages`, `bot_sent_messages`, `n8n_chat_histories` e `conversation_followups`. Nenhuma tabela ou dado da clínica é fornecido.
4. Nos nós OpenAI, selecione suas credenciais e um modelo disponível. No agente, personalize o prompt genérico para as informações da sua própria clínica fictícia. Não adicione dados reais ao repositório.
5. Nos nós HTTP, substitua `http://evolution-api:8080` pela URL local da sua Evolution API e `DEMO_INSTANCE` pelo nome de sua instância de teste. Configure a credencial **Header Auth** com o header `apikey` e sua própria chave no gerenciador de credenciais do n8n, jamais no JSON. Configure o webhook `flora-portfolio-demo` para receber os eventos da sua instância de testes e revise sua autenticação.
6. Os sete nós de depuração continuam visíveis, porém desativados. `lab_CONFIGURE_TEST_SESSION` é um placeholder de sessão fictícia e `CONFIGURE_TEST_FOLLOWUP_ID` marca o ID de exemplo (0). A ramificação de limpeza contém operações de exclusão: use somente em um banco descartável de laboratório, nunca em um banco com dados reais. Revise e teste antes de ativar qualquer parte.

A versão não contém tabelas com dados de pacientes, registros de conversa, informações comerciais, instruções internas da clínica ou infraestrutura de produção. Não use o workflow diretamente como sistema clínico. Antes de um deploy, valide autenticação do webhook, parametrização SQL, concorrência, privacidade e retenção de dados, idempotência, monitoramento e todos os caminhos de erro. As integrações auxiliares e as configurações de produção foram intencionalmente deixadas fora.

## Tecnologias

n8n · OpenAI API · Evolution API · PostgreSQL · Docker Compose · Redis.

## Demonstração em vídeo

[**Assistir ao vídeo de 1min04s**](demo/Flora_Demonstracao_Johao_Vycttor.mp4) · apresentação visual e legendada, sem narração, com a arquitetura, as respostas reais da sessão fictícia e a confirmação do registro da solicitação no laboratório.

O vídeo é uma reconstituição do teste real, não uma gravação de atendimento a um paciente. Os prints abaixo mostram o workflow executado no n8n.

## Evidências de execução no laboratório

Teste real no n8n v0.4.5, em 29/12/2026, com uma paciente fictícia solicitando atendimento humano. A execução foi registrada como bem-sucedida em 7,429 s. Nenhum dado real de pacientes ou credencial é exibido.

<img width="1200" height="716" alt="clipboard" src="https://github.com/user-attachments/assets/e6bf2344-2bc3-413f-a7a5-514d3c931d6d" />


**Detalhe da execução: agente, ferramentas e conferência do registro.**

<img width="1200" height="716" alt="clipboard" src="https://github.com/user-attachments/assets/2c9041f4-f095-4f55-91b8-e142834b2c81" />
