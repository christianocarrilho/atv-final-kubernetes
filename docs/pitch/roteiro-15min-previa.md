# Boas práticas de Kubernetes — Prévia de gravação • 15 minutos

*Leia apenas os parágrafos em texto normal. As transições já fazem parte da fala do slide que termina. Troque de slide ao chegar ao título seguinte.*

*Os horários são metas acumuladas, incluindo as pausas. Cronometre cada bloco em ritmo natural.*

## Áudio 01 — Abertura e exemplo • 01:00

### 00:00–00:18 • Slide 1 — Apresentação e objetivo

Olá, professor Fernando. Eu sou o Christiano Henrique Carrilho Lopes da Silva. Vou apresentar boas práticas de Kubernetes em nuvem pública nas fases de desenho, instalação e manutenção.

### 00:18–01:00 • Slide 2 — Triagem de petições jurídicas já apresentadas

Pra ilustrar essas escolhas, imaginei um cenário inspirado no meu trabalho na Procuradoria-Geral do Estado de Mato Grosso do Sul, a PGE/MS.

O sistema recebe uma petição jurídica em PDF e emite um protocolo. O OCR extrai o texto e a inteligência artificial sugere uma classificação, que passa por revisão humana.

Se o OCR parar, ainda consigo consultar o protocolo? E quais práticas de Kubernetes ajudam a manter essa consulta disponível?

*Fim do áudio 01.*

## Áudio 02 — Plataforma e fundamentos • 01:40

### 01:00–01:50 • Slide 3 — Por que usar Kubernetes gerenciado?

Escolhi um serviço gerenciado de Kubernetes em nuvem pública por dois motivos. Na nuvem, posso ajustar a capacidade à demanda e reduzir gastos com recursos ociosos.

Já o serviço gerenciado reduz o trabalho da equipe porque o provedor administra o plano de controle, que coordena o cluster. A equipe de tecnologia da organização cuida das aplicações, dos acessos e da proteção dos dados.

No exemplo jurídico, a escolha do provedor e da região deve considerar o sigilo e a LGPD.

Mas o que o Kubernetes resolve automaticamente?

### 01:50–02:40 • Slide 4 — Como verificar uma decisão de arquitetura?

Se eu configurar três réplicas da API de consulta, esse é o estado desejado. Se uma desaparecer, o estado atual passa a ser de duas. O Kubernetes percebe a diferença e tenta repor a réplica. Esse processo contínuo se chama reconciliação.

Mas, se as três precisarem chamar o OCR, a consulta ainda pode falhar.

Por isso, planejo Deployments separados pra API e pro OCR. Na instalação, configuro CPU e memória por serviço. Na manutenção, acompanho o tempo de resposta e os erros.

Vamos começar pelo desenho.

*Fim do áudio 02.*

## Áudio 03 — Desenho • 03:20

### 02:40–03:53 • Slide 5 — Rede e armazenamento

Na rede, planejo endereços IP suficientes pro crescimento do cluster. Restrinjo o acesso à API administrativa e, no Gateway, publico só as rotas que o usuário precisa acessar.

Uso TLS pra proteger os dados em trânsito. Com NetworkPolicy, bloqueio o tráfego por padrão e libero só as comunicações necessárias. O OCR pode acessar a fila e os documentos sem ter acesso direto ao banco de protocolos.

No armazenamento, pergunto o que precisa sobreviver à troca do Pod. Guardo o PDF original num repositório privado e uso emptyDir pras imagens temporárias. Se a aplicação exigir disco persistente, escolho o modo de acesso e defino se o disco será preservado ou excluído quando a solicitação de volume, o PVC, for removida.

Agora, o TLS protege o transporte. E se o próprio PDF for malicioso?

### 03:53–05:00 • Slide 6 — Falha de zona e PDF malicioso

Se esse PDF explorar uma falha no OCR, quero limitar o que o processo consegue fazer. Na aula de Segurança, vimos três perfis. O Privileged é o mais permissivo. O Baseline bloqueia o modo privilegiado, mas ainda permite executar como root. Como o OCR dispensa esse privilégio, aplico o Restricted pelo controle de admissão de Pods, o PSA.

