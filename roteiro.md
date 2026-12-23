# Boas práticas de Kubernetes • roteiro individual

Use a fala como referência para explicar com suas palavras. As indicações em itálico e as fontes são para consulta. Os 15 minutos incluem as pausas e a leitura visual dos diagramas.

### 00:00–00:25 • Slide 1 — Apresentação e objetivo

*Apresente o objetivo e faça uma pausa antes do exemplo.*

Olá, professor Fernando. Eu sou o Christiano Henrique Carrilho Lopes da Silva.

Nesta atividade final, vou apresentar e justificar boas práticas de Kubernetes em nuvem pública, considerando as três fases propostas na disciplina. São elas o desenho, a instalação e a manutenção do ambiente.

*[Trabalho escrito · Seção 1.1 · p. 6](proposta.pdf#page=7)*

*Fontes para consulta (1, 2, 3)*

### 00:25–01:30 • Slide 2 — Triagem de petições jurídicas já apresentadas

*Percorra as quatro caixas. Volte ao protocolo e faça uma pausa entre as duas perguntas.*

Pra ilustrar essas escolhas, trouxe um exemplo inspirado no meu trabalho na Procuradoria-Geral do Estado de Mato Grosso do Sul, a PGE/MS. Lá existe a perspectiva de desenvolver uma solução para processar petições jurídicas. A partir disso, imaginei este cenário.

O sistema recebe uma petição em PDF e emite um protocolo. Em seguida, um serviço de reconhecimento óptico de caracteres, o OCR, extrai o texto. Com esse texto, um modelo de inteligência artificial sugere uma classificação, que passa por revisão humana.

Agora, imagine que, logo depois da emissão do protocolo, o OCR fique indisponível. Será que eu ainda consigo consultar esse protocolo?

E quais boas práticas de desenho, instalação e manutenção do ambiente Kubernetes podem contribuir pra manter essa consulta disponível?

*[Trabalho escrito · Seção 1.2 · Figura 1 · p. 7](proposta.pdf#page=8)*

*Fontes para consulta (1, 2, 3)*

### 01:30–02:25 • Slide 3 — Por que usar Kubernetes gerenciado?

*Aponte primeiro para o provedor e depois para a equipe.*

Pra começar a responder, precisei definir onde aplicar essas práticas. Escolhi um serviço gerenciado de Kubernetes em nuvem pública por dois motivos. Posso ajustar a capacidade conforme o volume de petições e reduzir o trabalho de operação da equipe.

O Kubernetes é de código aberto. O que eu contrato é a operação do plano de controle, que coordena o cluster. Quem atualiza os nós depende do contrato.

Já a equipe cuida das aplicações, dos acessos e da proteção dos dados. Aqui, eu pressuponho autorização pra processar esses dados na nuvem.

Mas o que o Kubernetes consegue fazer automaticamente por nós?

*[Trabalho escrito · Seção 2.1 · p. 8](proposta.pdf#page=9)*

*Fontes para consulta (3, 9, 10, 11, 37)*

### 02:25–03:30 • Slide 4 — Estado desejado e reconciliação

*Siga a linha das réplicas, pause na pergunta e percorra as três fases.*

Imagine que eu configure três réplicas da API de consulta. Esse é o estado desejado. Se uma desaparecer, o estado atual passa a ser de duas.

O Kubernetes identifica essa diferença e tenta repor a réplica. Esse processo contínuo de comparar e corrigir é o que chamamos de reconciliação.

Mas, com as três de volta, consigo consultar o protocolo? Se todas precisarem chamar o OCR e ele estiver fora do ar, a consulta ainda vai falhar.

Por isso, no desenho, defino que a consulta deve funcionar sem o OCR. Na instalação, testo essa decisão com o OCR parado. Na manutenção, repito o teste depois das mudanças.

Como traduzir isso em escolhas de rede e armazenamento?

*[Trabalho escrito · Seção 2.2 · p. 8](proposta.pdf#page=9)*

*Fontes para consulta (2, 3, 4, 13, 14)*

### 03:30–04:45 • Slide 5 — Rede e armazenamento

*Siga o fluxo do Gateway até os pods. Compare o original com os temporários.*

Pra isso, defino como os serviços se comunicam e quais dados precisam sobreviver à troca de um pod. Planejo IPs pro crescimento do cluster e restrinjo o acesso à API administrativa. No Gateway, publico só as rotas de envio e consulta, com TLS até a aplicação.

Com NetworkPolicy, bloqueio por padrão e libero só o necessário. O OCR acessa a fila e os documentos. A API consulta o banco sem chamar o OCR.

Guardo o PDF original no repositório privado e as imagens temporárias num emptyDir. Se precisar de disco persistente, defino o que acontece ao excluir a solicitação de volume, o PVC. Com Retain, preservo o disco pra recuperação manual.

Agora, o TLS protege o transporte. E se o próprio PDF for malicioso?

*[Trabalho escrito · Seções 3.1 e 3.2 · Figura 1 na p. 7 · p. 10](proposta.pdf#page=11)*

*Fontes para consulta (4, 5, 6, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 29)*

### 04:45–05:55 • Slide 6 — Falha de zona e PDF malicioso

*Comece pelos perfis, suba até as permissões e termine nas três zonas.*

Se o PDF explorar uma falha no OCR, quero limitar o que o processo consegue fazer. Na aula de Segurança, vimos três perfis. O Privileged é o mais permissivo. O Baseline bloqueia o modo privilegiado, mas ainda permite executar como root.

Como o OCR pode trabalhar sem root, escolho o Restricted e aplico esse perfil pelo PSA, o controle de admissão de pods. Organizo as permissões por namespace e limito pelo RBAC o que cada equipe e conta de serviço pode fazer. O isolamento de rede exige políticas próprias.

Até aqui, tratei de segurança. E se a falha for na infraestrutura? Distribuo as três réplicas da API entre zonas pra que, se uma falhar, as outras duas sustentem a consulta. Com Deployments separados, dimensiono a API e o OCR individualmente e reduzo a disputa por CPU e memória.

*[Trabalho escrito · Seções 3.3 e 3.4 · Quadro 1 na p. 9 · p. 11](proposta.pdf#page=12)*

*Fontes para consulta (3, 4, 6, 15, 16, 17, 28, 29, 30, 31, 32, 42)*

### 05:55–07:00 • Slide 7 — Implantação e observabilidade

*Mostre o chart e depois siga os sinais de diagnóstico.*

Pra repetir a implantação, uso o mesmo pacote Helm em homologação e produção. O ConfigMap guarda configurações comuns, como o endereço do banco. A senha fica separada, fora do Git.

Também verifico a origem da imagem e as vulnerabilidades. O digest identifica exatamente a versão aprovada, mas não garante que ela seja segura.

E depois da implantação, como administrar o ambiente? Num cluster compartilhado, uso quotas por namespace pra evitar que uma equipe consuma toda a capacidade. Os rótulos indicam quem responde por cada aplicação.

Se a fila crescer, posso cruzar as métricas com os eventos dos pods. Talvez o OCR nem tenha iniciado por falta de CPU. Como verificar essas escolhas na instalação?

*[Trabalho escrito · Seções 3.5 e 3.6 · p. 12](proposta.pdf#page=13)*

*Fontes para consulta (1, 2, 4, 6, 7, 12, 22, 23, 33, 34, 35, 36, 37, 38, 39)*

### 07:00–08:10 • Slide 8 — Rede e volumes na instalação

*Mostre as duas origens e diferencie os testes de emptyDir e PVC.*

No Dia 1, solicito o cluster e configuro os grupos de nós sob minha responsabilidade. Verifico se há IPs suficientes e se apenas as origens autorizadas alcançam a API administrativa.

Confiro o DNS, valido os certificados e faço dois testes. A chamada pelo Gateway deve chegar à API. A de um pod sem autorização precisa falhar.

No armazenamento, substituo o pod do OCR. O novo emptyDir deve começar vazio e o PDF original precisa continuar acessível no repositório.

Se houver disco persistente, valido o driver CSI e a StorageClass. Gravo um arquivo de teste e monto o mesmo PVC em outro pod. Comparo o conteúdo pra confirmar que os dados foram preservados. Também excluo um PVC descartável pra validar a retenção e confiro a criptografia no provedor.

*[Trabalho escrito · Seções 4.1 e 4.2 · p. 13](proposta.pdf#page=14)*

*Fontes para consulta (5, 6, 10, 19, 20, 21, 23, 24, 25, 26, 27, 30)*

### 08:10–09:20 • Slide 9 — Sondas e permissões

*Leia a tabela por linha e destaque os dois testes de permissões.*

Como o Kubernetes distingue um processo que está iniciando de um que travou? Pra isso, configuro três sondas.

A startupProbe dá tempo pro modelo de classificação carregar. A readinessProbe indica se a réplica pode receber tráfego. Já a livenessProbe permite reiniciar um contêiner que travou, depois de falhas consecutivas.

A API precisa estar pronta pra responder mesmo sem o OCR. Por isso, consulto o mesmo protocolo com o OCR parado e depois sob carga. Comparo latência, erros, CPU e memória.

Nas permissões, ativo o perfil Restricted em modo de bloqueio e testo a rejeição de um pod que pede execução como root. E, pra validar o RBAC, confiro se o suporte só consegue consultar pods no namespace autorizado, sem ler os Secrets.

*[Trabalho escrito · Seções 4.3 e 4.4 · p. 14](proposta.pdf#page=15)*

*Fontes para consulta (4, 5, 6, 15, 16, 17, 29, 30, 31, 32, 35, 40, 41)*

### 09:20–10:30 • Slide 10 — Atualização gradual e alertas

*Mostre a quarta réplica e a primeira substituição. Termine no alerta.*

Se eu preciso de três réplicas da API, por que aparece uma quarta aqui?

No Deployment, eu configuro a atualização gradual com maxSurge igual a um. Isso permite iniciar uma réplica extra. Com maxUnavailable igual a zero, a troca deve preservar as três disponíveis. Pra isso, preciso prever espaço pra quarta.

Antes da implantação, verifico se a automação rejeita imagens não aprovadas, senhas no pacote Helm e rotas sem TLS. Depois, testo a consulta.

Em homologação, testo a rejeição de pedidos acima da quota e simulo uma falha de contêiner. Confiro se o evento foi registrado, se a métrica mostra o reinício e se o alerta chegou ao responsável. Também procuro um texto fictício da petição nos logs pra detectar vazamentos.

Com o ambiente validado, passo à manutenção.

*[Trabalho escrito · Seções 4.5 e 4.6 · Figura 2 · p. 15](proposta.pdf#page=16)*

*Fontes para consulta (4, 6, 7, 21, 22, 23, 35, 36, 38, 40, 42)*

### 10:30–11:36 • Slide 11 — Revisão da rede e recuperação dos volumes

*Mostre rede e volumes antes de percorrer os horários da restauração.*

Na manutenção, acompanho os IPs livres e reviso as rotas públicas e as NetworkPolicies. Como as permissões se somam, retirar uma regra pode deixar o acesso aberto por outra. Por isso, repito os testes de bloqueio e valido os certificados renovados, inclusive no envio de logs e backups.

Nos volumes, monitoro espaço livre, reviso discos sem uso e testo a restauração, inclusive depois da troca de chaves.

Veja o exemplo. A última cópia é das nove e cinquenta. A falha ocorre às dez. A perda potencial de dez minutos atende ao limite de quinze, o RPO.

Mas o serviço só voltou às onze e meia. Foram noventa minutos pra uma meta de sessenta, o RTO. Eu investigaria a demora e repetiria o teste.

*[Trabalho escrito · Seções 5.1 e 5.2 · p. 16](proposta.pdf#page=17)*

*Fontes para consulta (5, 6, 18, 19, 20, 21, 22, 25, 26, 30, 31, 43)*

### 11:36–12:37 • Slide 12 — Escalabilidade e revisão dos acessos

*Compare oito réplicas desejadas com o teto de seis por CPU. Termine nas permissões.*

Defino o mínimo e o máximo de réplicas pro HPA. Dentro desses limites, com quarenta tarefas na fila e uma meta de cinco por réplica, ele pode pedir oito.

Mas cada uma solicita duas unidades de CPU e os nós disponíveis só têm doze livres pra essa carga. Considerando apenas CPU, cabem no máximo seis.

Se duas ficarem pendentes, consulto os eventos de agendamento. Confirmada a falta de CPU, verifico se o escalador de nós pode ampliar o cluster, preservando a capacidade da API.

Assim como a demanda por recursos muda, as necessidades de acesso das equipes também mudam. Por isso, reviso as funções, revogo vínculos vencidos e confiro na auditoria quem acessou a plataforma. Uma exceção temporária ao Restricted ainda se justifica?

*[Trabalho escrito · Seções 5.3 e 5.4 · p. 17](proposta.pdf#page=18)*

*Fontes para consulta (6, 8, 17, 22, 29, 30, 31, 44, 45, 46, 47)*

### 12:37–13:30 • Slide 13 — Atualização dos nós e reversão

*Siga os nós de A a C. Mostre a condição de pausa e a reversão no Git.*

Antes de atualizar o Kubernetes, verifico com o provedor quem atualiza os nós, quais versões são aceitas e se os componentes de rede e armazenamento continuam compatíveis. Ensaio a mudança em homologação.

Aqui, enquanto o nó A é drenado, o PodDisruptionBudget exige pelo menos duas réplicas disponíveis nas remoções voluntárias. Espero a terceira voltar antes de avançar. Se aumentarem os erros, pauso a operação.

Reavalio também as imagens e reconstruo as que precisam de correção. E se a versão nova falhar? Como uso GitOps, registro a reversão no Git, confiro se o controlador aplicou a versão anterior e testo a consulta.

*[Trabalho escrito · Seções 5.5 e 5.6 · p. 18](proposta.pdf#page=19)*

*Fontes para consulta (4, 6, 7, 21, 22, 23, 35, 42, 48, 49, 50, 51)*

### 13:30–13:59 • Slide 14 — Síntese das três fases

*Percorra a linha de armazenamento da esquerda para a direita.*

Essa matriz reúne os seis assuntos nas três fases. Veja a linha de armazenamento. No desenho, defino o acesso ao volume e a retenção. Na instalação, testo a troca do pod e a exclusão de um PVC descartável. Na manutenção, verifico se consigo restaurar o volume. É assim que uma escolha se transforma em uma prática verificável.

*[Trabalho escrito · Seção 6 · Quadro 2 · p. 19](proposta.pdf#page=20)*

*Fontes para consulta (1, 2, 3, 4, 5, 6, 7, 8, 19, 23, 24, 25, 28, 29, 34, 38, 39, 40, 42, 44, 48, 49)*

### 13:59–14:39 • Slide 15 — Resposta às duas perguntas

*Retome o protocolo, as decisões no cluster e o teste final.*

E se o OCR parar, consigo consultar o protocolo? Sim, se o protocolo já estiver registrado e a API e o banco continuarem disponíveis.

A API lê o registro sem chamar o OCR. No Kubernetes, separo os Deployments, distribuo as réplicas por zonas e dimensiono os recursos de cada carga. A prontidão da API também independe do OCR. Pra conferir, eu testaria a consulta com o OCR parado e sob carga.

*[Trabalho escrito · Seção 7 · Retomada da seção 1.2 · p. 20](proposta.pdf#page=21)*

*Fontes para consulta (4, 5, 28, 29, 40, 42)*

### 14:39–15:00 • Slide 16 — Fontes e encerramento

*Mantenha as fontes visíveis até o fim da fala.*

Minha principal referência foi o material das aulas da disciplina, especialmente as de rede, armazenamento e segurança. Complementei com a bibliografia indicada e a documentação técnica. Os números nos slides remetem às referências do trabalho escrito. Obrigado, professor.

*[Trabalho escrito · Referências · p. 21–25](proposta.pdf#page=22)*

*Fontes para consulta (1, 2, 3, 4, 5, 6, 7, 8, 11, 12, 13, 15, 16, 21, 22, 23, 27, 29, 30, 31, 35, 38, 39, 50, 51)*
