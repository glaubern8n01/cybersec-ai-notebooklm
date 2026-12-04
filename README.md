# CyberSec AI — Jornada de Aprendizagem em Cibersegurança

Projeto desenvolvido para o desafio **Treinando uma IA de Aprendizagem** do bootcamp Riachuelo — Cibersegurança, da DIO.

## Objetivo
Construir um segundo cérebro especializado em cibersegurança, apoiado em fontes institucionais e técnicas, para organizar uma trilha de aprendizagem progressiva e consultar conceitos com referências rastreáveis.

[Acessar o notebook](https://notebook.google.com/notebook/4ca451ea-6909-440a-a964-0eeea85c899d) · [Link alternativo](https://notebooklm.link.google/DXPYZuyNxTm9)

## Metodologia
1. Definição do tema e pesquisa de fontes com Deep Research (38 resultados).
2. Seleção de materiais de OWASP, MITRE, NIST, CERT.br, OffSec e PortSwigger; importação do relatório de pesquisa.
3. Envio de uma diretriz de comportamento no chat, com foco em português brasileiro, referências e ética.
4. Duas consultas sobre frameworks e geração de materiais no Estúdio.
5. Inclusão de uma videoaula, conforme registro do estudante.

Veja a [lista de fontes](fontes.md) e a [diretriz utilizada](prompts.md).

## Perguntas e resultados

### 1. Quais são as seis funções do NIST CSF 2.0 e como aplicá-las em uma pequena empresa?
O notebook apresentou Governar (políticas e responsabilidades), Identificar (inventário e riscos), Proteger (autenticação, atualizações e backups), Detectar (monitoramento), Responder (contenção) e Recuperar (restauração de serviços).

Referências associadas aos conceitos: NIST CSF 2.0 e materiais do CERT.br. A atribuição individual de citações da primeira resposta não foi capturada nos prints disponíveis. A recomendação de reiniciar equipamentos suspeitos não deve ser automática: é importante preservar evidências e seguir um plano de resposta a incidentes.

### 2. Qual é a diferença entre OWASP Top 10, MITRE ATT&CK e NIST CSF 2.0?

| Referencial | Síntese da resposta | Fontes identificadas pelo notebook |
|---|---|---|
| OWASP Top 10 | Conscientização sobre riscos críticos em aplicações web | OWASP Top 10:2025; relatório do Deep Research |
| MITRE ATT&CK | Base de conhecimento de táticas e técnicas adversárias | Get Started, Enterprise Matrix e Enterprise Techniques |
| NIST CSF 2.0 | Governança e gestão de riscos de cibersegurança | The NIST Cybersecurity Framework (CSF) 2.0; relatório do Deep Research |

Os referenciais são complementares: o NIST orienta a gestão, o MITRE apoia a análise de comportamento adversário e o OWASP orienta a segurança de aplicações. O OWASP Top 10 é um recurso de conscientização, não uma garantia de ausência de vulnerabilidades.

Evidências reais do chat: [comparação e citações](evidencias/chat-01.png), [quadro comparativo](evidencias/chat-02.png) e [referências do NIST](evidencias/chat-03.png).

## Materiais gerados
- [Mapa mental (PNG)](materiais/mapa-mental.png)
- [Apresentação de 12 slides (PDF)](materiais/apresentacao.pdf)

![Mapa mental do projeto](materiais/mapa-mental.png)

O relatório interativo também foi gerado no notebook, mas não foi exportado.

## Limitações e revisão
O notebook pode cometer erros. A fonte NIST SP 800-12 Rev. 1 apareceu com erro de importação; não foi contabilizada como fonte ativa validada. A importação da videoaula foi relatada pelo estudante, sem captura de confirmação. Os materiais foram gerados antes da inclusão do vídeo. O acesso público do notebook deve ser testado em janela anônima antes da submissão.

As práticas de segurança ofensiva são destinadas exclusivamente a ambientes autorizados. Os materiais são educacionais e não substituem documentação oficial.