Organizo os recursos em namespaces e uso o RBAC pra limitar as ações das equipes e das contas de serviço na API do Kubernetes.

E se a falha for na infraestrutura? Distribuo as réplicas da API entre três zonas e planejo capacidade pra que duas sustentem a consulta se uma falhar. Também dimensiono CPU e memória por carga pra reduzir a disputa por recursos.

### 05:00–06:00 • Slide 7 — Implantação e observabilidade

Como repetir essas configurações em homologação e produção? Com o Helm, uso o mesmo pacote e altero só os valores de cada ambiente. Separo configurações comuns dos segredos e verifico a procedência e as vulnerabilidades da imagem. O digest identifica a versão aprovada, mas não garante que ela seja segura.

Num cluster compartilhado, defino quotas por namespace pra limitar o consumo de cada equipe. Também planejo a coleta de métricas, logs e eventos.

Se a fila crescer, o OCR pode estar lento. Mas os eventos podem mostrar que faltou CPU até pra iniciar os Pods. Isso muda a decisão de quem atende o alerta.

Como verificar essas escolhas na instalação?

*Fim do áudio 03.*

## Áudio 04 — Instalação • 03:30

### 06:00–07:09 • Slide 8 — Rede e volumes na instalação

No Dia 1, o provedor provisiona o cluster e eu configuro os componentes sob responsabilidade da organização.

Confiro o acesso à API administrativa, a resolução de nomes pelo DNS e os certificados TLS. Pra validar a política de rede, faço dois testes. A chamada pelo Gateway precisa chegar à API. A tentativa de acesso direto por um Pod sem autorização precisa falhar.

No armazenamento, substituo o Pod do OCR. O novo emptyDir começa vazio, mas o PDF original precisa continuar acessível.

Se houver disco persistente, gravo um arquivo e monto o mesmo volume em outro Pod pra comparar o conteúdo. Também verifico a criptografia e excluo um PVC de teste pra conferir a política de retenção.

E como o Kubernetes identifica falhas nas aplicações?

### 07:09–08:23 • Slide 9 — Sondas e permissões

As três sondas que vimos em aula respondem a três perguntas.

A aplicação já terminou de iniciar? A startupProbe dá tempo pro modelo carregar, evitando reinícios prematuros.

Está pronta pra receber requisições? Se a readinessProbe falhar, o Service deixa de encaminhar novas requisições pra essa réplica.

E a aplicação continua funcionando ou travou? A livenessProbe faz essa verificação periodicamente. Se as falhas consecutivas atingirem o limite configurado, o Kubernetes pode reiniciar o contêiner.

Pra avaliar o dimensionamento, comparo o tempo de resposta e os erros da consulta com o OCR parado e depois sobrecarregado.

Nas permissões, verifico se o perfil Restricted bloqueia um Pod configurado pra executar como root. E testo se o suporte consegue consultar Pods só no namespace autorizado, sem ler Secrets.

E durante uma atualização, como manter a consulta disponível?

### 08:23–09:30 • Slide 10 — Atualização gradual e alertas

No desenho, temos três réplicas da API. Por que aparece uma quarta?

Na atualização gradual, o RollingUpdate, configuro dois parâmetros do Deployment.

Quantas réplicas a mais posso criar? Com maxSurge igual a um, posso iniciar uma extra. Preciso reservar espaço pra ela.

Quantas posso deixar indisponíveis durante a troca? Com maxUnavailable igual a zero, a primeira réplica antiga só sai quando a nova estiver disponível.

Antes de implantar, automatizo a rejeição de imagens não aprovadas, senhas expostas e rotas sem TLS.

Em homologação, testo as quotas e simulo uma falha. Confiro se o evento foi registrado, se a métrica mostrou o reinício e se o alerta chegou ao responsável sem expor dados da petição.

Com o ambiente validado, passo à manutenção.

*Fim do áudio 04.*

## Áudio 05 — Manutenção e escalabilidade • 02:40

### 09:30–11:00 • Slide 11 — Revisão da rede e recuperação dos volumes

