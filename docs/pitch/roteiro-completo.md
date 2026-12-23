# Boas práticas de Kubernetes — Versão completa • preparação e estudo

*Leia apenas os parágrafos em texto normal. As transições já fazem parte da fala do slide que termina. Troque de slide ao chegar ao título seguinte.*

## Áudio 01 — Abertura e exemplo

### Slide 1 — Apresentação e objetivo

*Apresente o objetivo e faça uma pausa antes do exemplo.*

Olá, professor Fernando. Eu sou o Christiano Henrique Carrilho Lopes da Silva.

Nesta atividade final, vou apresentar e justificar boas práticas de Kubernetes em nuvem pública, considerando as três fases propostas na disciplina. São elas o desenho, a instalação e a manutenção do ambiente.

### Slide 2 — Triagem de petições jurídicas já apresentadas

*Percorra as quatro caixas. Volte ao protocolo e faça uma pausa entre as duas perguntas.*

Pra ilustrar essas escolhas, trouxe um exemplo inspirado no meu trabalho na Procuradoria-Geral do Estado de Mato Grosso do Sul, a PGE/MS. Lá existe a perspectiva de desenvolver uma solução para processar petições jurídicas. A partir disso, imaginei este cenário.

O sistema recebe uma petição em PDF e emite um protocolo. Em seguida, um serviço de reconhecimento óptico de caracteres, o OCR, extrai o texto. Com esse texto, um modelo de inteligência artificial sugere uma classificação, que passa por revisão humana.

Agora, imagine que, logo depois da emissão do protocolo, o OCR fique indisponível. Será que eu ainda consigo consultar esse protocolo?

E quais boas práticas de desenho, instalação e manutenção do ambiente Kubernetes podem contribuir pra manter essa consulta disponível?

*Transição para o slide 3.*

É justamente essa relação entre as necessidades das aplicações e as boas práticas de utilização do Kubernetes que eu pretendo explorar ao longo desta apresentação.

*Fim do áudio 01.*

## Áudio 02 — Plataforma e fundamentos

### Slide 3 — Por que usar Kubernetes gerenciado?

*Compare as duas escolhas. Depois mostre quem cuida de cada parte e a condição para tratar dados jurídicos.*

Bom, antes de apresentar essas boas práticas, é importante definir em que ambiente elas serão aplicadas.

Para este trabalho, optei por um serviço gerenciado de Kubernetes em nuvem pública, principalmente por dois motivos.

A nuvem pública permite ajustar a capacidade computacional conforme a demanda das aplicações, reduzindo a ociosidade dos recursos e favorecendo uma melhor gestão dos custos.

Já o Kubernetes gerenciado reduz a complexidade operacional da infraestrutura, uma vez que o provedor assume a administração do plano de controle, responsável por coordenar o funcionamento do cluster.

A equipe de tecnologia da organização contratante, por sua vez, continua responsável pelas aplicações, pelas permissões de acesso e pela proteção dos dados.

E, considerando a natureza dos documentos jurídicos do nosso exemplo, a escolha do provedor e das regiões de armazenamento e processamento deve observar os requisitos de segurança, sigilo e conformidade com a LGPD.

Algumas das boas práticas que veremos a seguir contribuem justamente para atender a esses requisitos.

*Faça uma pausa e avance para o slide 4 depois da pergunta.*

Agora, mesmo contando com uma infraestrutura gerenciada, será que o simples fato de utilizar o Kubernetes garante a disponibilidade da nossa aplicação?

### Slide 4 — Como verificar uma decisão de arquitetura?

*Acompanhe o diagrama das réplicas.*

Pra responder a essa pergunta, vamos resgatar um conceito que vimos em aula, que é o de estado desejado.

Imagine que eu configure o Kubernetes pra manter três réplicas da API de consulta de protocolos. Esse é o meu estado desejado.

Se uma dessas réplicas deixar de existir, eu passo a ter apenas duas. Esse é o meu estado atual.

Ao identificar essa diferença, o Kubernetes vai tentar criar uma nova réplica pra restabelecer o estado desejado. Esse processo contínuo de comparação e correção das diferenças é o que chamamos de reconciliação.

