# Boas práticas de Kubernetes
## Desenho, instalação e manutenção em nuvem pública gerenciada
Autor: Christiano Henrique Carrilho Lopes da Silva
Modalidade: Ensino on-line
Vídeo: [Link da gravação]
## Resumo
Uma equipe que administra Kubernetes precisa decidir quais controles adotar, como verificar sua instalação e quando intervir durante a operação. Este trabalho propõe boas práticas para um cluster gerenciado em nuvem pública. As recomendações partem das aulas da Unidade II, da documentação técnica e da bibliografia da disciplina. A análise segue as três fases indicadas na atividade, do desenho do ambiente à instalação e à manutenção. Cada fase abrange rede, armazenamento, disponibilidade, gestão de permissões, facilidade de implantação e manutenibilidade. Para cada tema, apresenta-se um conceito breve, uma decisão justificada pelo risco que ela reduz e um exemplo de aplicação. Um sistema hipotético de triagem de petições permite observar como verificar na instalação e na manutenção uma decisão tomada no desenho. As dezoito recomendações articulam decisões de arquitetura, testes de instalação e rotinas de manutenção. A análise evidencia que a recuperação de uma réplica, por si só, é insuficiente para demonstrar a continuidade do serviço. Os testes constituem critérios para validação futura em ambiente experimental.
Palavras-chave: Kubernetes; orquestração de contêineres; nuvem pública; segurança; disponibilidade.
## Abstract
Teams operating Kubernetes must decide which controls to adopt, how to verify their installation and when to intervene during operation. This paper proposes good practices for a managed Kubernetes cluster in a public cloud. The recommendations draw on lectures from the second course unit, technical documentation and the course reading list. The analysis follows the three stages specified in the assignment — design, installation and maintenance. Each stage addresses networking, storage, availability, access management, ease of deployment and maintainability. Each topic combines a brief concept, a recommendation justified by the risk it addresses and an example. A hypothetical legal filing service illustrates how teams can verify a design decision during installation and maintenance. The eighteen recommendations link architectural decisions to installation tests and maintenance routines. The analysis highlights that replacing a replica alone cannot demonstrate service continuity. The proposed tests provide criteria for future validation in an experimental environment.
Keywords: Kubernetes; container orchestration; public cloud; security; availability.
# 1 Introdução
## 1.1 Objetivo e método
A distribuição de contêineres entre servidores exige coordenar a comunicação, o uso dos recursos e a recuperação de falhas. O Kubernetes automatiza parte desse trabalho (1, 2, 3), mas a eficácia de seus mecanismos depende das decisões de arquitetura e configuração. Por exemplo, uma aplicação com três réplicas pode ficar indisponível se todas estiverem concentradas no mesmo nó. Da mesma forma, a existência de uma cópia de segurança não garante a recuperação dos dados no prazo necessário.
Este trabalho propõe boas práticas de Kubernetes em nuvem pública gerenciada. As aulas de Fernando Augusto Medeiros Silva sobre orquestração, arquitetura, aplicações, rede, armazenamento, segurança, Helm e escalabilidade fundamentam as escolhas (1, 2, 3, 4, 5, 6, 7, 8). A documentação técnica e a bibliografia da disciplina complementam essa base.
O estudo é teórico. As três fases definidas no enunciado orientam a organização das recomendações. No Dia 0, a equipe define requisitos e escolhe controles. No Dia 1, instala os componentes e verifica se atendem aos requisitos. No Dia 2, reavalia as escolhas diante de falhas ou mudanças de carga.
Para cada assunto, a análise apresenta o conceito, identifica o problema e justifica uma prática. Exemplos de um mesmo serviço permitem acompanhar cada decisão nas três fases.
## 1.2 Contextualização do cenário ilustrativo
A atuação do autor na Procuradoria-Geral do Estado de Mato Grosso do Sul (PGE/MS), onde se discute a possibilidade de desenvolver uma solução para petições, motivou a escolha do exemplo. A triagem descrita na Figura 1 é hipotética e não representa uma decisão da instituição.
Uma interface de programação de aplicações (API) recebe a petição em PDF, guarda o original e registra o protocolo. Uma fila permite processar o arquivo depois do recebimento. O serviço de reconhecimento óptico de caracteres (OCR) extrai o texto e um modelo de inteligência artificial sugere uma categoria para revisão humana.
Figura 1 – Registro da petição e processamento assíncrono
@fluxo A API registra o protocolo e armazena o PDF. A fila encaminha a referência para OCR e classificação. A consulta lê o banco sem aguardar o processamento.
Fonte: elaboração própria.
O protocolo pode ser consultado enquanto o OCR trabalha. Essa separação permite analisar como manter a consulta disponível durante picos de processamento e proteger o conteúdo da petição em cada etapa.
# 2 Fundamentos e escopo
## 2.1 Responsabilidades em nuvem pública gerenciada
Nas aulas introdutórias, Silva (1, 2) mostra como a coordenação de contêineres em vários servidores exige decisões sobre localização, rede e recuperação. Na nuvem pública, a oferta de recursos sob demanda permite ajustar a capacidade ao uso (9). A proposta pressupõe uma equipe pequena, carga variável e autorização institucional para usar os serviços e a região selecionados.
Ao contratar um serviço gerenciado de Kubernetes, a organização delega ao provedor a operação do plano de controle conforme o contrato (10). O Kubernetes é um software de código aberto. O serviço contratado inclui a operação de componentes que coordenam o cluster. Para a equipe considerada, essa divisão reduz o trabalho de manter a infraestrutura. Se os autos precisassem permanecer na instituição, caberia avaliar um modelo híbrido com OCR e texto extraído no ambiente local.
Rosso et al. (11) discutem a construção de uma plataforma a partir do Kubernetes. Nesse contexto, a equipe deve definir com o provedor quem atualiza os nós e mantém os backups. Cabe à organização controlar acessos, acompanhar as aplicações e testar a recuperação. A autorização para uso da nuvem pressupõe examinar contrato, locais de tratamento e retenção dos dados.
## 2.2 Estado desejado e recuperação
A imagem reúne os elementos necessários para executar uma aplicação. O contêiner é uma instância dessa imagem (12). No Kubernetes, o pod reúne um ou mais contêineres e constitui a unidade de agendamento (3). Um Deployment coordena atualizações por meio de ReplicaSets, que procuram manter a quantidade desejada de pods (4, 13).
Se uma réplica desaparece, o controlador solicita sua reposição. O scheduler escolhe um nó elegível e o kubelet coordena a execução local (3, 14). O novo pod só pode retomar uma tarefa se o estado necessário estiver preservado. Esse limite explica por que disponibilidade e armazenamento precisam de decisões próprias.
A equipe deve distinguir três evidências ao verificar uma recuperação. A imagem aprovada está em execução? Há réplicas suficientes prontas? A operação de negócio voltou a funcionar? A última pergunta exige um teste que atravesse as dependências da aplicação.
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
Conceito. Um Service oferece um destino estável para um conjunto de pods (4, 5, 18). Uma NetworkPolicy restringe as conexões permitidas (19). O Gateway recebe conexões externas e as encaminha pelas rotas configuradas (20).
Boa prática. Mapear os fluxos e usar um componente de rede compatível com NetworkPolicy para bloquear por padrão e liberar apenas dependências necessárias (6, 19). Como o controle de tráfego não cifra mensagens, exigir Transport Layer Security (TLS) do cliente ao Gateway e do Gateway à API, validando o destino (21). Proteger também o envio de logs e backups (22).
Exemplo. O Gateway valida o certificado da API antes de encaminhar a petição.
## 3.2 Armazenamento
Conceito. Um volume emptyDir acompanha a vida do pod. Um PersistentVolumeClaim (PVC) solicita armazenamento persistente, que pode ser provisionado conforme uma StorageClass (5, 23, 24).
Boa prática. Separar dados recriáveis de registros que precisam sobreviver à perda do pod. Para discos persistentes, escolher capacidade, modo de acesso e política de retenção após a exclusão do PVC (24, 25). Exigir criptografia em repouso nos volumes, no repositório de objetos e nas cópias (26). Verificar também onde o nó grava temporários, pois imagens intermediárias podem revelar o conteúdo do documento.
Exemplo. O PDF original fica em um repositório privado de objetos. As imagens intermediárias do OCR podem ser recriadas em emptyDir.
## 3.3 Disponibilidade
Conceito. A disponibilidade envolve manter o serviço durante uma falha e recuperá-lo quando a interrupção for inevitável. Uma zona reúne recursos que podem falhar juntos (10, 27).
Boa prática. Distribuir réplicas entre zonas e reservar capacidade nas demais. Como a replicação pode propagar uma exclusão indevida, manter cópias cifradas e isoladas, inclusive uma versão offline (28). Prever a recuperação das chaves (29). Definir o intervalo máximo de perda de dados (RPO) e o prazo de retorno (RTO). Neste exemplo, adotam-se metas hipotéticas de 15 e 60 minutos, respectivamente.
Exemplo. Três réplicas da API ocupam três zonas. Se uma zona falhar, as duas restantes devem atender consultas, mesmo que a classificação atrase.
## 3.4 Gestão de permissões
Conceito. O menor privilégio limita cada identidade e cada processo às ações indispensáveis para sua função (6, 17).
Boa prática. Separar contas por componente. O RBAC limita ações na API do Kubernetes (17). O PSA com Restricted restringe os privilégios dos pods Linux compatíveis (15, 16). No serviço de gestão de chaves (KMS), separar administração e uso das chaves, reservando à identidade de recuperação a autorização para decifrar backups (29). Assim, comprometer o OCR não dá acesso às cópias.
Exemplo. Um PDF malicioso pode explorar uma falha no OCR. O processo dispensa root e precisa de acesso limitado aos arquivos que vai ler.
## 3.5 Facilidade de implantação
Conceito. A infraestrutura como código descreve recursos em arquivos versionáveis (30). O Helm reúne modelos de manifestos e valores configuráveis em um pacote chamado chart (7, 31).
Boa prática. Usar o mesmo chart entre ambientes para reduzir diferenças de configuração. Fixar a imagem pelo digest, identificador calculado sobre seu conteúdo, para promover a versão testada. Validar os requisitos de TLS e armazenamento cifrado. Referenciar segredos sem gravar valores no Git, pois a codificação base64 de um Secret é reversível (32).
Exemplo. Homologação e produção usam a mesma imagem da API. O endereço do banco muda por ambiente e a senha fica fora do chart.
## 3.6 Manutenibilidade
Conceito. Métricas ajudam a localizar atrasos. Os registros de eventos da aplicação, ou logs, permitem investigar as causas (1, 33).
Boa prática. Medir separadamente a espera na fila e a execução do OCR, associar as etapas por identificador e designar quem atende o alerta. Excluir textos, tokens e senhas antes da coleta, inclusive em erros (22). Para atender ao dever de segurança previsto no art. 46 da Lei Geral de Proteção de Dados Pessoais (LGPD) (34), recomenda-se proteger o envio com TLS, cifrar os logs armazenados, restringir a leitura e definir prazos de descarte para registros e cópias.
Exemplo. O painel mostra o atraso do OCR sem registrar o texto da petição.
# 4 Dia 1 – Instalação
## 4.1 Rede
Conceito. O plugin de rede implementa a conectividade e, quando oferece suporte, aplica as regras de NetworkPolicy (5, 19).
Boa prática. Verificar a resolução de nomes (DNS) e aceitação da rota. Testar uma origem autorizada e outra bloqueada. Validar nome, cadeia de confiança e validade do certificado no Gateway. Conferir o suporte do controlador à BackendTLSPolicy, que define como validar o certificado do destino, e testar em homologação a recusa de um certificado interno com nome incorreto. O HTTPS visto pelo usuário comprova apenas o primeiro trecho. Conferir também os canais de logs e backups (6, 19, 20, 21, 22).
Exemplo. Uma chamada pelo Gateway alcança a API. Um pod de teste sem o rótulo autorizado não consegue se conectar diretamente a ela.
## 4.2 Armazenamento
Conceito. No provisionamento dinâmico, o provisionador cria um volume para atender a um PVC conforme a classe selecionada (5, 24, 25).
Boa prática. Quando houver disco persistente, testar o driver da interface de armazenamento (CSI) e a classe escolhida. O estado Bound indica apenas o vínculo do PVC com o volume (24, 25). Gravar um arquivo sintético, substituir o pod e comparar o conteúdo. Conferir a criptografia efetiva no provedor (26). Restaurar uma cópia em ambiente isolado e verificar se os registros do banco ainda apontam para os objetos corretos (28).
Exemplo. Após substituir o pod do OCR, recuperar o PDF pelo identificador do protocolo e recriar as imagens temporárias a partir do original.
## 4.3 Disponibilidade
Conceito. As sondas distinguem inicialização, prontidão para receber tráfego e capacidade do processo de continuar funcionando (5, 35).
Boa prática. Configurar startupProbe para permitir a inicialização. Usar readinessProbe para retirar do tráfego réplicas incapazes de atender. Reservar livenessProbe para travamentos que o reinício local possa resolver (35). Se a vitalidade depender do banco, uma falha externa pode provocar reinícios em massa. Simular a falha e observar quais réplicas continuam disponíveis.
Exemplo. Enquanto o classificador carrega o modelo, a startupProbe evita reinícios prematuros. A readinessProbe só libera o atendimento quando o serviço consegue classificar uma entrada de teste.
## 4.4 Gestão de permissões
Conceito. No controle de acesso do Kubernetes, uma Role define ações sobre recursos. Um RoleBinding associa a função a usuários, grupos ou contas de serviço no namespace (6, 17).
Boa prática. Ativar o PSA em modo enforce com Restricted e testar a rejeição de um pod com UID 0. Confirmar que o suporte consulta pods sem ler Secrets. Verificar a criptografia de Secrets (objetos que armazenam informações confidenciais) em repouso no plano de controle com o provedor. Testar no KMS a negativa de decifragem do backup para o OCR e o sucesso para a identidade de recuperação. São controles distintos do RBAC do cluster (15, 16, 17, 29, 32, 36).
Exemplo. O OCR grava temporários sem root e recebe uma negativa ao tentar decifrar a cópia do acervo.
## 4.5 Facilidade de implantação
Conceito. Em uma atualização gradual, o Deployment substitui réplicas antigas à medida que as novas ficam disponíveis (4, 37).
Boa prática. Gerar os manifestos do chart e bloquear rotas sem TLS e senhas embutidas (7, 21, 32). Para manter três réplicas disponíveis durante a troca, reservar espaço para uma extra e configurar maxSurge em um e maxUnavailable em zero (37). Confirmar a prontidão e testar a operação completa.
Exemplo. A API atual continua consultando protocolos enquanto a versão nova inicia. Se ela não ficar pronta, a equipe investiga antes de prosseguir. A Figura 2 mostra a primeira substituição.
Figura 2 – Substituição gradual de uma réplica da API
@rollout Três réplicas iniciais, uma em teste e substituição após aprovação.
Fonte: elaboração própria a partir de Silva (4, slides 51–59) e da documentação sobre Deployments (37).
## 4.6 Manutenibilidade
Conceito. Métricas mostram tendências, logs descrevem ocorrências e eventos do Kubernetes ajudam a localizar falhas de infraestrutura (1, 33).
Boa prática. Pausar o consumo da fila em homologação e verificar se o alerta chega ao responsável (33). Provocar um erro com um marcador fictício e procurá-lo na saída do pod, no coletor e nas notificações. Um painel filtrado pode ocultar vazamentos nos logs brutos (22).
Exemplo. O alerta identifica a tarefa atrasada sem reproduzir o marcador da petição.
# 5 Dia 2 – Manutenção
## 5.1 Rede
Conceito. As permissões de várias NetworkPolicies que selecionam um pod se somam. Uma regra ampla pode manter um caminho aberto mesmo após a remoção de outra (6, 19).
Boa prática. Ao trocar um destino, rever todas as políticas que selecionam o pod, pois as permissões se somam. Retirar exceções antigas e repetir os testes de acesso e bloqueio. Alertar antes do vencimento dos certificados, renovar e testar a cadeia de confiança em cada trecho. Incluir os agentes de logs e backup para evitar que a troca interrompa a coleta ou a cópia de segurança (18, 19, 21, 22).
Exemplo. Depois de trocar o repositório de PDFs, o OCR deve alcançar o novo destino sem conservar acesso ao endereço antigo.
## 5.2 Armazenamento
Conceito. O ponto de recuperação indica até onde os dados puderam ser recuperados. O tempo de recuperação mede a duração da interrupção. As metas do Dia 0 permitem avaliar os dois resultados.
Boa prática. Revisar criptografia e retenção de discos, objetos e cópias. Restaurar periodicamente backups cifrados em ambiente isolado, inclusive uma versão anterior à rotação da chave. Um snapshot (registro do estado de um volume) disponível pode ser inutilizável sem a chave correta. Conferir integridade dos arquivos e vínculos com o banco, medir perda e tempo de retorno e comparar com RPO e RTO. Descartar as cópias do ensaio ao final (28, 29, 38).
Exemplo. Para uma cópia das 9h50, falha às 10h e retorno às 11h30, a perda potencial de 10 minutos atende ao RPO de 15. A recuperação levou 90 minutos e excedeu o RTO de 60 em 30 minutos. Cabe identificar a etapa mais demorada e repetir o ensaio.
## 5.3 Disponibilidade
Conceito. O HPA ajusta a quantidade de réplicas (8, 39). O VPA orienta ou ajusta os recursos de cada pod (40). O escalador de nós atua sobre a capacidade do cluster (41).
Boa prática. Medir as tarefas pendentes na fila e publicar a contagem por um adaptador de métricas externas. Configurar no HPA uma meta média por réplica (39). Antes de elevar o limite, verificar conexões disponíveis no banco e capacidade dos nós. Usar recomendações do VPA para revisar solicitações de processamento e memória (40, 42).
Exemplo. Com 40 tarefas e meta de cinco por réplica, a demanda sugere oito réplicas. Se o banco reserva 24 conexões ao OCR e cada réplica usa até quatro, limitar o grupo a seis e acompanhar a espera na fila.
## 5.4 Gestão de permissões
Conceito. A auditoria permite relacionar uma identidade às ações que ela solicitou na API do Kubernetes (6, 43).
Boa prática. Revogar vínculos vencidos e revisar o prazo e a justificativa das exceções ao PSA. Auditar leituras de logs, acessos a backups e uso das chaves. Executar a rotação conforme a política e preservar a capacidade de decifrar cópias ainda válidas. Diante de suspeita de comprometimento, isolar o processamento e preservar evidências. Mesmo sem root, o processo pode usar as credenciais disponíveis (16, 17, 22, 29, 43).
Exemplo. Se um PDF provocar falhas suspeitas no OCR, suspender as tentativas desse arquivo e conferir os objetos que a conta acessou.
## 5.5 Facilidade de implantação
Conceito. O GitOps estende o versionamento do Dia 0 à operação. Nesse modelo, um agente busca a configuração declarada em um repositório versionado e reconcilia o ambiente com a revisão aprovada (44).
Boa prática. Comparar a configuração efetiva com a versão aprovada no Git. Investigar desvios de TLS, referências a segredos e classes de disco. Verificar também os recursos no provedor, fora do alcance do controlador GitOps. Ao reverter uma versão, repetir as validações de segurança e manter credenciais vigentes. A imagem anterior pode restaurar o serviço sem corrigir os resultados já gravados (21, 32, 37, 44).
Exemplo. Após reverter o classificador, localizar as sugestões da versão defeituosa e encaminhá-las à revisão humana.
## 5.6 Manutenibilidade
Conceito. Manutenções planejadas exigem preservar o atendimento e a observabilidade. Um PodDisruptionBudget (PDB) limita remoções voluntárias que passam pela API de despejo do Kubernetes (45).
Boa prática. Drenar um nó por vez e aguardar a recomposição das réplicas antes de avançar. Monitorar erros e latência para interromper a manutenção se o serviço se degradar. Após atualizar o coletor, repetir o teste de vazamento e verificar a continuidade dos registros e o descarte de logs e cópias conforme a retenção (22).
Exemplo. Ao drenar um nó, manter pelo menos duas das três réplicas da API disponíveis. Confirmar que a consulta de protocolos funciona e que os registros continuam sem o texto das petições.
# 6 Síntese das boas práticas
O Quadro 2 reúne as decisões por tema. Cada linha relaciona uma decisão de desenho ao teste que a verifica na instalação e à rotina que a equipe deve manter durante a operação.
Quadro 2 – Boas práticas de Kubernetes no desenho, na instalação e na manutenção
@matriz
Fonte: elaboração própria com base nas aulas da Unidade II (1, 2, 3, 4, 5, 6, 7, 8) e nas recomendações das seções 3 a 5.
## 6.1 Como usar o quadro em uma revisão
Na linha de permissões, o critério é impedir a execução do OCR como root. No Dia 0, selecionar Restricted. No Dia 1, tentar criar um pod com UID 0 e confirmar que o PSA rejeitou o pedido. No Dia 2, verificar se o perfil continua aplicado e se há exceções vencidas. A sequência liga a escolha inicial a duas evidências verificáveis, a recusa registrada e a revisão de exceções.
# 7 Considerações finais
O estudo reuniu dezoito recomendações para o uso de Kubernetes em nuvem pública gerenciada. A análise das três fases evidenciou que uma escolha de desenho precisa de um teste de instalação e de uma rotina de revisão. A restrição de privilégios, por exemplo, perde eficácia se uma exceção permanecer ativa depois de cessar a necessidade que a justificou.
A triagem de petições ilustrou a diferença entre recuperar uma réplica e restabelecer uma operação. A equipe pode substituir o pod do OCR, mas a retomada da tarefa depende de localizar o documento original e preservar o vínculo com o protocolo. Esse critério de verificação também se aplica a outros serviços que processam documentos em etapas.
## 7.1 Limites e validação futura
As metas, a capacidade das zonas e o orçamento de conexões são hipóteses didáticas. A viabilidade da adoção em uma organização depende da carga real, dos requisitos de sigilo e da autorização para processar os dados nos serviços e na região escolhidos.
Como continuidade, propõe-se testar em ambiente experimental a perda de uma zona, a recusa de privilégios excessivos e a restauração de uma cópia cifrada. O tempo de retorno, a integridade dos documentos e a efetividade das restrições de acesso permitiriam avaliar as escolhas antes de uma implantação.
# Referências
1. SILVA, Fernando Augusto Medeiros. Introdução a Orquestração. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Intoducao a orquestracao-2.pptx. Slides 3–13.
2. SILVA, Fernando Augusto Medeiros. Introdução ao Kubernetes. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Introdução ao Kubernetes.pptx. Slides 5–6 e 9–16.
3. SILVA, Fernando Augusto Medeiros. Arquitetura Interna. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Arquitetura Kubernetes.pptx. Slides 3–18.
4. SILVA, Fernando Augusto Medeiros. Kubernetes API Objects. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Gerenciamento de aplicações.pptx. Slides 6–12, 33–60, 71–92 e 98–99.
5. SILVA, Fernando Augusto Medeiros. Storage. [Belo Horizonte]: PUC Minas, [202-]. Material de aula da Unidade II. Arquivo Network E Storage-2.pptx. Slides 2–29, 38–48, 51–72 e 73–95.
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
23. KUBERNETES. Volumes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/volumes/. Acesso em: 20 dez. 2026.
24. KUBERNETES. Persistent Volumes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/persistent-volumes/. Acesso em: 20 dez. 2026.
25. KUBERNETES. Storage Classes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/storage-classes/. Acesso em: 20 dez. 2026.
26. OWASP FOUNDATION. Cryptographic Storage Cheat Sheet. [S. l.], [202-]. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html. Acesso em: 20 dez. 2026.
27. KUBERNETES. Pod Topology Spread Constraints. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/. Acesso em: 20 dez. 2026.
28. CISA et al. #StopRansomware Guide. [S. l.], 2023. Disponível em: https://www.cisa.gov/sites/default/files/2023-10/StopRansomware-Guide-508C-v3_1.pdf. Acesso em: 20 dez. 2026.
29. OWASP FOUNDATION. Key Management Cheat Sheet. [S. l.], [202-]. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html. Acesso em: 20 dez. 2026.
30. HASHICORP. What is Terraform? Documentação de infraestrutura como código. Disponível em: https://developer.hashicorp.com/terraform/intro. Acesso em: 20 dez. 2026.
31. HELM. Charts. [S. l.]: Helm, [202-]. Disponível em: https://helm.sh/docs/topics/charts/. Acesso em: 20 dez. 2026.
32. KUBERNETES. Good practices for Kubernetes Secrets. [S. l.], [202-]. Disponível em: https://kubernetes.io/docs/concepts/security/secrets-good-practices/. Acesso em: 20 dez. 2026.
33. KUBERNETES. Observability. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/cluster-administration/observability/. Acesso em: 20 dez. 2026.
34. BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais. Texto compilado, arts. 5º–7º, 11, 15–16, 33 e 46. Disponível em: https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm. Acesso em: 20 dez. 2026.
35. KUBERNETES. Liveness, Readiness, and Startup Probes. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/. Acesso em: 20 dez. 2026.
36. KUBERNETES. Secrets. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/configuration/secret/. Acesso em: 20 dez. 2026.
37. KUBERNETES. Deployments. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/. Acesso em: 20 dez. 2026.
38. KUBERNETES. Volume Snapshots. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/storage/volume-snapshots/. Acesso em: 20 dez. 2026.
39. KUBERNETES. Horizontal Pod Autoscaling. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/. Acesso em: 20 dez. 2026.
40. KUBERNETES. Vertical Pod Autoscaling. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/. Acesso em: 20 dez. 2026.
41. KUBERNETES. Node Autoscaling. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/. Acesso em: 20 dez. 2026.
42. KUBERNETES. Resource Management for Pods and Containers. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/. Acesso em: 20 dez. 2026.
43. KUBERNETES. Securing a Cluster. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/. Acesso em: 20 dez. 2026.
44. OPENGITOPS. GitOps Principles. Princípios de declaração, versionamento e reconciliação. Disponível em: https://opengitops.dev/. Acesso em: 20 dez. 2026.
45. KUBERNETES. Disruptions. [S. l.]: Kubernetes, [202-]. Disponível em: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/. Acesso em: 20 dez. 2026.