Na manutenção, acompanho os IPs livres e reviso as rotas e as NetworkPolicies. Como as permissões se somam, retirar uma regra pode deixar o acesso aberto por outra. Por isso, repito os testes de bloqueio. Depois de renovar certificados, verifico também o envio de logs e backups.

Nos volumes, acompanho o espaço livre, identifico discos sem uso e testo a restauração, inclusive após a troca de chaves.

Como saber se a recuperação foi satisfatória? Olha a linha do tempo.

Quanto de informação posso perder? Essa é a pergunta do RPO. A cópia é das nove e cinquenta e a falha ocorreu às dez. A perda potencial de dez minutos ficou dentro do limite de quinze.

Quanto tempo posso ficar fora do ar? Essa é a pergunta do RTO. A meta era uma hora, mas o serviço só voltou às onze e meia. Eu investigaria esses trinta minutos de atraso e repetiria o teste.

E se a demanda crescer?

### 11:00–12:10 • Slide 12 — Escalabilidade e revisão dos acessos

O HPA ajusta a quantidade de réplicas entre um mínimo e um máximo. Dentro desses limites, com quarenta tarefas na fila e uma meta de cinco por réplica, ele pode solicitar oito.

Mas essas oito cabem nos nós? Cada réplica solicita duas unidades de CPU e só há doze livres. Considerando apenas CPU, cabem seis.

Se duas ficarem pendentes, consulto os eventos de agendamento. Confirmada a falta de CPU, verifico se o escalador de nós pode ampliar o cluster. O HPA ajusta as réplicas. O escalador de nós ajusta a capacidade.

As necessidades de acesso também mudam. Reviso as regras de RBAC, revogo vínculos desnecessários e confiro a auditoria e as exceções ao Restricted.

E quando chegar a hora de atualizar o ambiente?

*Fim do áudio 05.*

## Áudio 06 — Atualizações e reversão • 01:20

### 12:10–13:30 • Slide 13 — Atualização dos nós e reversão

Antes de atualizar o Kubernetes, confirmo com o provedor quem atualiza os nós e quais versões são aceitas. Verifico a compatibilidade dos componentes de rede e armazenamento. Ensaio a mudança em homologação.

Como fazer a manutenção do nó A? Configuro o PodDisruptionBudget, ou PDB, com um mínimo de duas réplicas disponíveis. Assim, durante a drenagem planejada, posso retirar uma das três. Espero a terceira voltar antes de avançar pro próximo nó. Se os erros aumentarem, pauso a operação.

Também reavalio as imagens implantadas. Se uma nova versão da aplicação falhar, como volto à anterior?

Com GitOps, registro a reversão no Git. Lembra daquele conceito de reconciliação? O controlador compara o ambiente com o estado declarado no Git e tenta corrigir a diferença. Eu confiro a versão em execução e testo a consulta.

Vamos reunir essas decisões na matriz.

*Fim do áudio 06.*

## Áudio 07 — Síntese e encerramento • 01:30

### 13:30–13:54 • Slide 14 — Síntese das três fases

Aqui estão os seis assuntos nas três fases. Veja a linha de armazenamento. No desenho, defino o acesso e a retenção. Na instalação, testo o volume e o descarte. Na manutenção, verifico se consigo restaurar os dados.

Voltando às duas perguntas iniciais.

### 13:54–14:41 • Slide 15 — Resposta às duas perguntas

Se o OCR parar, ainda consigo consultar o protocolo? Sim, se o protocolo já estiver registrado, a consulta dispensar o OCR e a API e o banco continuarem disponíveis.

E como o Kubernetes contribui? Com Deployments independentes, réplicas distribuídas entre zonas, recursos dimensionados por carga e sondas bem configuradas. Eu verificaria o resultado com o OCR parado e sob carga.

A triagem jurídica foi o exemplo. Em outras aplicações, vale o mesmo raciocínio. Cada decisão de desenho precisa de um teste na instalação e de acompanhamento na manutenção.

### 14:41–15:00 • Slide 16 — Fontes e encerramento

Professor Fernando, suas aulas foram a base das minhas escolhas. Complementei o estudo com a bibliografia da disciplina e a documentação técnica. Os números nos slides remetem às referências do trabalho escrito.

Muito obrigado, professor!

*Fim do áudio 07.*
