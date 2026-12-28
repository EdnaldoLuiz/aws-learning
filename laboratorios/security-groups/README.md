# Security Groups: comunicação entre servidor web e MySQL

## Objetivo, estado e execução

Permitir que o servidor web na subnet `10.10.0.0/24` se conecte ao banco de dados na subnet `10.10.2.0/24` via TCP/3306.

- Estado do roteiro: **em revisao**.
- Execução: laboratório guiado AWS, em 2026-12-28; o estudante confirmou o sucesso após corrigir a regra de entrada do banco. A validação não foi repetida independentemente.
- Evidência observada durante o diagnóstico: a entrada do banco permitia HTTP/80 a partir do grupo do servidor web, mas não MySQL/3306.

## Pré-requisitos e autorização

- Ambiente de laboratório AWS autorizado, com VPC, subnets, servidores e Security Groups existentes.
- Conhecimento introdutório de VPC, TCP e portas.
- Permissão para consultar e editar regras dos Security Groups do exercício.

## Recursos e custos

O exercício altera regras de recursos existentes. Security Groups não exigem criação de outra instância para este ajuste. Instâncias, bancos, endereços públicos e outros recursos do ambiente podem gerar custos conforme a configuração e a conta. Confirme o escopo e as condições do laboratório antes de provisionar recursos.

## Conceitos

Inbound (entrada) e outbound (saída) são relativos ao recurso/interface de rede associado ao Security Group, não ao nome do serviço, à VPC inteira ou ao sentido de entrada na Internet.

```mermaid
flowchart TD
    W["Web Server — 10.10.0.0/24"]
    O["WebServerSecurityGroup — outbound TCP 3306"]
    I["DbServerSecurityGroup — inbound TCP 3306"]
    D["DB Server — 10.10.2.0/24"]
    W --> O --> I --> D
    D -. "Resposta da conexão permitida" .-> W
```

Quando o servidor web inicia uma conexão, a saída do seu grupo e a entrada do grupo do banco devem permitir essa comunicação. O destino TCP é a porta 3306; a origem TCP do cliente normalmente é uma porta efêmera.

Os Security Groups são **stateful**: o tráfego de resposta a uma conexão autorizada é permitido automaticamente, independentemente de regras explícitas para o sentido de retorno. Se o banco iniciar uma conexão nova e independente com o servidor web, a saída do banco e a entrada do servidor web devem permitir essa nova conexão.

| Controle | Escopo | Responsabilidade |
| --- | --- | --- |
| Route table | Subnet associada | Escolher o caminho do tráfego |
| Security Group | Recurso/interface associado | Permitir tráfego; stateful |
| Network ACL | Subnet associada | Permitir ou negar tráfego nos dois sentidos; stateless |

Uma referência a outro Security Group permite tráfego de/para interfaces associadas ao grupo referenciado nas condições suportadas; não copia suas regras nem concede permissões de aplicação.

## Passos

1. No console EC2, abra **Security Groups** e identifique os grupos realmente associados aos dois servidores.
2. Em **WebServerSecurityGroup**, verifique as regras de saída: TCP 3306 com destino **DbServerSecurityGroup**. Se uma regra já permite toda a saída IPv4, ela também cobre esse fluxo, embora seja mais ampla que o necessário.
3. Em **DbServerSecurityGroup**, abra **Inbound rules** e adicione uma regra do tipo **MYSQL/Aurora**, TCP 3306, com origem **WebServerSecurityGroup**. Se a regra HTTP/80 tiver sido criada equivocadamente para esse exercício, corrija-a ou remova-a somente se não atender outra necessidade.
4. Salve as regras e retorne ao validador.

Configuração mínima do fluxo iniciado pelo servidor web, além das outras dependências legítimas do ambiente:

| Grupo | Direção | Protocolo/porta | Origem ou destino |
| --- | --- | --- | --- |
| WebServerSecurityGroup | Outbound | TCP/3306 | DbServerSecurityGroup (destino) |
| DbServerSecurityGroup | Inbound | TCP/3306 | WebServerSecurityGroup (origem) |

Não libere a entrada MySQL para `0.0.0.0/0`. Preserve regras do ambiente que tenham finalidade legítima; não amplie permissões para contornar o diagnóstico.

## Resultado esperado e verificação

- O status do diagrama do laboratório deve mudar para **Connected**.
- A validação deve aceitar que o servidor web alcança o servidor do banco via TCP/3306.
- Resultado informado pelo estudante: a correção da entrada de HTTP/80 para MySQL/3306 resolveu o exercício.

Uma conexão TCP bem-sucedida não comprova, sozinha, autenticação ou autorização SQL. Se necessário, teste a autenticação com credenciais autorizadas, sem publicar senhas ou identificadores da conta.

## Problemas comuns

| Sintoma ou configuração | Diagnóstico |
| --- | --- |
| Entrada HTTP/80 no banco | Não permite TCP/3306 |
| Saída do web permitida, mas entrada do banco ausente | Permitir 3306 com origem no grupo web |
| Regra de saída MySQL no banco para o web | Não substitui a entrada do banco; desnecessária apenas para respostas |
| Ambas as regras corretas, mas ainda há timeout | Conferir grupos associados, IP/endpoint, rotas, NACLs (incluindo retorno efêmero), serviço escutando e firewall do sistema operacional |

## Limpeza seletiva

Remova somente regras incorretas adicionadas durante testes quando não houver outra finalidade autorizada. Encerre o laboratório conforme as instruções da plataforma; não exclua recursos compartilhados sem autorização. Não foram provisionados novos recursos para documentar este diagnóstico.

## Perguntas

1. Quem inicia a conexão MySQL: o servidor web ou o banco?
2. Por que é necessário liberar TCP 3306 na entrada do banco?
3. Uma nova conexão iniciada pelo banco é igual à resposta de uma conexão existente?
4. Qual é a diferença entre Security Group e NACL no tráfego de retorno?
5. Por que referenciar o grupo do servidor web é melhor que liberar a entrada MySQL para toda a Internet?

## Fontes e materiais relacionados

- [Security Groups — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Security Group rules — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [Network ACLs — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Amazon VPC](../../servicos/redes/vpc.md)

[Voltar ao índice de laboratórios](../README.md)
