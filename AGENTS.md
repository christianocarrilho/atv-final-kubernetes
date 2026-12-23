# Revisão do roteiro de Kubernetes

## Decisão editorial já aprovada

As boas práticas de Kubernetes são o assunto central. A triagem jurídica é um exemplo hipotético inspirado na atuação do autor na PGE/MS. Não atribua à instituição uma implementação ou decisão de arquitetura.

Os slides 1 a 4 apresentam objetivo, contexto, plataforma e fundamentos. Nos slides 5 a 13, organize a explicação pelas escolhas de desenho, instalação e manutenção nos seis assuntos do enunciado. Nos slides 14 a 16, sintetize as escolhas, responda às perguntas iniciais e encerre com as fontes.

## Critério para o trabalho acadêmico, os slides e o roteiro

Selecione as práticas antes de considerar o exemplo jurídico. Para cada uma das 18 combinações, parta do enunciado e do material do professor. Pergunte que risco de um ambiente Kubernetes gerenciado continuaria relevante se a aplicação fosse outra. O cenário das petições deve ilustrar as decisões, sem determinar ou limitar a seleção.

Priorize lacunas que possam causar indisponibilidade, perda de dados, exposição indevida ou dificuldade de recuperação. Diferencie controles gerais de escolhas condicionadas à carga ou ao provedor. Não inclua mecanismos só para ampliar a lista. O documento pode aprofundar decisões que a fala de 15 minutos apenas sintetiza.

Priorize as boas práticas de uso, configuração e operação de Kubernetes gerenciado em nuvem pública. Decisões de engenharia de software entram como contexto complementar. Por exemplo, a fila desacopla o processamento na aplicação. No cluster, a equipe pode separar API e OCR em Deployments para atualizar e dimensionar cada componente de forma independente.

Para cada um dos seis assuntos nas três fases, identifique a decisão da equipe, o risco mitigado, o recurso ou procedimento que a concretiza e como verificar o resultado. No desenho, explique a escolha. Na instalação, indique a configuração e o teste inicial. Na manutenção, mostre o que acompanhar e como agir diante de desvios. Distinga o que depende do provedor, do contrato ou de integrações externas. Não atribua ao cluster garantias da aplicação.

Antes de aprovar cada trecho, pergunte qual decisão concreta sobre Kubernetes gerenciado o leitor aprende a tomar. Se a explicação servir integralmente para uma aplicação em máquinas virtuais sem Kubernetes, explicite a ligação com o cluster ou reduza o trecho a contexto. Confira se o texto, o diagrama e a fala destacam a mesma decisão.

## Antes de apresentar uma fala ao autor

1. Confira o slide, a seção correspondente da proposta e a transição anterior. Identifique a fase, os assuntos e as decisões que o professor precisa conseguir avaliar.
2. Para cada decisão, diga qual prática recomenda e explique na mesma passagem o problema que ela evita ou o benefício que traz. Use o exemplo jurídico em uma frase curta para mostrar o efeito da escolha. Acompanhe o desenho sem narrar cada seta.
3. Faça o teste de retirar o exemplo jurídico. Ainda fica claro o que recomendar e por quê? Se sobrar apenas uma lista de ferramentas ou uma descrição do fluxo, reescreva antes de mostrar ao autor.
4. Diferencie decisões da aplicação, recursos do Kubernetes e responsabilidades do provedor. Evite prometer disponibilidade só com réplicas ou mensageria. Explique a condição que permite o resultado.
5. Confira se a fala responde ao gancho anterior e prepara o próximo slide. Se o desenho dificultar a explicação, proponha um ajuste visual e aguarde a revisão do autor.

## Exemplo de aplicação no slide 5

“Pra reduzir a exposição à internet, eu concentraria no Gateway só as rotas públicas necessárias. Assim, o OCR, a fila e o banco ficariam acessíveis apenas pela rede interna.”

Explique também por que a consulta independe do OCR. A API salva o protocolo antes do processamento assíncrono e a consulta lê esse registro sem chamar o OCR. Use o PDF malicioso como gancho para discutir os limites do TLS e a contenção de incidentes no slide 6.

## Dinâmica de revisão e gravação

- Escreva em português brasileiro, na primeira pessoa do singular, em tom de conversa com o professor. Separe instruções visuais da fala. Explique termos novos com brevidade.
- Trabalhe um slide por vez. Preserve as falas aprovadas. Quando o autor pedir uma prévia, mostre a fala e a transição antes de editar os arquivos. Não reabra decisões já fechadas sem um motivo concreto.
- Ao aplicar alterações aprovadas, sincronize roteiro, notas, apresentação editável, PDF e material privado de leitura conforme o escopo. Preserve a paleta azul. Confira o tempo total de 15 minutos pelo ritmo real do autor. Se faltar tempo, corte primeiro a descrição do fluxo e repetições, preservando a justificativa das práticas.
- A narração é do autor. Não sintetize nem clone sua voz. Não faça commit ou publicação sem solicitação.
