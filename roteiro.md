# Boas práticas de Kubernetes em nuvem pública

[Abrir o vídeo (MP4, 24 minutos)](https://raw.githubusercontent.com/christianocarrilho/atv-final-kubernetes/main/apresentacao.mp4) · [Slides](apresentacao.pdf) · [Trabalho acadêmico](proposta.pdf)

Este roteiro resume a fala de cada slide. Os horários indicam as transições aproximadas na gravação final. Os números das fontes remetem às referências do trabalho acadêmico.

## 00:00–00:19 · Slide 1 — Apresentação e objetivo

Olá, professor Fernando. Eu sou o Christiano Henrique Carrilho Lopes da Silva.

Nesta atividade final, vou apresentar e justificar boas práticas de Kubernetes em nuvem pública, considerando as três fases propostas na disciplina. São elas o desenho, a instalação e a manutenção do ambiente.

*[Trabalho escrito · Seção 1.1 · p. 6](proposta.pdf#page=7)*

*Fontes para consulta (1, 2, 3)*

## 00:19–01:29 · Slide 2 — Triagem de petições jurídicas já apresentadas

Pra ilustrar essas escolhas, trouxe um exemplo inspirado no meu trabalho na Procuradoria-Geral do Estado de Mato Grosso do Sul, a PGE/MS. Lá existe a perspectiva de desenvolver uma solução para processar petições jurídicas. A partir disso, imaginei este cenário.

O sistema recebe uma petição em PDF e emite um protocolo. Em seguida, um serviço de reconhecimento óptico de caracteres, o OCR, extrai o texto. Com esse texto, um modelo de inteligência artificial sugere uma classificação, que passa por revisão humana.

Agora, imagine que, logo depois da emissão do protocolo, o OCR fique indisponível. Será que eu ainda consigo consultar esse protocolo?

E quais boas práticas de desenho, instalação e manutenção do ambiente Kubernetes podem contribuir pra manter essa consulta disponível?

*[Trabalho escrito · Seção 1.2 · Figura 1 · p. 7](proposta.pdf#page=8)*

*Fontes para consulta (1, 2, 3)*

## 01:29–03:03 · Slide 3 — Por que usar Kubernetes gerenciado?

Bom, antes de apresentar essas boas práticas, é importante definir em que ambiente elas serão aplicadas.

Para este trabalho, optei por um serviço gerenciado de Kubernetes em nuvem pública, principalmente por dois motivos.

A nuvem pública permite ajustar a capacidade computacional conforme a demanda das aplicações, reduzindo a ociosidade dos recursos e favorecendo uma melhor gestão dos custos.

Já o Kubernetes gerenciado reduz a complexidade operacional da infraestrutura, uma vez que o provedor assume a administração do plano de controle, responsável por coordenar o funcionamento do cluster.

A equipe de tecnologia da organização contratante, por sua vez, continua responsável pelas aplicações, pelas permissões de acesso e pela proteção dos dados.

E, considerando a natureza dos documentos jurídicos do nosso exemplo, a escolha do provedor e das regiões de armazenamento e processamento deve observar os requisitos de segurança, sigilo e conformidade com a LGPD.

Algumas das boas práticas que veremos a seguir contribuem justamente para atender a esses requisitos.

Agora, mesmo contando com uma infraestrutura gerenciada, será que o simples fato de utilizar o Kubernetes garante a disponibilidade da nossa aplicação?

*[Trabalho escrito · Seção 2.1 · p. 8](proposta.pdf#page=9)*

*Fontes para consulta (3, 9, 10, 11, 37)*

## 03:03–05:11 · Slide 4 — Como verificar uma decisão de arquitetura?

Pra responder a essa pergunta, vamos resgatar um conceito que vimos em aula, que é o de estado desejado.

Imagine que eu configure o Kubernetes pra manter três réplicas da API de consulta de protocolos. Esse é o meu estado desejado.

Se uma dessas réplicas deixar de existir, eu passo a ter apenas duas. Esse é o meu estado atual.

Ao identificar essa diferença, o Kubernetes vai tentar criar uma nova réplica pra restabelecer o estado desejado. Esse processo contínuo de comparação e correção das diferenças é o que chamamos de reconciliação.

Mas, voltando à nossa pergunta inicial, será que ter três réplicas funcionando garante que eu consiga consultar o protocolo se o OCR estiver indisponível?

Não necessariamente. Porque, se as três réplicas da minha API dependerem do OCR pra responder a essa consulta, de nada adianta ter as três funcionando se o OCR estiver fora do ar.

É justamente aí que entram as nossas decisões de arquitetura e configuração do ambiente.

No desenho, por exemplo, planejo a execução da API e do OCR em Deployments independentes, permitindo dimensionar os recursos de cada serviço separadamente.

Na instalação, configuro os Deployments da API e do OCR, definindo as solicitações e os limites de CPU e memória de cada componente, e testo se a consulta permanece disponível mesmo com o OCR fora do ar.

E, na manutenção, acompanho métricas como o tempo de resposta e a taxa de erros da API, pra identificar se alguma alteração no ambiente está comprometendo a disponibilidade da consulta.

Esse é um exemplo de como uma decisão tomada no desenho se reflete na instalação e na manutenção do ambiente.

Vamos conhecer agora as boas práticas que selecionei para cada uma dessas fases, começando pelo desenho da rede e do armazenamento.

*[Trabalho escrito · Seção 2.2 · p. 8](proposta.pdf#page=9) · [Seção 3.3 · p. 11](proposta.pdf#page=12) · [Seção 4.3 · p. 14](proposta.pdf#page=15) · [Seção 5.6 · p. 18](proposta.pdf#page=19)*

*Fontes para consulta (1, 2, 3, 4, 13, 14, 29, 36, 40, 42)*

## 05:11–07:27 · Slide 5 — Rede e armazenamento

Pra isso, defino como os serviços se comunicam e quais dados precisam sobreviver à troca de um pod. Planejo IPs pro crescimento do cluster e restrinjo o acesso à API administrativa. No Gateway, publico só as rotas necessárias. A rota aponta para um Service do tipo ClusterIP, que oferece um endereço interno estável mesmo quando os IPs dos pods mudam. Também configuro TLS entre o Gateway e a API.

Com NetworkPolicy, bloqueio por padrão e libero só o necessário. O OCR acessa a fila e os documentos. A API consulta o banco sem chamar o OCR.

Guardo o PDF original no repositório privado e as imagens temporárias num emptyDir. Se precisar de disco persistente, defino o que acontece ao excluir a solicitação de volume, o PVC. Com Retain, preservo o disco pra recuperação manual. Confiro se a criptografia em repouso cobre discos, arquivos temporários, documentos, logs e backups.

Agora, o TLS protege o transporte. E se o próprio PDF for malicioso?

*[Trabalho escrito · Seções 3.1 e 3.2 · Figura 1 na p. 7 · p. 10](proposta.pdf#page=11)*

*Fontes para consulta (4, 5, 6, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 29)*

## 07:27–09:18 · Slide 6 — Falha de zona e PDF malicioso

Se o PDF explorar uma falha no OCR, quero limitar o que o processo consegue fazer. Na aula de Segurança, vimos três perfis. O Privileged é o mais permissivo. O Baseline bloqueia o modo privilegiado, mas ainda permite executar como root.

Como o OCR pode trabalhar sem root, escolho o Restricted e aplico esse perfil pelo PSA, o controle de admissão de pods. Antes de exigir esse perfil, testo a leitura do PDF e a gravação de arquivos temporários sem root. Organizo as permissões por namespace e limito pelo RBAC o que cada equipe e conta de serviço pode fazer. O isolamento de rede exige políticas próprias.

Até aqui, tratei de segurança. E se a falha for na infraestrutura? Uso `topologySpreadConstraints` no Deployment da API pra distribuir as réplicas entre três zonas. Planejo capacidade pra que duas zonas sustentem a consulta se uma falhar. Com Deployments separados, dimensiono a API e o OCR individualmente e reduzo a disputa por CPU e memória.

*[Trabalho escrito · Seções 3.3 e 3.4 · Quadro 1 na p. 9 · p. 11](proposta.pdf#page=12)*

*Fontes para consulta (3, 4, 6, 15, 16, 17, 28, 29, 30, 31, 32, 42)*

## 09:18–11:38 · Slide 7 — Implantação e observabilidade

Pra repetir a implantação, uso o mesmo pacote Helm em homologação e produção. O ConfigMap guarda configurações comuns, como o endereço do banco. Guardo as credenciais em Secrets e restrinjo o acesso a quem precisa delas.

Também verifico a origem da imagem e as vulnerabilidades. O digest identifica exatamente a versão aprovada, mas não garante que ela seja segura.

E depois da implantação, como administrar o ambiente? Num cluster compartilhado, uso quotas por namespace pra evitar que uma equipe consuma toda a capacidade. Defino limites de CPU e memória por contêiner e padronizo os rótulos pra acompanhar consumo e reinícios por aplicação.

Se a fila crescer, posso cruzar as métricas com os eventos dos pods. Talvez o OCR nem tenha iniciado por falta de CPU. Antes de ampliar a capacidade, confirmo a causa da espera. Registro nos logs o identificador da tarefa, sem expor o conteúdo da petição, e defino o prazo de retenção.

Como verificar essas escolhas na instalação?

*[Trabalho escrito · Seções 3.5 e 3.6 · p. 12](proposta.pdf#page=13)*

*Fontes para consulta (1, 2, 4, 6, 7, 12, 22, 23, 33, 34, 35, 36, 37, 38, 39)*

## 11:38–13:14 · Slide 8 — Rede e volumes na instalação

No Dia 1, solicito o cluster e configuro os grupos de nós sob minha responsabilidade. Verifico se há IPs suficientes e se apenas as origens autorizadas alcançam a API administrativa.

Confiro o DNS, verifico se o Gateway valida o certificado da API e faço dois testes. A chamada pelo Gateway deve chegar à API. A de um pod sem autorização precisa falhar.

No armazenamento, substituo o pod do OCR. O novo emptyDir deve começar vazio e o PDF original precisa continuar acessível no repositório.

Se houver disco persistente, verifico se a StorageClass usa o driver CSI esperado. Crio um PVC, gravo um arquivo, desmonto o volume e monto o mesmo volume em outro pod. Comparo o conteúdo pra confirmar que os dados foram preservados. Também excluo um PVC descartável pra validar a retenção e confiro a criptografia no provedor.

*[Trabalho escrito · Seções 4.1 e 4.2 · p. 13](proposta.pdf#page=14)*

*Fontes para consulta (5, 6, 10, 19, 20, 21, 23, 24, 25, 26, 27, 30)*

## 13:14–14:36 · Slide 9 — Sondas e permissões

Como o Kubernetes distingue um processo que está iniciando de um que travou? Pra isso, configuro três sondas.

A startupProbe dá tempo pro modelo de classificação carregar. A readinessProbe indica se a réplica pode receber tráfego. Já a livenessProbe permite reiniciar um contêiner que travou, depois de falhas consecutivas.

A API precisa estar pronta pra responder mesmo sem o OCR. Por isso, consulto o mesmo protocolo com o OCR parado e depois sob carga. Comparo latência, erros, CPU e memória.

Nas permissões, ativo o perfil Restricted em modo de bloqueio e testo a rejeição de um pod que pede execução como root. E, pra validar o RBAC, confiro se o suporte só consegue consultar pods no namespace autorizado, sem ler os Secrets.

*[Trabalho escrito · Seções 4.3 e 4.4 · p. 14](proposta.pdf#page=15)*

*Fontes para consulta (4, 5, 6, 15, 16, 17, 29, 30, 31, 32, 35, 40, 41)*

## 14:36–16:10 · Slide 10 — Atualização gradual e alertas

Se eu preciso de três réplicas da API, por que aparece uma quarta aqui?

No Deployment, eu configuro a atualização gradual com maxSurge igual a um. Isso permite iniciar uma réplica extra. Com maxUnavailable igual a zero, a troca deve preservar as três disponíveis. Pra isso, preciso prever espaço pra quarta.

Antes da implantação, verifico se a automação rejeita imagens não aprovadas, senhas no pacote Helm e rotas sem TLS. Depois, testo a consulta.

Em homologação, testo a rejeição de pedidos acima da quota e simulo uma falha de contêiner. Confiro se o evento foi registrado, se a métrica mostra o reinício e se o alerta chegou ao responsável. Também procuro um texto fictício da petição nos logs pra detectar vazamentos.

Com o ambiente validado, passo à manutenção.

*[Trabalho escrito · Seções 4.5 e 4.6 · Figura 2 · p. 15](proposta.pdf#page=16)*

*Fontes para consulta (4, 6, 7, 21, 22, 23, 35, 36, 38, 40, 42)*

## 16:10–17:42 · Slide 11 — Revisão da rede e recuperação dos volumes

Na manutenção, acompanho os IPs livres e reviso as rotas públicas e as NetworkPolicies. Como as permissões se somam, retirar uma regra pode deixar o acesso aberto por outra. Por isso, repito os testes de bloqueio e valido os certificados renovados, inclusive no envio de logs e backups.

Nos volumes, monitoro espaço livre, reviso discos sem uso e testo a restauração, inclusive depois da troca de chaves. Se o driver CSI permitir, crio um volume a partir de um snapshot e verifico se consigo ler os dados da captura.

Veja o exemplo. A última cópia é das nove e cinquenta. A falha ocorre às dez. A perda potencial de dez minutos atende ao limite de quinze, o RPO.

Mas o serviço só voltou às onze e meia. Foram noventa minutos pra uma meta de sessenta, o RTO. Eu investigaria a demora e repetiria o teste.

*[Trabalho escrito · Seções 5.1 e 5.2 · p. 16](proposta.pdf#page=17)*

*Fontes para consulta (5, 6, 18, 19, 20, 21, 22, 25, 26, 30, 31, 43)*

## 17:42–19:18 · Slide 12 — Escalabilidade e revisão dos acessos

Defino o mínimo e o máximo de réplicas pro HPA. Dentro desses limites, com quarenta tarefas na fila e uma meta de cinco por réplica, ele pode pedir oito.

Mas cada uma solicita duas unidades de CPU e os nós disponíveis só têm doze livres pra essa carga. Considerando apenas CPU, cabem no máximo seis.

Se duas ficarem pendentes, consulto os eventos de agendamento. Confirmada a falta de CPU, verifico se o escalador de nós pode ampliar o cluster, preservando a capacidade da API.

Assim como a demanda por recursos muda, as necessidades de acesso das equipes também mudam. Por isso, confiro nas Roles as ações permitidas e nos RoleBindings quem recebeu essas permissões. Revogo vínculos vencidos e confiro na auditoria quem acessou a plataforma. Uma exceção temporária ao Restricted ainda se justifica?

*[Trabalho escrito · Seções 5.3 e 5.4 · p. 17](proposta.pdf#page=18)*

*Fontes para consulta (6, 8, 17, 22, 29, 30, 31, 44, 45, 46, 47)*

## 19:18–21:07 · Slide 13 — Atualização dos nós e reversão

Antes de atualizar o Kubernetes, verifico com o provedor quem atualiza os nós, quais versões são aceitas e se os componentes de rede e armazenamento continuam compatíveis. Confiro também se a nova versão aceita as versões das APIs usadas nos manifestos. Faço os ajustes necessários e ensaio a mudança em homologação.

Aqui, enquanto o nó A é drenado, o PodDisruptionBudget exige pelo menos duas réplicas disponíveis nas remoções voluntárias. Espero a terceira voltar antes de avançar. Se aumentarem os erros, pauso a operação.

Reavalio também as imagens e reconstruo as que precisam de correção. E se a versão nova falhar? Como uso GitOps, registro a reversão no Git, confiro se o controlador aplicou a versão anterior e testo a consulta.

*[Trabalho escrito · Seções 5.5 e 5.6 · p. 18](proposta.pdf#page=19)*

*Fontes para consulta (4, 6, 7, 21, 22, 23, 35, 42, 48, 49, 50, 51)*

## 21:07–21:30 · Slide 14 — Síntese das três fases

Essa matriz reúne os seis assuntos nas três fases. Veja a linha de armazenamento. No desenho, defino o acesso ao volume e a retenção. Na instalação, testo a troca do pod e a exclusão de um PVC descartável. Na manutenção, verifico se consigo restaurar o volume. É assim que uma escolha se transforma em uma prática verificável.

*[Trabalho escrito · Seção 6 · Quadro 2 · p. 19](proposta.pdf#page=20)*

*Fontes para consulta (1, 2, 3, 4, 5, 6, 7, 8, 19, 23, 24, 25, 28, 29, 34, 38, 39, 40, 42, 44, 48, 49)*

## 21:30–22:58 · Slide 15 — Resposta às duas perguntas

E se o OCR parar, consigo consultar o protocolo? Sim, se o protocolo já estiver registrado e a API e o banco continuarem disponíveis.

A API lê o registro sem chamar o OCR. No Kubernetes, separo os Deployments, distribuo as réplicas por zonas e dimensiono os recursos de cada carga. A prontidão da API também independe do OCR. Consulto o mesmo protocolo com o OCR parado e depois sobrecarregado. Comparo a resposta, a latência e a taxa de erros.

*[Trabalho escrito · Seção 7 · Retomada da seção 1.2 · p. 20](proposta.pdf#page=21)*

*Fontes para consulta (4, 5, 28, 29, 40, 42)*

## 22:58–24:00 · Slide 16 — Fontes e encerramento

Professor Fernando, ao revisitar o material das suas aulas, percebi que a própria seleção dos conteúdos já orientava a turma para as boas práticas. Foi a partir dessa base que organizei o trabalho, com o apoio da bibliografia da disciplina e da documentação oficial do Kubernetes.

Contei com a ajuda do GPT pra organizar a apresentação e o material de apoio. As escolhas foram minhas e a narração é minha. Muito obrigado pelos ensinamentos e um bom fim de ano!

*[Trabalho escrito · Referências · p. 21–25](proposta.pdf#page=22)*

*Fontes para consulta (1, 2, 3, 4, 5, 6, 7, 8, 11, 12, 13, 15, 16, 21, 22, 23, 27, 29, 30, 31, 35, 38, 39, 50, 51)*
