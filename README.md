# AWS-Cloudformation
Repositório organizado contendo anotações e insights AWS Cloudformation.
O AWS CloudFormation é uma ferramenta essencial para gerenciar a infraestrutura como código (IaC) na AWS. Ter um repositório dedicado para isso é a melhor maneira de consolidar seu aprendizado.

AWS CloudFormation
O AWS CloudFormation permite que você modele, provisione e gerencie recursos da AWS de forma unificada, usando um template em formato JSON ou YAML.

Implementando sua Primeira Stack Simples
O Template define o estado final desejado de sua infraestrutura. Nossa primeira Stack será simples, focando na criação de um único recurso: um bucket S3.

Stacks de Firewall (Infraestrutura de Segurança)
Em CloudFormation, o conceito de "Firewall" geralmente se refere a regras de controle de tráfego (ingress/egress) aplicadas a recursos como EC2, Load Balancers ou aplicações Web (via WAF).

Criando uma Stack de Serviço Completo
Para mostrar o poder do CloudFormation, combinamos vários recursos (VPC, Subnets, Security Group e EC2) em uma única Stack. Essa abordagem garante que todos os componentes do serviço sejam provisionados e gerenciados em sincronia.
