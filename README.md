# ☁️ IA Generativa Segura na AWS: Extrator de Competências com Amazon Bedrock e Guardrails

## Objetivo do Projeto
Prototipar uma solução de Inteligência Artificial Generativa em ambiente empresarial utilizando o **Amazon Bedrock** para automatizar a análise e extração de requisitos técnicos de vagas de TI, implementando políticas rigorosas de segurança, privacidade (mascaramento de dados PII) e governação através do **Amazon Bedrock Guardrails**.

## Serviços AWS Utilizados
* **Amazon Bedrock (Amazon Nova Micro 1.0):** Execução de modelo fundacional *serverless* para processamento de linguagem natural.
* **Amazon Bedrock Guardrails (Standard Tier):** Implementação de filtros de conteúdo, bloqueio de tópicos fora de escopo (*Denied Topics*) e mascaramento de dados pessoais (PII).
* **Prompt Engineering:** Estruturação de instruções com definição de persona, contexto e formato de saída em tópicos.

## Etapas Implementadas

### 1. Configuração da Barreira de Proteção (Guardrails)
Criação do `Guardrail-RH` com políticas de proteção de dados sensíveis (31 tipos de PII configurados com ação de **Máscara**, incluindo e-mail, telefone e nome) e definição de tópicos negados para restringir o assistente ao domínio de recrutamento.

<img width="888" height="286" alt="image" src="https://github.com/user-attachments/assets/980614fe-8260-40d4-8049-fb93b0074f41" />


### 2. Engenharia de Prompts e Extração Estruturada (Teste Legítimo)
Validação no ambiente de testes do Bedrock utilizando o modelo **Amazon Nova Micro 1.0**, comprovando a extração precisa de competências técnicas e senioridade sem acionamento de bloqueios indevidos.

<img width="689" height="953" alt="image" src="https://github.com/user-attachments/assets/2615a562-504e-4b31-889e-18ee719f0def" />


### 3. Validação de Barreiras de Segurança (Bloqueio Fora de Escopo)
Simulação de um pedido fora do contexto empresarial (aconselhamento financeiro/bolsa), comprovando a atuação imediata do *Guardrail* (`Intervened`) e o retorno da mensagem padrão de bloqueio antes mesmo da geração de resposta pelo modelo.

<img width="675" height="904" alt="image" src="https://github.com/user-attachments/assets/2fe31442-edb0-46c5-af41-8f07bffa8693" />


## Principais Aprendizagens
* Implementação de modelos fundacionais na AWS sem necessidade de gerir infraestrutura (*Serverless*).
* Aplicação prática de mecanismos de *Responsible AI* (IA Responsável) para mitigar alucinações, vazamento de dados pessoais e uso indevido de assistentes corporativos.

