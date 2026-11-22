# Ajustes necessários na documentação de B

Não foi identificada necessidade de mudar código em Product, Order ou
Exchange no aceite EKS: os seis serviços passaram em 40 verificações reais.
Nenhum arquivo ou commit foi criado por A nos seus três microsserviços.

Versões testadas: Product `c40bec1`, Order `a97fe55`, Exchange `ea580c5`.
Release de deploy da raiz em 13/11: `6617d8774baabe5943b9cbf4ec2e9a257edf3a97`.
Essa é a release executada pelo Jenkins, não o HEAD atual da documentação.

## Atualizar no seu store-docs-b

1. **status.md / deploy.md:** EKS, RDS e Jenkins remoto foram executados com
   sucesso em 13/11/2026. Marcar os registros antigos como históricos.
2. **operations.md:** a implantação real usa dois workers `t3a.medium`,
   Jenkins `t3a.small`, RDS `db.t4g.small` Single-AZ com 20 GiB, Redis/RabbitMQ
   no cluster e acesso por port-forward, sem ALB. Corrigir as classes antigas.
3. **Evidências:** vincular os registros abaixo. O aceite atual comprovou
   cache HIT/BYPASS/invalidação e replay idempotente; não transferir ganhos de
   benchmarks antigos para esta rodada ou para commits diferentes.
4. **Entrega individual:** depois de produzidos, vincular apresentação e
   vídeos, registrar revisão cruzada e enviar seu próprio site no Blackboard.
   HPA EKS, vídeo técnico e vídeo curto sem narração estão publicados. Defesa
   e registro de participação/revisão humana continuam sendo dos alunos.

Referências prontas para compartilhar por link:

- [Deploy e pendências](https://microserv-1.github.io/store-docs-a/closure/).
- [Aceite real no EKS](https://microserv-1.github.io/store-docs-a/evidence/2026-11-13-eks/business-integration.json).
- [Custos da infraestrutura real](https://microserv-1.github.io/store-docs-a/operations/).
- [Carga, HPA e vídeo técnico EKS](https://microserv-1.github.io/store-docs-a/eks-load/).

Publique apenas seus próprios commits. Não é necessário refazer os serviços.
O teto adicional compartilhado é US$ 20: não iniciar carga/builds/recursos na
AWS sem alinhar com Yuri; a configuração ligada custa cerca de US$ 0,287/h
mais variáveis. Não parar ou excluir recursos sem combinar a avaliação.

Redução de máquinas já validada com novo aceite de 40 verificações: [evidências e limites](https://microserv-1.github.io/store-docs-a/right-sizing/). O teste HPA de 13/11 foi nas máquinas grandes; não atribuir seus números às menores. Nenhuma mudança de código em B é necessária.

Rodada de 14/11 nas máquinas menores: o aceite de 40 verificações passou;
negócio com 1/4/8 usuários por 60s resultou em 127/508/976 requisições, zero
erros e p95 de 416/414/434 ms. O login com quatro usuários/120s resultou em
540 respostas 200, zero erros e p95 de 1.156 ms. Vincular o [relatório desta
rodada](https://microserv-1.github.io/store-docs-a/final-validation/) na sua
documentação, preservando contexto e versões. Não é medição de SLA mensal.

O agente também produziu o [vídeo curto de 1min56s](https://microserv-1.github.io/store-docs-a/project-video/),
ajustado para ficar sem narração conforme preferência de Yuri. Nomes informados:
Yuri Henrique e Gustavo Lina. Vincular a versão atual no seu site.

Yuri autorizou a pausa da AWS em 14/11 e a retomada completa em 22/11.
Na retomada, smoke e 40 verificações passaram nos mesmos commits de B;
dois workers, Jenkins, RDS e dependências voltaram. Não houve nova carga,
build ou deploy de imagem. O Gateway continua privado, sem URL pública.
Vincular o [registro atual de retomada](https://microserv-1.github.io/store-docs-a/aws-resume/)
e preservar a [pausa histórica](https://microserv-1.github.io/store-docs-a/aws-pause/)
sem apresentar o ambiente como continuamente disponível.

Consulta remota de 22/11: seu site ainda estava no commit
`f241aa2cf8d385098e604f4920f3f5fee33ef544`, de 12/11. Este pedido é apenas
para atualizar documentação e links com seus próprios commits; não há
correção de código solicitada para Product, Order ou Exchange.