*Faça uma breve pausa e destaque a pergunta central.*

Mas, voltando à nossa pergunta inicial, será que ter três réplicas funcionando garante que eu consiga consultar o protocolo se o OCR estiver indisponível?

Não necessariamente. Porque, se as três réplicas da minha API dependerem do OCR pra responder a essa consulta, de nada adianta ter as três funcionando se o OCR estiver fora do ar.

É justamente aí que entram as nossas decisões de arquitetura e configuração do ambiente.

*Acompanhe as três fases na parte inferior do slide.*

No desenho, por exemplo, planejo a execução da API e do OCR em Deployments independentes, permitindo dimensionar os recursos de cada serviço separadamente.

Na instalação, configuro os Deployments da API e do OCR, definindo as solicitações e os limites de CPU e memória de cada componente, e testo se a consulta permanece disponível mesmo com o OCR fora do ar.

E, na manutenção, acompanho métricas como o tempo de resposta e a taxa de erros da API, pra identificar se alguma alteração no ambiente está comprometendo a disponibilidade da consulta.

*Conclua a transição antes de encerrar o áudio 02.*

Esse é um exemplo de como uma decisão tomada no desenho se reflete na instalação e na manutenção do ambiente.

Vamos conhecer agora as boas práticas que selecionei para cada uma dessas fases, começando pelo desenho da rede e do armazenamento.

*Fim do áudio 02.*

## Áudio 03 — Desenho

### Slide 5 — Rede e armazenamento

*Acompanhe o diagrama superior.*

No desenho da rede, a primeira recomendação é planejar o endereçamento IP considerando o crescimento do cluster, evitando que a falta de endereços comprometa sua expansão.

Recomendo também restringir o acesso à API administrativa do Kubernetes e centralizar a exposição das aplicações por meio de um Gateway, disponibilizando apenas as rotas necessárias.

Pra proteger os dados em trânsito, utilizaria TLS e, pra controlar a comunicação entre os componentes, adotaria NetworkPolicies com bloqueio por padrão, liberando apenas os acessos necessários.

*Direcione a atenção para a parte de armazenamento.*

Já no armazenamento, a principal decisão é identificar quais dados precisam sobreviver à substituição de um Pod.

No nosso exemplo, o PDF original seria preservado em um repositório privado, enquanto as imagens temporárias geradas pelo OCR poderiam utilizar um volume do tipo emptyDir.

Para aplicações que necessitem de volumes persistentes, também definiria previamente os modos de acesso e as políticas de retenção, evitando a exclusão acidental de dados importantes.

*Transição para o slide 6.*

Agora, vamos imaginar que o PDF recebido seja malicioso. Mesmo utilizando TLS, esse documento pode chegar à aplicação, porque a criptografia protege o transporte dos dados, mas não garante a segurança do conteúdo.

Como podemos limitar os impactos de um incidente como esse?

### Slide 6 — Falha de zona e PDF malicioso

*Comece pela tabela comparativa dos perfis de segurança.*

Uma das recomendações é aplicar o princípio do menor privilégio.

Na aula de Segurança, vimos três perfis de segurança do Kubernetes. O Privileged é o mais permissivo. O Baseline bloqueia o modo privilegiado, mas ainda permite a execução como root.

Como as aplicações do nosso exemplo não necessitam de privilégios administrativos, optei pelo perfil Restricted, aplicado por meio do Pod Security Admission, o PSA.

Dessa forma, caso o PDF malicioso comprometa o contêiner do OCR, o processo terá privilégios mais restritos.

*Agora, destaque a área de permissões.*

Recomendo também organizar os recursos em namespaces, separar as contas de serviço e utilizar o RBAC pra limitar as operações que cada identidade pode realizar na API do Kubernetes.

*Direcione a atenção para as três zonas.*

Além dos incidentes de segurança, precisamos considerar as falhas de infraestrutura.

Por isso, recomendo distribuir as réplicas entre diferentes zonas de disponibilidade, evitando que a falha de uma única zona interrompa o serviço.

