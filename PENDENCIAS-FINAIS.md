# Decisões finais — Yuri Henrique e Gustavo Lina

**Conferência em 22/11:** Yuri autorizou a retomada completa. Dois workers
`t3a.medium`, Jenkins `t3a.small`, RDS e dependências estão em operação.
Smoke e 40 verificações reais passaram. O [registro de retomada](https://microserv-1.github.io/store-docs-a/aws-resume/)
contém evidências e commits dos serviços; o [site de A](https://microserv-1.github.io/store-docs-a/)
foi atualizado, publicado e conferido com HTTP 200. O build estrito e o
workflow Pages `45062281508` passaram no commit de documentação `2a21bf3`.
Consulta autenticada ao Jenkins preservado confirmou o deploy do build nº 4
(`SUCCESS`, `DEPLOY_EKS=true`, seis rollouts) e distinguiu o nº 5, somente
validação. Nenhum build novo foi disparado para essa conferência.

A pausa de 14/11 e a consulta de 18/11 são históricas. Nenhuma exclusão,
novo teste de carga ou publicação pública do Gateway foi executada. O
[roteiro da avaliação](https://microserv-1.github.io/store-docs-a/teacher-evaluation/)
está preparado; falta definir horário e forma de acesso. A API permanece
privada por ClusterIP. O túnel usado no aceite foi encerrado ao final.

## 1. AWS: retomada confirmada, acesso do professor pendente

Dois workers Ready, Jenkins healthy e sem modo quieto/fila, RDS available,
RabbitMQ com uma réplica saudável e seis APIs disponíveis no cluster.
O guard conferiu as três EC2 previstas, sem autoscaler de nós. Não é
monitoramento contínuo nem consulta de fatura. O HPA pode ajustar pods,
mas o teto do grupo de workers continua em dois.

Falta escolher demonstração ao vivo, identidade AWS individual restrita ou
URL HTTPS pública. Uma nova publicação pública precisa de plano de acesso,
estimativa de custo e autorização próprios; a retomada não a autoriza.
Pausar ou encerrar depois da avaliação também depende da decisão de Yuri.

| Opção | Consequência | Estimativa fixa futura |
|---|---|---:|
| Manter ligada (estado de 22/11) | Aplicação no EKS; abrir o acesso combinado com o avaliador | US$ 0,287/h; US$ 6,89/dia |
| Pausar workers, RDS e Jenkins | Aplicação indisponível; dados preservados e retomada necessária | Cerca de US$ 0,161/h; US$ 3,86/dia, estimativa conservadora |
| Encerrar definitivamente | Excluir infraestrutura e decidir/apagar dados, volumes e snapshots exclusivos | Exige auditoria de itens retidos; não prometer custo zero antes dela |

Valores não incluem variáveis nem descontam o gasto já acumulado do teto
adicional de US$ 20. Pausar não interrompe EKS/NAT/armazenamento. RDS parado
tem limite de sete dias e pode iniciar automaticamente. Encerrar não apaga
os repositórios, sites ou vídeos publicados no GitHub. O procedimento de
[encerramento](https://microserv-1.github.io/store-docs-a/aws-shutdown/) está
preparado; não foi executado.

## 2. Identificação acadêmica

Nomes informados e atualizados: **Yuri Henrique e Gustavo Lina**. Grupo e
edição acadêmica ainda não foram informados. Não inventar identificação nem
alterar autoria de commits antigos.

## 3. Vídeo e apresentação

O agente ajustou o vídeo curto para **1min56s, sem narração/faixa de áudio**,
conforme pedido de Yuri, com os nomes e os resultados reais. Ele não registra
participação oral; a defesa individual continua sendo dos alunos.

Os vídeos técnicos de cluster/HPA ficam separados, para não ultrapassar o
limite de 1–2 minutos do vídeo curto. Slides são os sete quadros de apoio
(objetivo, arquitetura, fluxo, gargalos, resultados e conclusão) já presentes
no vídeo. A exigência de um arquivo separado PowerPoint/PDF não foi confirmada;
não apresentá-la como requisito acadêmico comprovado. O material e roteiro
de apoio à apresentação estão preparados.

## 4. AWS Pricing Calculator

A estimativa rastreável já existe: US$ 209,54 por 730h e US$ 20,67 por 72h
futuras, antes de variáveis, com tarifas arquivadas em 13/11. Falta o
link/exportação emitido pelo Calculator. Isso não comprova saldo no teto
original de US$ 20, nem desconta os gastos anteriores da infraestrutura.
Yuri pediu o passo a passo para preencher manualmente; ele está nos
[parâmetros preparados](https://microserv-1.github.io/store-docs-a/calculator-inputs/).
Fornecer o link/exportação depois de preencher. Não é preciso criar recursos
AWS ou manter a aplicação ligada para usar o Calculator. As ferramentas
locais de controle do navegador falharam; não há exportação oficial criada.

## 5. Documentação de Gustavo

Na consulta de 22/11, o último commit remoto de `store-docs-b` ainda era
`f241aa2cf8d385098e604f4920f3f5fee33ef544`, de 12/11. Gustavo deve atualizar
seu próprio site com a implantação real,
máquinas menores e evidências da rodada final. As instruções resumidas estão
em [FECHAMENTO-PESSOA-B.md](FECHAMENTO-PESSOA-B.md). Não é necessária mudança
de código em Product, Order ou Exchange conforme os testes atuais. A não
publica commits nos repositórios de B.

## 6. Conferências acadêmicas e humanas

- Confirmar pesos da rubrica, contratos originais e horário do Blackboard.
- Confirmar se Kind é aceito no item local e se a API precisa de URL pública
  independente; o acesso atual é privado por port-forward, sem ALB.
- Cada pessoa executar/revisar um cenário do colega e registrar pessoa,
  data, commits e resultado real. Ensaio de defesa com os pontos preparados.
- Conferir o acesso do avaliador aos repositórios privados e links públicos.
- Cada integrante enviar seu próprio site no Blackboard e guardar recibo.

## Resposta única sugerida

```text
Grupo e edição:
Calculator: link/exportação após preencher
Rubrica, URL pública e Kind: confirmação ou pendências
```

O agente cuida da publicação e dos ajustes autorizados. Nenhuma revisão,
participação humana, confirmação acadêmica ou submissão é registrada antes
de acontecer.
