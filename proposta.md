# Boas práticas de Kubernetes

## Desenho, instalação e manutenção em nuvem pública gerenciada

Autor: Christiano Henrique Carrilho Lopes da Silva

Modalidade: Ensino on-line

[Vídeo da apresentação no GitHub (MP4, 24 minutos)](https://raw.githubusercontent.com/christianocarrilho/atv-final-kubernetes/main/apresentacao.mp4)

## Resumo

Uma equipe que administra Kubernetes precisa decidir quais controles adotar, como verificar sua instalação e quando intervir durante a operação. Este trabalho propõe boas práticas para um cluster gerenciado em nuvem pública. As recomendações partem das aulas da Unidade II, da documentação técnica e da bibliografia da disciplina. A análise segue as três fases indicadas na atividade, do desenho do ambiente à instalação e à manutenção. Cada fase abrange rede, armazenamento, disponibilidade, gestão de permissões, facilidade de implantação e manutenibilidade. A seleção prioriza riscos comuns a diferentes aplicações. Para cada tema, apresenta-se um conceito breve, uma decisão justificada pelo risco que ela reduz e um exemplo de aplicação. O exemplo hipotético da triagem de petições jurídicas ilustra como verificar as decisões de desenho durante a instalação e reavaliá-las na manutenção. A análise evidencia que a recuperação de uma réplica, por si só, é insuficiente para demonstrar a continuidade do serviço. O estudo é teórico e propõe testes para validação futura.

Palavras-chave: Kubernetes; orquestração de contêineres; nuvem pública; segurança; disponibilidade.

## Abstract

Teams operating Kubernetes must decide which controls to adopt, how to verify their installation and when to intervene during operation. This paper proposes good practices for a managed Kubernetes cluster in a public cloud. The recommendations draw on lectures from the second course unit, technical documentation and the course reading list. The analysis follows the three stages specified in the assignment — design, installation and maintenance. Each stage addresses networking, storage, availability, access management, ease of deployment and maintainability. Selection prioritizes risks shared by different workloads. Each topic combines a brief concept, a recommendation justified by the risk it addresses and an example. A hypothetical legal filing service illustrates how teams can verify design decisions during installation and reassess them during maintenance. The analysis highlights that replacing a replica alone cannot demonstrate service continuity. This theoretical study proposes tests for future validation.

Keywords: Kubernetes; container orchestration; public cloud; security; availability.

# 1 Introdução

## 1.1 Objetivo e método

A distribuição de contêineres entre servidores exige coordenar a comunicação, o uso dos recursos e a recuperação de falhas. O Kubernetes automatiza parte desse trabalho (1, 2, 3), mas a eficácia de seus mecanismos depende das decisões de arquitetura e configuração. Por exemplo, uma aplicação com três réplicas pode ficar indisponível se todas estiverem concentradas no mesmo nó. Da mesma forma, a existência de uma cópia de segurança não garante a recuperação dos dados no prazo necessário.

Este trabalho propõe boas práticas de Kubernetes em nuvem pública gerenciada. As aulas de Fernando Augusto Medeiros Silva sobre orquestração, arquitetura, aplicações, rede, armazenamento, segurança, Helm e escalabilidade fundamentam as escolhas (1, 2, 3, 4, 5, 6, 7, 8). A documentação técnica e a bibliografia da disciplina complementam essa base.

O estudo é teórico. As três fases definidas no enunciado orientam a organização das recomendações. No Dia 0, a equipe define requisitos e escolhe controles. No Dia 1, instala os componentes e verifica se atendem aos requisitos. No Dia 2, reavalia as escolhas diante de falhas ou mudanças de carga.

A seleção prioriza riscos comuns a diferentes aplicações, como indisponibilidade, exposição indevida, perda de dados e esgotamento de recursos. Para cada tema, apresenta-se o conceito, justifica-se a escolha e ilustra-se sua aplicação. O cenário a seguir permite acompanhar as decisões nas três fases, sem restringir a proposta ao setor jurídico.

## 1.2 Contextualização do cenário ilustrativo

A atuação do autor na Procuradoria-Geral do Estado de Mato Grosso do Sul (PGE/MS), onde se discute a possibilidade de desenvolver uma solução para petições, motivou a escolha do exemplo. A triagem descrita na Figura 1 é hipotética e não representa uma decisão da instituição.

Uma interface de programação de aplicações (API) recebe a petição em PDF, armazena o original e registra o protocolo no banco de dados. Só então a API publica na fila uma referência ao arquivo. O serviço de reconhecimento óptico de caracteres (OCR) usa essa referência para obter o PDF e extrair o texto. Um modelo de inteligência artificial sugere uma categoria para revisão humana.

Figura 1 – Registro do protocolo, consulta e processamento assíncrono

![A API armazena o PDF, registra o protocolo e envia à fila uma referência ao arquivo. A consulta lê o banco sem passar pelo OCR.](figuras/fluxo.png)

Fonte: elaboração própria.

Como mostra a Figura 1, a API consulta o protocolo diretamente no banco, sem aguardar o OCR ou a classificação. Resta avaliar se essa consulta continua disponível quando o processamento dos documentos disputa CPU ou memória com a API.

# 2 Fundamentos e escopo

## 2.1 Responsabilidades em nuvem pública gerenciada

Silva (1, 2) discute a coordenação de contêineres entre servidores. Para uma equipe pequena com carga variável, a nuvem pública permite ajustar a capacidade à demanda (9). Antes da contratação, a instituição deve avaliar os locais de tratamento, a retenção de dados e o contrato. O estudo pressupõe autorização para os serviços e a região escolhidos.

Ao contratar um serviço gerenciado de Kubernetes, a organização delega a operação do plano de controle ao provedor conforme o contrato (10). A equipe ganha tempo para cuidar das aplicações, mas precisa acompanhar custos de armazenamento e transferência. Convém registrar quais classes de disco, identidades e integrações dependem do provedor e estimar o esforço para substituí-las em uma migração.

Rosso et al. (11) situam o Kubernetes na construção de uma plataforma de aplicações. Nessa divisão de responsabilidades, a organização deve acordar quem atualiza os nós e mantém as cópias, controlar acessos e testar a recuperação. Se os autos exigirem tratamento local, cabe avaliar um ambiente híbrido que preserve na instituição também o OCR e o texto extraído.

## 2.2 Estado desejado e recuperação

A imagem reúne os elementos necessários para executar uma aplicação. O contêiner é uma instância dessa imagem (12). No Kubernetes, o pod reúne um ou mais contêineres e constitui a unidade de agendamento (3). Um Deployment coordena atualizações por meio de ReplicaSets, que procuram manter a quantidade desejada de pods (4, 13).

Se uma réplica desaparece, o controlador solicita sua reposição. O scheduler escolhe um nó elegível e o kubelet coordena a execução local (3, 14). O novo pod só pode retomar uma tarefa se o estado necessário estiver preservado. Esse limite explica por que disponibilidade e armazenamento precisam de decisões próprias.

Para avaliar a recuperação, a equipe deve responder a três perguntas. A imagem aprovada está em execução? Há réplicas suficientes prontas? A operação de negócio voltou a funcionar? A última pergunta exige um teste que atravesse as dependências da aplicação.

## 2.3 Permissões e segurança dos pods

Na aula Security, Silva (6, slides 49–50) apresenta três perfis de segurança. Os Pod Security Standards definem as regras. O Pod Security Admission (PSA) verifica a configuração dos pods conforme o perfil e o modo definidos no namespace (15, 16). O Quadro 1 compara os perfis para cargas Linux.

Quadro 1 – Perfis de segurança do Kubernetes

| Perfil | Restrições | Critério de escolha |
| --- | --- | --- |
| Privileged | O perfil não impõe restrições à configuração do pod. | Reservar para componentes de infraestrutura que comprovadamente exigem acesso elevado. |
| Baseline | Bloqueia contêineres privilegiados e volumes hostPath, mas admite processos com identificador de usuário (UID) 0. | Oferece proteção básica quando a carga ainda não atende ao perfil mais restritivo. |
| Restricted | Inclui as regras de Baseline, exige execução sem root e bloqueia a elevação de privilégios. | Adotar para aplicações compatíveis que dispensam permissões administrativas. |

Fonte: elaboração própria com base em Silva (6, slides 49–50) e nos Pod Security Standards (15).

Silva (6, slides 49–50) apresenta Baseline como opção para aplicações comuns. No exemplo jurídico, ler o PDF e gravar arquivos temporários em diretório próprio dispensa privilégios administrativos. Recomenda-se Restricted porque, se um documento malicioso explorar uma falha no OCR, o processo terá menos privilégios. A equipe deve testar a compatibilidade da imagem e as permissões dos diretórios antes de ativar o bloqueio (15, 16).

O modo warn avisa o solicitante e audit acrescenta informações ao evento de auditoria. O modo enforce rejeita a criação de pods incompatíveis. Avisos e auditoria ajudam a identificar o que corrigir antes de ativar o bloqueio (16).

O controle de acesso baseado em funções (RBAC) responde a outra pergunta. Ele define quais operações uma identidade pode solicitar à API do Kubernetes. A aplicação, por sua vez, decide quais documentos o usuário pode consultar (6, 17).

# 3 Dia 0 – Desenho

## 3.1 Rede

Conceito. Um Service do tipo ClusterIP fornece um destino interno estável (4, 5, 18). NetworkPolicy controla conexões (19). O Gateway encaminha tráfego às rotas publicadas (20).

Boa prática. Para permitir a expansão do cluster, dimensionar as redes de nós, pods e serviços conforme o modelo do provedor e evitar sobreposições entre redes interligadas (5). Publicar apenas as rotas necessárias e exigir suporte a NetworkPolicy para bloquear o tráfego por padrão e liberar dependências como DNS (6, 19). Proteger com TLS (Transport Layer Security) os dois trechos da comunicação, até o Gateway e dele à aplicação, além do envio de logs e backups (21, 22). Restringir a API administrativa a origens autorizadas, de preferência por rede privada (6, 23).

Exemplo. Liberar o acesso do OCR à fila e ao repositório de objetos. Bloquear sua conexão direta com o banco de protocolos.

## 3.2 Armazenamento

Conceito. O emptyDir acompanha o pod. Um PersistentVolumeClaim (PVC) solicita um volume persistente segundo uma StorageClass (5, 24, 25).

Boa prática. Limitar o tamanho de emptyDir. Para discos, escolher capacidade e acesso conforme o driver. ReadWriteOnce admite escrita em um nó, inclusive por vários pods. ReadWriteMany admite vários nós. Usar Retain se a exclusão do PVC exigir recuperação manual do volume e Delete quando for aceitável remover o armazenamento associado (5, 25, 26). Verificar criptografia de discos, temporários, objetos e cópias (27).

Exemplo. O PDF original fica em um repositório privado de objetos. As imagens intermediárias do OCR podem ser recriadas em emptyDir.

## 3.3 Disponibilidade

Conceito. A disponibilidade depende de manter capacidade para atender mesmo quando uma zona falha ou outra carga disputa recursos. O agendador usa as solicitações de CPU e memória (requests) para decidir onde alocar os pods (10, 28, 29).

Boa prática. Separar a API e o OCR em Deployments permite dimensioná-los de forma independente. Distribuir as réplicas entre zonas com topologySpreadConstraints (4, 28) e testar as solicitações e os limites de CPU, memória e armazenamento efêmero sob carga (29). Se for necessário isolar cargas, avaliar grupos de nós dedicados com afinidade, taints e tolerations (6). As réplicas ajudam a tolerar falhas de infraestrutura, mas uma exclusão pode afetar todas as cópias ativas. Para recuperar os dados, manter backups cifrados e isolados, inclusive offline, e proteger as chaves (30, 31).

Exemplo. Distribuir três réplicas da API por três zonas e prever que duas sustentem as consultas. Adotar como metas a perda de, no máximo, 15 minutos de registros (RPO) e a retomada do serviço em até 60 minutos (RTO).

## 3.4 Gestão de permissões

Conceito. Namespaces delimitam a administração de recursos, mas não isolam o tráfego de rede (4, 6).

Boa prática. Organizar namespaces por responsabilidade e integrar as identidades corporativas. Atribuir uma ServiceAccount a cada componente e limitar, com RBAC, as ações de grupos e contas de serviço (6, 17). Desativar a montagem automática do token da API quando dispensável (32). Aplicar o perfil Restricted pelo PSA aos pods Linux compatíveis (15, 16). No serviço de gestão de chaves (KMS), separar as funções de administração e uso e reservar a decifragem dos backups à identidade de recuperação (31).

Exemplo. Se um PDF malicioso comprometer o OCR, o processo opera sem root. Sua conta dispensa o token da API do Kubernetes (32) e sua identidade na nuvem não permite decifrar backups.

## 3.5 Facilidade de implantação

Conceito. A infraestrutura como código descreve recursos em arquivos versionáveis (33). O Helm reúne modelos de manifestos e valores configuráveis em um pacote chamado chart (7, 34).

Boa prática. Padronizar o chart Helm e variar os valores por ambiente. Usar ConfigMap para configuração não sensível e referenciar segredos fora do Git, pois base64 é reversível (4, 7, 35). Restringir a publicação no registro de imagens, verificar procedência e vulnerabilidades e fixar a versão aprovada pelo digest. O digest identifica o conteúdo, mas não comprova sua segurança (6, 23).

Exemplo. Homologação e produção usam a mesma imagem da API. O endereço do banco muda por ambiente e a senha fica fora do chart.

## 3.6 Manutenibilidade

Conceito. Uma fila pode crescer por lentidão do OCR ou porque faltam pods prontos para consumir as tarefas. Métricas, eventos e logs ajudam a distinguir as causas (1, 2, 36).

Boa prática. Padronizar os rótulos de equipe, aplicação e versão para encaminhar alertas aos responsáveis. Monitorar nós, CPU, memória, reinícios e réplicas prontas (4, 36). Remover dados sensíveis antes da coleta, usar TLS, cifrar logs e cópias, restringir a leitura e definir prazos de retenção, em apoio ao art. 46 da LGPD (22, 37). Para prevenir a disputa excessiva por recursos em clusters compartilhados, limitar o consumo agregado por namespace com ResourceQuota e definir valores padrão e limites individuais com LimitRange. Reservar margem para atualizações (4, 38, 39).

Exemplo. Se a fila cresce, verificar se há pods pendentes por falta de CPU antes de atribuir o atraso ao OCR.

# 4 Dia 1 – Instalação

Em um serviço gerenciado, a equipe solicita o cluster, configura os grupos de nós sob sua responsabilidade e integra rede, armazenamento e monitoramento. Antes de liberar tráfego, aplica as políticas de acesso, publica as cargas e testa as decisões do desenho. O contrato define quais etapas o provedor executa (10).

## 4.1 Rede

Conceito. O plugin de rede implementa a conectividade e, quando oferece suporte, aplica as regras de NetworkPolicy (5, 19).

Boa prática. Confirmar capacidade de endereçamento e restrições de acesso à API administrativa. Conferir DNS, rotas e NetworkPolicies com origens autorizadas e bloqueadas (5, 6, 19, 20, 23). Validar nome, cadeia de confiança e validade dos certificados. Conferir suporte à BackendTLSPolicy e testar a recusa de certificado interno com nome incorreto. O HTTPS externo comprova apenas o primeiro trecho. Conferir também os canais de logs e backups (21, 22).

Exemplo. Uma chamada pelo Gateway alcança a API. Um pod de teste sem o rótulo autorizado não consegue se conectar diretamente a ela.

## 4.2 Armazenamento

Conceito. No provisionamento dinâmico, o provisionador cria um volume para atender a um PVC conforme a classe selecionada (5, 25, 26).

Boa prática. Se houver disco persistente, validar o driver da interface de armazenamento (CSI) e a StorageClass. O estado Bound comprova apenas o vínculo do PVC (25, 26). Gravar um arquivo sintético e comparar o conteúdo após montar o mesmo PVC em outro pod. Excluir um PVC descartável em homologação e conferir se o destino do volume corresponde à política definida. Confirmar a criptografia com o provedor (27). Restaurar uma cópia isolada e conferir os vínculos entre protocolos e objetos (30).

Exemplo. Substituir o pod do OCR. O novo emptyDir deve começar vazio. Recuperar o original no repositório externo testa um caminho distinto da persistência do volume (24).

## 4.3 Disponibilidade

Conceito. As sondas permitem distinguir uma aplicação em inicialização, uma réplica sem condições de atender e um processo travado (5, 40).

Boa prática. Configurar startupProbe para permitir a inicialização, readinessProbe para retirar réplicas sem condições de atender e livenessProbe para travamentos locais (40). Evitar que a prontidão da consulta dependa do OCR. Em homologação, aplicar as solicitações e os limites de recursos do Dia 0 e comparar a latência e os erros da API com o OCR parado e depois sob carga. Observar restrição de CPU, reinícios por memória e espera por conexões (29).

Exemplo. Consultar o mesmo protocolo antes e durante o processamento de um PDF extenso. Se a consulta falhar apenas sob carga, investigar a disputa por recursos. Já no serviço de classificação, a startupProbe evita reinícios prematuros enquanto o modelo de inteligência artificial é carregado.

## 4.4 Gestão de permissões

Conceito. No controle de acesso do Kubernetes, uma Role define ações sobre recursos. Um RoleBinding associa a função a usuários, grupos ou contas de serviço no namespace (6, 17).

Boa prática. Ativar PSA Restricted em modo enforce e testar a recusa de um pod com UID 0. Confirmar que o suporte consulta pods apenas no namespace autorizado, sem ler Secrets nem administrar o cluster (15, 16, 17). Conferir a criptografia de Secrets com o provedor e a ausência do token da API nas cargas que o dispensam (32, 35, 41). Testar no KMS a negativa de decifragem ao OCR e o sucesso para a identidade de recuperação (31).

Exemplo. O OCR grava temporários sem root e recebe uma negativa ao tentar decifrar a cópia do acervo.

## 4.5 Facilidade de implantação

Conceito. Em uma atualização gradual, o Deployment substitui réplicas antigas à medida que as novas ficam disponíveis (4, 42).

Boa prática. Validar os manifestos do chart. Bloquear rotas sem TLS, senhas embutidas e imagens sem origem aprovada ou fora da política de vulnerabilidades (6, 7, 21, 23, 35). Para manter três réplicas disponíveis durante a troca, reservar espaço para uma extra e configurar maxSurge em um e maxUnavailable em zero (42). Confirmar a prontidão e testar a operação completa.

Exemplo. A API atual continua consultando protocolos enquanto a versão nova inicia. Se ela não ficar pronta, a equipe investiga antes de prosseguir. A Figura 2 mostra a primeira substituição.

Figura 2 – Substituição gradual de uma réplica da API

![Três réplicas iniciais, uma em teste e substituição após aprovação.](figuras/rollout.png)

Fonte: elaboração própria a partir de Silva (4, slides 51–59) e da documentação sobre Deployments (42).

## 4.6 Manutenibilidade

Conceito. Métricas mostram tendências, logs descrevem ocorrências e eventos do Kubernetes ajudam a localizar falhas de infraestrutura (1, 36).

Boa prática. Em homologação, testar a recusa de uma solicitação acima da quota (38). Simular falha de contêiner e verificar rótulos, evento, métrica de reinício e entrega do alerta (36). Procurar dados fictícios na saída do pod, no coletor e nas notificações para detectar vazamentos (22).

Exemplo. O alerta identifica o pod do OCR que reiniciou sem revelar o texto do PDF.

# 5 Dia 2 – Manutenção

## 5.1 Rede

Conceito. As permissões de várias NetworkPolicies que selecionam um pod se somam. Uma regra ampla pode manter um caminho aberto mesmo após a remoção de outra (6, 19).

Boa prática. Monitorar endereços IP livres conforme a rede do provedor (5). Revisar rotas do Gateway, Services expostos e todas as políticas aplicáveis aos pods. Remover exceções antigas e repetir testes de acesso e bloqueio. Renovar certificados antes do vencimento e validar a cadeia de confiança nos dois trechos, além do envio de logs e backups (18, 19, 20, 21, 22).

Exemplo. Depois de trocar o repositório de PDFs, o OCR deve alcançar o novo destino sem conservar acesso ao endereço antigo.

## 5.2 Armazenamento

Conceito. O ponto de recuperação indica até onde os dados puderam ser recuperados. O tempo de recuperação mede a duração da interrupção. As metas do Dia 0 permitem avaliar os dois resultados.

Boa prática. Monitorar espaço disponível, revisar volumes sem uso e conferir a retenção antes de excluir dados (25, 26). Se o driver CSI oferecer snapshots, testar a criação de um novo volume a partir de um deles (43). Restaurar também backups cifrados em ambiente isolado, inclusive após rotação de chaves. Verificar arquivos e vínculos com o banco, comparar os resultados com RPO e RTO e descartar as cópias de teste (30, 31).

Exemplo. Para uma cópia das 9h50, falha às 10h e retorno às 11h30, a perda potencial de 10 minutos atende ao RPO de 15. A recuperação levou 90 minutos e excedeu o RTO de 60 em 30 minutos. Cabe identificar a etapa mais demorada e repetir o ensaio.

## 5.3 Disponibilidade

Conceito. O Horizontal Pod Autoscaler (HPA) ajusta o número de réplicas (8, 44). O Vertical Pod Autoscaler (VPA) recomenda ou ajusta recursos por pod (45). O escalador de nós atua sobre a capacidade do cluster (46).

Boa prática. Para o HPA, definir minReplicas pela capacidade mínima e maxReplicas pela capacidade segura. Fornecer a métrica da fila por adaptador externo. Comparar réplicas desejadas e prontas. Se houver pods pendentes, consultar eventos, cotas e limites do escalador de nós. Rever as solicitações de recursos com métricas e recomendações do VPA (8, 29, 44, 45, 46).

Exemplo. Com 40 tarefas e meta de cinco por réplica, o HPA pode solicitar oito réplicas. Se cada pod do OCR solicita duas unidades de CPU e restam 12 nos nós elegíveis, cabem no máximo seis, considerando apenas CPU. Se as duas restantes ficarem pendentes por esse motivo, avaliar a expansão dos nós sem reduzir a capacidade da API.

## 5.4 Gestão de permissões

Conceito. A auditoria permite relacionar uma identidade às ações que ela solicitou na API do Kubernetes (6, 47).

Boa prática. Revisar Roles e RoleBindings, revogar vínculos desnecessários e reavaliar exceções ao PSA. Conferir com o provedor o acesso à auditoria da API. Nos registros da nuvem, verificar leituras de backups e uso de chaves. Após a rotação, preservar a capacidade de decifrar cópias válidas. Isolar cargas suspeitas e preservar evidências (16, 17, 22, 31, 47).

Exemplo. Se um PDF provocar falhas suspeitas no OCR, suspender as tentativas desse arquivo e conferir os objetos que a conta acessou.

## 5.5 Facilidade de implantação

Conceito. No GitOps, o agente compara continuamente o ambiente com o estado declarado no Git e tenta corrigir diferenças (48). Assim, uma alteração manual no cluster pode ser desfeita na próxima reconciliação.

Boa prática. Reavaliar imagens e dependências implantadas. Diante de vulnerabilidades relevantes, reconstruir e testar a imagem corrigida (6, 23). Registrar a nova versão ou reversão no Git, acompanhar a reconciliação e confirmar a imagem em execução (42, 48). Conferir recursos externos ao agente, TLS, credenciais e compatibilidade com os dados já gravados (21, 35).

Exemplo. Após reverter o classificador, localizar as sugestões da versão defeituosa e encaminhá-las à revisão humana.

## 5.6 Manutenibilidade

Conceito. Um PodDisruptionBudget (PDB) limita remoções voluntárias pela API de despejo. A proteção não cobre a perda inesperada de um nó (49).

Boa prática. Antes de atualizar o Kubernetes, comparar o consumo observado com as quotas e verificar se os demais nós comportam os pods a realocar (29, 38). Conferir versões, APIs e compatibilidade dos componentes de rede e armazenamento (50, 51). Ensaiar a mudança em homologação e acordar com o provedor quem atualiza os nós. Drenar um nó por vez. Se a latência ou a taxa de erros superar a meta, pausar a operação e seguir o plano de recuperação.

Exemplo. Manter duas das três réplicas da API disponíveis e aguardar a terceira voltar antes da próxima drenagem. Confirmar a consulta do protocolo, a coleta de logs sem dados sigilosos e o descarte conforme a retenção (22).

# 6 Síntese das boas práticas

O Quadro 2 reúne as decisões por tema. Cada linha relaciona uma decisão de desenho ao teste que a verifica na instalação e à rotina que a equipe deve manter durante a operação.

Quadro 2 – Boas práticas de Kubernetes no desenho, na instalação e na manutenção

| Tema | Dia 0 – Desenho | Dia 1 – Instalação | Dia 2 – Manutenção |
| --- | --- | --- | --- |
| Rede | Endereçamento e acesso | Testar rotas e bloqueios | Rever IPs, políticas e TLS |
| Armazenamento | Acesso e retenção | Testar PVC e descarte | Restaurar volumes |
| Disponibilidade | Zonas e recursos | Testar sondas e carga | Rever HPA e capacidade |
| Gestão de permissões | Namespaces e RBAC | Testar RBAC e PSA | Auditar e revogar acessos |
| Facilidade de implantação | Helm e imagens | Validar imagem e atualização | Corrigir ou reverter via Git |
| Manutenibilidade | Métricas e quotas | Testar alertas e quotas | Rever capacidade e atualizar nós com PDB |

Fonte: elaboração própria com base nas aulas da Unidade II (1, 2, 3, 4, 5, 6, 7, 8) e nas recomendações das seções 3 a 5.

## 6.1 Como usar o quadro em uma revisão

Na linha de disponibilidade, a equipe define a capacidade da API e do OCR, testa as duas cargas em conjunto e revisa o dimensionamento com as medições. Na linha de permissões, a escolha de Restricted exige evidências diferentes. Na instalação, a equipe deve demonstrar que o PSA rejeita o pod com UID 0. Em operação, verifica se há exceções vencidas.

# 7 Considerações finais

As dezoito recomendações relacionam cada escolha de desenho a um teste de instalação e a uma rotina de manutenção. A restrição de privilégios ilustra essa continuidade. Depois de verificar que o cluster rejeita pods incompatíveis com o perfil escolhido, a equipe precisa reavaliar as exceções concedidas. O mesmo método se aplica a outras cargas, ainda que o grau de isolamento, as quotas e o tipo de volume variem conforme os requisitos e os serviços contratados.

No exemplo jurídico, a consulta pode continuar com o OCR indisponível porque a API lê o protocolo já registrado no banco. Para que essa decisão funcione na prática, a API e o banco precisam permanecer disponíveis. No Kubernetes, Deployments separados permitem dimensionar cada carga. A distribuição das réplicas por zonas e a reserva de recursos reduzem o risco de interrupção. A sonda de prontidão da API também deve refletir a capacidade de atender à consulta sem depender do OCR.

## 7.1 Limites e validação futura

As metas, a capacidade das zonas e o dimensionamento de CPU são hipóteses didáticas. A viabilidade da adoção em uma organização depende da carga real, dos requisitos de sigilo e da autorização para processar os dados nos serviços e na região escolhidos.

A validação proposta começa com uma consulta de referência. Em seguida, repete-se a consulta em dois cenários, primeiro com o OCR interrompido e depois sob carga intensa de documentos sintéticos. Em ambos, a API deve devolver o protocolo correto, com estado coerente e dentro do tempo definido antes do teste. Uma falha apenas sob carga orienta a investigação para os recursos compartilhados. Ensaios de perda de zona, recusa de privilégios e restauração de cópias cifradas complementam a avaliação.

# Referências

1. SILVA, Fernando Augusto Medeiros. Introdução a Orquestração. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Intoducao a orquestracao-2.pptx. Slides 3–13.

2. SILVA, Fernando Augusto Medeiros. Introdução ao Kubernetes. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Introdução ao Kubernetes.pptx. Slides 5–6 e 9–16.

3. SILVA, Fernando Augusto Medeiros. Arquitetura Interna. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Arquitetura Kubernetes.pptx. Slides 3–18.

4. SILVA, Fernando Augusto Medeiros. Kubernetes API Objects. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Gerenciamento de aplicações.pptx. Slides 6–12, 24, 33–60, 71–92 e 98–99.

5. SILVA, Fernando Augusto Medeiros. Storage. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Network E Storage-2.pptx. Volumes (slides 2–29), redes e serviços (31–48), sondas (51–72) e entrada de tráfego (73–95).

6. SILVA, Fernando Augusto Medeiros. Security. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo segurança-2.pptx. Slides 13–28, 34–42 e 45–54, especialmente 49–50.

7. SILVA, Fernando Augusto Medeiros. Gerenciando o Ciclo de Vida. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Helm-2.pptx. Slides 3–16.

8. SILVA, Fernando Augusto Medeiros. AutoScale. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo AutoScale-1.pptx. Slides 2–17.

9. MELL, Peter; GRANCE, Timothy. The NIST Definition of Cloud Computing. NIST SP 800-145, 2011. Disponível em: https://csrc.nist.gov/pubs/sp/800/145/final. Acesso em: 20 dez. 2026.

10. KUBERNETES. Production environment. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/setup/production-environment/. Acesso em: 20 dez. 2026.

11. ROSSO, Josh et al. Production Kubernetes: building successful application platforms. Sebastopol: O’Reilly Media, 2021. Cap. 1, A Path to Production. Prévia da edição digital. Disponível em: https://www.oreilly.com/library/view/production-kubernetes/9781492092292/ch01.html. Acesso em: 20 dez. 2026.

12. POULTON, Nigel. Docker Deep Dive. [S. l.]: Packt Publishing, 2020. Cap. 7, Containers. Prévia da edição digital. Disponível em: https://www.oreilly.com/library/view/docker-deep-dive/9781800565135/chap09.xhtml. Acesso em: 20 dez. 2026.

13. BURNS, Brendan et al. Kubernetes: up and running. 3. ed. Sebastopol: O’Reilly Media, 2022. Cap. 9, ReplicaSets. Prévia da edição digital. Disponível em: https://www.oreilly.com/library/view/kubernetes-up-and/9781098110192/ch09.html. Acesso em: 20 dez. 2026.

14. KUBERNETES. Controllers. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/architecture/controller/. Acesso em: 20 dez. 2026.

15. KUBERNETES. Pod Security Standards. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/security/pod-security-standards/. Acesso em: 20 dez. 2026.

16. KUBERNETES. Pod Security Admission. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/security/pod-security-admission/. Acesso em: 20 dez. 2026.

17. KUBERNETES. Role Based Access Control Good Practices. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/security/rbac-good-practices/. Acesso em: 20 dez. 2026.

18. KUBERNETES. Service. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/services-networking/service/. Acesso em: 20 dez. 2026.

19. KUBERNETES. Network Policies. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/services-networking/network-policies/. Acesso em: 20 dez. 2026.

20. KUBERNETES. Gateway API. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/services-networking/gateway/. Acesso em: 20 dez. 2026.

21. KUBERNETES. TLS Configuration. Gateway API. [S. l.], [202-]. Disponível em: https://gateway-api.sigs.k8s.io/guides/tls/. Acesso em: 20 dez. 2026.

22. OWASP FOUNDATION. Logging Cheat Sheet. [S. l.], [202-]. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html. Acesso em: 20 dez. 2026.

23. KUBERNETES. Security Checklist. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/security/security-checklist/. Acesso em: 22 dez. 2026.

24. KUBERNETES. Volumes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/volumes/. Acesso em: 20 dez. 2026.

25. KUBERNETES. Persistent Volumes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/persistent-volumes/. Acesso em: 20 dez. 2026.

26. KUBERNETES. Storage Classes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/storage-classes/. Acesso em: 20 dez. 2026.

27. OWASP FOUNDATION. Cryptographic Storage Cheat Sheet. [S. l.], [202-]. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html. Acesso em: 20 dez. 2026.

28. KUBERNETES. Pod Topology Spread Constraints. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/. Acesso em: 20 dez. 2026.

29. KUBERNETES. Resource Management for Pods and Containers. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/. Acesso em: 20 dez. 2026.

30. CISA et al. #StopRansomware Guide. [S. l.], 2023. Disponível em: https://www.cisa.gov/sites/default/files/2023-10/StopRansomware-Guide-508C-v3_1.pdf. Acesso em: 20 dez. 2026.

31. OWASP FOUNDATION. Key Management Cheat Sheet. [S. l.], [202-]. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html. Acesso em: 20 dez. 2026.

32. KUBERNETES. Service Accounts. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/security/service-accounts/. Acesso em: 22 dez. 2026.

33. HASHICORP. What is Terraform? Documentação de infraestrutura como código. Disponível em: https://developer.hashicorp.com/terraform/intro. Acesso em: 20 dez. 2026.

34. HELM. Charts. [S. l.]: Helm, [202-]. Disponível em: https://helm.sh/docs/topics/charts/. Acesso em: 20 dez. 2026.

35. KUBERNETES. Good practices for Kubernetes Secrets. [S. l.], [202-]. Disponível em: https://kubernetes.io/docs/concepts/security/secrets-good-practices/. Acesso em: 20 dez. 2026.

36. KUBERNETES. Observability. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/cluster-administration/observability/. Acesso em: 20 dez. 2026.

37. BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais. Texto compilado, arts. 5º–7º, 11, 15–16, 33 e 46. Disponível em: https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm. Acesso em: 20 dez. 2026.

38. KUBERNETES. Resource Quotas. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/policy/resource-quotas/. Acesso em: 22 dez. 2026.

39. KUBERNETES. Limit Ranges. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/policy/limit-range/. Acesso em: 22 dez. 2026.

40. KUBERNETES. Liveness, Readiness, and Startup Probes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/. Acesso em: 20 dez. 2026.

41. KUBERNETES. Secrets. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/configuration/secret/. Acesso em: 20 dez. 2026.

42. KUBERNETES. Deployments. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/. Acesso em: 20 dez. 2026.

43. KUBERNETES. Volume Snapshots. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/volume-snapshots/. Acesso em: 20 dez. 2026.

44. KUBERNETES. Horizontal Pod Autoscaling. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/. Acesso em: 20 dez. 2026.

45. KUBERNETES. Vertical Pod Autoscaling. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/. Acesso em: 20 dez. 2026.

46. KUBERNETES. Node Autoscaling. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/. Acesso em: 20 dez. 2026.

47. KUBERNETES. Securing a Cluster. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/. Acesso em: 20 dez. 2026.

48. OPENGITOPS. GitOps Principles. Princípios de declaração, versionamento e reconciliação. Disponível em: https://opengitops.dev/. Acesso em: 20 dez. 2026.

49. KUBERNETES. Disruptions. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/. Acesso em: 20 dez. 2026.

50. KUBERNETES. Upgrade A Cluster. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/tasks/administer-cluster/cluster-upgrade/. Acesso em: 21 dez. 2026.

51. KUBERNETES. Version Skew Policy. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/setup/release/version-skew-policy/. Acesso em: 21 dez. 2026.