Também recomendo dimensionar individualmente os recursos de CPU e memória de cada aplicação, reduzindo a disputa por recursos computacionais.

*Transição para o slide 7.*

Mas como garantir que essas configurações possam ser reproduzidas em diferentes ambientes e que, posteriormente, consigamos identificar eventuais problemas na operação?

### Slide 7 — Implantação e observabilidade

*Comece pela coluna da esquerda.*

Pra facilitar a implantação, recomendo utilizar o Helm, que permite organizar e parametrizar os manifestos do Kubernetes.

Assim, podemos utilizar o mesmo pacote em homologação e produção, alterando apenas as configurações específicas de cada ambiente.

Recomendo também separar as configurações comuns dos dados confidenciais e verificar a procedência e as vulnerabilidades das imagens antes de disponibilizá-las no cluster.

*Passe para a coluna da direita.*

Já pensando na manutenção, é importante definir, desde o desenho, como os recursos serão controlados e monitorados.

Em ambientes compartilhados, por exemplo, podemos estabelecer quotas de recursos por namespace, evitando que uma única aplicação ou equipe comprometa a capacidade das demais.

Também precisamos planejar a coleta de métricas, logs e eventos do Kubernetes.

*Acompanhe o diagrama inferior.*

Imagine que a fila de documentos aguardando processamento esteja crescendo. A princípio, poderíamos pensar que o OCR está lento.

Entretanto, ao consultar os eventos do Kubernetes, podemos descobrir que existem Pods aguardando recursos de CPU pra iniciar sua execução.

É justamente essa visibilidade que nos permite identificar a verdadeira causa do problema.

*Transição para o slide 8.*

Definidas essas boas práticas na fase de desenho, o próximo passo é verificar como configurá-las e validar seu funcionamento durante a instalação do ambiente.

*Fim do áudio 03.*

## Áudio 04 — Instalação

### Slide 8 — Rede e volumes na instalação

No caso de um Kubernetes gerenciado, a instalação começa com o provisionamento do cluster pelo provedor de nuvem e a configuração dos componentes que permanecem sob responsabilidade da organização.

*Acompanhe os dois caminhos de acesso apresentados no slide.*

Na rede, recomendo validar a resolução de nomes pelo DNS, os certificados TLS e a aplicação das políticas de comunicação.

Pra isso, realizaria dois testes. Uma requisição autorizada pelo Gateway deve alcançar a API, enquanto uma tentativa de acesso direto por um Pod sem autorização deve ser bloqueada.

Dessa forma, verificamos se as políticas definidas no desenho estão efetivamente funcionando.

*Direcione a atenção para o armazenamento.*

No armazenamento, recomendo validar o provisionamento dos volumes e a persistência dos dados.

Por exemplo, podemos gravar um arquivo de teste em um volume persistente, substituir o Pod, montar novamente o mesmo volume e verificar se o conteúdo foi preservado.

Também verificaria a criptografia dos dados e o comportamento da política de retenção após a exclusão de um PVC de teste.

*Transição para o slide 9.*

Com a comunicação e o armazenamento validados, precisamos verificar como o Kubernetes deve se comportar diante de falhas nas aplicações.

### Slide 9 — Sondas e permissões

*Acompanhe cada linha da tabela de sondas.*

Pra isso, recomendo configurar adequadamente as três sondas de saúde que vimos em aula. Podemos entender a finalidade de cada uma delas a partir de três perguntas.

A aplicação já terminou de iniciar?

Essa é a função da startupProbe, que permite aguardar a inicialização da aplicação, evitando reinicializações prematuras.

A aplicação está pronta pra receber requisições?

Essa é a função da readinessProbe. Se a aplicação ainda não estiver pronta, o Kubernetes deixa de encaminhar tráfego pra essa réplica por meio do Service.

E a aplicação continua funcionando ou está travada?

Essa é a função da livenessProbe, que verifica periodicamente a saúde do contêiner. Caso essa verificação falhe consecutivamente, atingindo o limite configurado, o Kubernetes pode reiniciar automaticamente o contêiner, tentando recuperar seu funcionamento.

*Direcione a atenção para os testes de carga.*

No nosso exemplo, também realizaria testes com o OCR indisponível e, posteriormente, sobrecarregado, acompanhando o tempo de resposta e a taxa de erros da API de consulta.

Assim, podemos avaliar se o dimensionamento dos recursos definido no desenho foi adequado.

*Passe para a gestão de permissões.*

Em relação às permissões, validaria se o Kubernetes rejeita a criação de um Pod configurado pra executar como root, conforme o perfil Restricted adotado.

Também testaria as regras de RBAC, verificando, por exemplo, se a equipe de suporte consegue consultar os Pods do seu namespace sem ter acesso ao conteúdo dos Secrets.

*Transição para o slide 10.*

Mas precisamos garantir também que a implantação de uma nova versão da aplicação não comprometa a disponibilidade do serviço.

### Slide 10 — Atualização gradual e alertas

*Acompanhe o diagrama. maxSurge — Quantas réplicas a mais posso criar? maxUnavailable — Quantas réplicas posso deixar indisponíveis?*

Pra isso, recomendo utilizar a estratégia de atualização gradual dos Deployments, conhecida como RollingUpdate.

Observando o desenho, inicialmente temos três réplicas da versão atual da aplicação.

Ao configurar o parâmetro maxSurge (quantidade máxima de réplicas adicionais) com valor um, permitimos a criação de uma réplica extra da nova versão.

Já com o maxUnavailable (quantidade máxima de réplicas indisponíveis durante a atualização) igual a zero, estabelecemos que a atualização deve preservar as três réplicas disponíveis.

Dessa forma, uma réplica antiga só é removida quando a nova estiver disponível.

*Direcione a atenção para a parte inferior do slide.*

Recomendo também automatizar a validação dos manifestos antes da implantação, impedindo a publicação de imagens não aprovadas, configurações inseguras ou credenciais expostas.

Por fim, pra validar os mecanismos de observabilidade, simularia uma falha controlada em homologação, verificando se o evento foi registrado, se as métricas refletiram a falha e se o alerta chegou à equipe responsável.

*Transição para o slide 11.*

Uma vez instalado e validado o ambiente, precisamos garantir que essas condições sejam preservadas durante sua operação. É o que veremos agora na fase de manutenção.

*Fim do áudio 04.*

## Áudio 05 — Manutenção e escalabilidade

### Slide 11 — Revisão da rede e recuperação dos volumes

*Comece pela parte superior do slide.*

Na manutenção da rede, recomendo acompanhar a disponibilidade de endereços IP, revisar periodicamente as rotas de acesso e as políticas de comunicação entre os Pods.

Um cuidado importante em relação às NetworkPolicies é que suas permissões são cumulativas. Isso significa que, mesmo removendo uma regra de acesso, outra política pode continuar permitindo aquela mesma comunicação.

Por isso, após qualquer alteração, recomendo repetir os testes de conectividade e bloqueio.

Também é importante monitorar o vencimento dos certificados TLS e validar seu funcionamento após a renovação, inclusive nas comunicações utilizadas para o envio de logs e backups.

*Passe para a coluna de armazenamento.*

Em relação ao armazenamento, recomendo monitorar a capacidade disponível dos volumes, identificar recursos sem utilização e realizar testes periódicos de restauração das cópias de segurança.

Afinal, de que adianta termos um backup se, no momento em que precisarmos dele, não conseguirmos recuperar os dados dentro do prazo necessário?

*Acompanhe a linha do tempo apresentada no slide.*

Pra avaliar essa capacidade de recuperação, podemos utilizar dois indicadores.

O RPO (objetivo de ponto de recuperação) estabelece a perda máxima aceitável de dados, medida em tempo.

Já o RTO (objetivo de tempo de recuperação) estabelece o tempo máximo aceitável para restabelecer o serviço.

No exemplo apresentado, estabelecemos um RPO de 15 minutos e um RTO de uma hora.

A última cópia de segurança foi realizada às nove e cinquenta, e a falha ocorreu às dez horas. Portanto, temos uma perda potencial de dez minutos de dados, dentro do limite estabelecido.

Entretanto, o serviço só foi restabelecido às onze e meia, ultrapassando em trinta minutos o tempo máximo previsto.

Nesse caso, precisamos investigar qual etapa da recuperação provocou esse atraso, corrigir o problema e repetir o teste.

*Transição para o slide 12.*

Mas a disponibilidade de uma aplicação também pode ser comprometida pelo próprio crescimento da demanda. Como podemos acompanhar e ajustar a capacidade do ambiente Kubernetes diante dessa situação?

### Slide 12 — Escalabilidade e revisão dos acessos

*Comece pela parte superior do slide.*

Uma das boas práticas que recomendo é utilizar o Horizontal Pod Autoscaler, conhecido como HPA, recurso que permite ajustar automaticamente a quantidade de réplicas de uma aplicação conforme as métricas e os limites mínimos e máximos configurados.

*Acompanhe as duas linhas do diagrama.*

Vamos imaginar que existam quarenta documentos aguardando processamento na fila do OCR e que tenhamos estabelecido uma meta de cinco documentos por réplica.

Nesse cenário, o HPA poderia solicitar oito réplicas.

Mas será que o cluster possui recursos suficientes pra executar todas elas?

Considerando que cada réplica solicita duas unidades de CPU e que os nós disponíveis possuem apenas doze unidades livres pra essa carga, conseguiríamos acomodar, no máximo, seis réplicas, considerando apenas a CPU.

As outras duas poderiam permanecer pendentes, aguardando recursos.

Por isso, recomendo monitorar também os eventos de agendamento dos Pods e avaliar a utilização da escalabilidade automática dos nós, em conjunto com os recursos disponibilizados pelo provedor de nuvem.

Enquanto o HPA ajusta a quantidade de réplicas da aplicação, o escalador de nós atua sobre a capacidade computacional do próprio cluster.

*Direcione a atenção para a parte inferior do slide.*

E, assim como as necessidades de recursos computacionais mudam ao longo do tempo, as necessidades de acesso das equipes também podem mudar.

Por isso, em relação à gestão de permissões, recomendo revisar periodicamente as regras de RBAC, revogar acessos desnecessários e acompanhar os registros de auditoria da API do Kubernetes.

Também é importante reavaliar eventuais exceções concedidas às políticas de segurança, evitando que permissões temporárias se tornem permanentes.

*Transição para o slide 13.*

Outro desafio durante a manutenção é atualizar tanto as aplicações quanto o próprio ambiente Kubernetes, preservando a disponibilidade dos serviços. É sobre essas práticas que vou falar a seguir.

*Fim do áudio 05.*

## Áudio 06 — Atualizações e reversão

### Slide 13 — Atualização dos nós e reversão

Antes de atualizar a versão do Kubernetes, recomendo verificar quais versões são suportadas pelo provedor de nuvem e se os componentes de rede, armazenamento e as aplicações continuam compatíveis com a nova versão.

Recomendo também realizar essa atualização previamente em um ambiente de homologação, reduzindo os riscos de indisponibilidade em produção.

*Acompanhe o diagrama dos três nós.*

Mas como podemos realizar a manutenção dos nós sem interromper o funcionamento da aplicação?

Uma das boas práticas é utilizar o PodDisruptionBudget, conhecido como PDB, que permite estabelecer uma quantidade mínima de réplicas que devem permanecer disponíveis durante determinadas interrupções voluntárias.

No exemplo apresentado, temos três réplicas da API distribuídas entre três nós e estabelecemos um mínimo de duas réplicas disponíveis.

Durante a drenagem do nó A, ou seja, a remoção controlada dos Pods para permitir sua manutenção, as outras duas réplicas continuam atendendo às requisições.

Antes de iniciar a manutenção do próximo nó, aguardamos o restabelecimento da terceira réplica e verificamos se a aplicação continua funcionando adequadamente.

Caso seja identificado um aumento significativo no tempo de resposta ou na taxa de erros, recomendo interromper temporariamente a atualização e investigar a causa.

*Direcione a atenção para a parte inferior do slide.*

Já em relação à atualização das aplicações, recomendo manter suas configurações versionadas e adotar a abordagem GitOps.

Mas o que isso significa na prática?

Nessa abordagem, o estado desejado do ambiente é descrito em arquivos armazenados em um repositório Git. Um controlador acompanha essas definições e procura manter o ambiente Kubernetes de acordo com elas.

Lembra daquele conceito de reconciliação que apresentei no início?

É esse mesmo princípio.

Assim, caso uma nova versão da aplicação apresente algum problema, podemos registrar a reversão no Git, acompanhar sua aplicação pelo controlador e verificar se o serviço voltou a funcionar corretamente.

*Transição para o slide 14.*

Com isso, concluímos as recomendações para as três fases propostas na atividade. Vamos agora observar como essas decisões se relacionam ao longo dessas fases.

*Fim do áudio 06.*

## Áudio 07 — Síntese e encerramento

### Slide 14 — Síntese das três fases

*Apresente a matriz sem ler todas as células.*

Nesta matriz, apresento uma síntese das boas práticas que selecionei para os seis assuntos propostos na atividade, considerando as fases de desenho, instalação e manutenção do ambiente Kubernetes.

Observando, por exemplo, a linha de armazenamento, podemos perceber como essas decisões se complementam.

*Acompanhe a linha da esquerda para a direita.*

No desenho, definimos os modos de acesso e as políticas de retenção dos volumes.

Na instalação, verificamos se essas configurações produzem o comportamento esperado.

E, na manutenção, acompanhamos a capacidade disponível e testamos a recuperação dos dados.

Essa mesma lógica se aplica aos demais assuntos apresentados na matriz.

*Transição para o slide 15.*

Mas, depois de todas essas recomendações, vamos voltar às duas perguntas que fizemos no início desta apresentação.

### Slide 15 — Resposta às duas perguntas

*Retome a pergunta principal do slide.*

Se o serviço de OCR ficar indisponível, o usuário ainda conseguirá consultar o protocolo da sua petição?

A resposta é sim, desde que o protocolo já esteja registrado, a consulta não dependa diretamente do OCR e tanto a API quanto o banco de dados permaneçam disponíveis.

*Acompanhe o diagrama da consulta.*

E quais boas práticas do Kubernetes contribuem para atender a esse requisito de disponibilidade?

Entre elas, podemos destacar a utilização de Deployments independentes, a distribuição das réplicas entre diferentes zonas de disponibilidade, o dimensionamento adequado dos recursos computacionais e a configuração das sondas de saúde.

Entretanto, precisamos verificar se essas escolhas realmente atendem ao requisito, realizando testes tanto com o OCR indisponível quanto em situações de sobrecarga.

*Faça uma breve pausa antes da conclusão.*

O que procurei demonstrar com este trabalho é que a utilização do Kubernetes, por si só, não garante a disponibilidade, a segurança ou a facilidade de manutenção de uma aplicação.

Esses resultados dependem das decisões que tomamos desde o desenho do ambiente, de como implementamos e validamos essas decisões na instalação e de como as reavaliamos durante a manutenção.

Embora tenha utilizado um sistema de triagem de petições jurídicas como exemplo, as boas práticas apresentadas podem ser aplicadas a diferentes tipos de aplicação, considerando suas necessidades e características.

*Transição para o slide 16.*

Por fim, gostaria de apresentar as principais referências que fundamentaram essas escolhas.

### Slide 16 — Fontes e encerramento

*Destaque inicialmente o material da disciplina.*

A principal referência para a elaboração deste trabalho foi o conteúdo apresentado pelo professor Fernando ao longo da disciplina.

A partir dessa fundamentação, complementei meus estudos com a bibliografia indicada no plano de ensino, a documentação oficial do Kubernetes e outras referências técnicas relacionadas à segurança e à operação desses ambientes.

As referências bibliográficas completas, identificadas pela numeração apresentada nos slides, estão disponíveis no documento que acompanha esta apresentação.

*Breve pausa. Mantenha o último slide visível.*

Com isso, encerro minha apresentação.

Muito obrigado, professor!

*Fim do áudio 07.*
