---
title: Serviço de email SendGrid
description: Saiba mais sobre o serviço de email SendGrid para Adobe Commerce na infraestrutura em nuvem e como você pode testar sua configuração de DNS.
exl-id: 06236068-df32-468f-99ec-c379984be136
TQID: https://experienceleague.adobe.com/I4giHpOngkQ0KZYBXZoGJGBXLWme2fxE39uIOGnON-k
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 4297fbcec0f27e1be271f3b8d2d5cd8bf130a180
workflow-type: tm+mt
source-wordcount: '1816'
ht-degree: 0%
---
# Serviço de email SendGrid

O serviço de proxy SendGrid SMTP (Simple Mail Transfer Protocol) fornece autenticação de email de saída e serviços de monitoramento de reputação, incluindo suporte para:

* Todos os emails transacionais de saída
* Endereços IP dedicados
* Registro de domínio, assinaturas do DomainKeys Identified Mail (DKIM) para validação de domínio de email (somente para ambientes de preparo e produção profissionais)
* Registro de domínio personalizado (somente para Pro)
* Integração automatizada para ambientes de integração Starter e Pro. Os ambientes de produção e de preparo profissionais exigem provisionamento e configuração manuais durante o processo de provisionamento de hardware do IaaS (Infrastructure as a Service, infraestrutura como serviço)

O proxy SMTP SendGrid não se destina ao uso como um servidor de email de uso geral para receber emails de entrada ou para uso com campanhas de marketing por email. Se você planeja importar e enviar emails de boas-vindas para um grande número de clientes (por exemplo, 10.000 ou mais), divida a importação e o envio de email em vários dias. Essa prática ajuda a manter os limites de envio diários e protege a reputação do remetente.

>[!TIP]
>
>Para evitar problemas com a capacidade de entrega e a verificação de domínio, verifique a configuração do endereço de email de armazenamento no menu Admin (Lojas > Configuração > Geral). Desmarque **[!UICONTROL Use Default]** e substitua os valores padrão por um domínio que você possua. Os serviços de email públicos ou de domínio compartilhado, como gmail.com e outlook.com, não devem ser configurados como o endereço de email do remetente ao enviar emails pelo Sendgrid.

## Ativar ou desativar email

Você pode ativar ou desativar os emails de saída para cada ambiente do Cloud Console ou da linha de comando.

Por padrão, os emails de saída são ativados em ambientes de Produção e Preparo profissionais. No entanto, [!UICONTROL Outgoing emails] pode parecer desabilitado nas configurações do ambiente até que você defina a propriedade `enable_smtp` por meio da [linha de comando](outgoing-emails.md#enable-emails-in-the-cli) ou do [Console da Nuvem](outgoing-emails.md#enable-emails-in-the-cloud-console). Você pode permitir que emails de saída para ambientes de integração e de preparo enviem emails de autenticação de dois fatores ou redefinam senhas para usuários do projeto na nuvem. Consulte [Configurar emails para teste](outgoing-emails.md).

Se os emails de saída precisarem ser desativados ou reativados nos ambientes de Produção Pro ou de Preparo, você poderá enviar um [tíquete de Suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).

>[!TIP]
>
>A atualização do valor da propriedade [!UICONTROL enable_smtp] pela [linha de comando](outgoing-emails.md#enable-emails-in-the-cli) também altera o valor da configuração [!UICONTROL Enable outgoing emails] deste ambiente no [Cloud Console](outgoing-emails.md#enable-emails-in-the-cloud-console).

## Painel SendGrid

Todos os projetos na nuvem são gerenciados em uma conta central, portanto, somente o Suporte tem acesso ao painel SendGrid. O SendGrid não fornece recursos de restrição de subconta.

Para examinar os logs de atividades quanto ao status da entrega ou uma lista de endereços de email rejeitados, rejeitados ou bloqueados, [envie um tíquete de Suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket). A equipe de Suporte **não pode** recuperar logs de atividades com mais de 30 dias.

Se possível, inclua as seguintes informações na solicitação:

* o endereço ou endereços de email afetados
* o período em questão (somente nos últimos 30 dias)
* o assunto do email

Para gerenciar suas configurações de entrega de email com mais eficiência, use seu próprio [servidor SMTP ou provedor de serviços de entrega de email](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/communications/email-communications). Para acompanhar a pilha do Cloud Service de perto, você também pode se inscrever para sua própria conta de serviço SendGrid.

>[!IMPORTANT]
>
>Se você usa sua própria conta do SendGrid, é necessário gerenciá-la de maneira independente e lidar com os problemas diretamente com o SendGrid, em vez de usar o Suporte do Adobe.
>
>Para habilitar seu serviço SendGrid proprietário ou atualizar uma Chave de API existente, [envie um tíquete de Suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket) e inclua a Chave de API da sua conta SendGrid.

## Email identificado do DomainKeys (DKIM)

O DKIM é uma tecnologia de autenticação de email que permite aos Provedores de Serviços de Internet (ISPs) identificar endereços de remetente legítimos e falsos, uma técnica comumente usada em phishing e fraudes por email. O DKIM depende de um proprietário de domínio que gerencia os registros DNS. Ao usar o DKIM, o servidor do remetente usa uma chave privada para assinar as mensagens. Além disso, o proprietário do domínio adiciona um registro DKIM, que é um registro `TXT` modificado, aos registros DNS do domínio do remetente. Este registro `TXT` contém uma chave pública que os servidores de email do destinatário usam para verificar a assinatura de uma mensagem. O procedimento de criptografia de chave pública do DKIM permite que os recipients verifiquem a autenticidade de um remetente. Consulte [Explicação dos Registros do DKIM](https://docs.sendgrid.com/ui/account-and-settings/dkim-records).

>[!WARNING]
>
>As assinaturas do SendGrid DKIM e o suporte à autenticação de domínio estão disponíveis apenas nos ambientes de Produção e Preparo para projetos Pro. Eles não são compatíveis com ambientes iniciais.
>
>Por causa disso, emails transacionais enviados de ambientes Iniciantes têm mais probabilidade de ser marcados como spam, pois não podem ser totalmente autenticados.  Em ambientes Pro, habilitar o DKIM autentica seu domínio de envio, o que melhora significativamente a capacidade de entrega de emails e reduz a chance de as mensagens serem filtradas como spam.
>
>Para melhorar a taxa de delivery de mensagens, atualize de Starter para Pro ou use seu próprio servidor SMTP ou provedor de serviços de delivery de email. Consulte [Configurar conexões de email](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/communications/email-communications) no _guia de Sistemas de Administração_.

### Autenticação de remetente e domínio

Para permitir que o SendGrid envie emails transacionais em seu nome de ambientes de Produção Pro ou de Preparo, defina as configurações de DNS para incluir as três entradas de DNS do subdomínio SendGrid. Cada conta SendGrid recebe um registro `TXT` exclusivo, usado para autenticar emails de saída.

>[!TIP]
>
>Certifique-se de configurar os **[!UICONTROL SEndereços de email de armazenamento]** com o domínio adequado em **[!UICONTROL Stores > Configuration > General > Store Email Addresses]**. A autenticação de domínio é executada no endereço de email do remetente. Se a configuração padrão (`example.com`) estiver definida, o Sendgrid bloqueará os emails de `example.com`.

**Para habilitar a autenticação de domínio**:

1. Para solicitar a habilitação do DKIM para um domínio específico (**ambientes de Preparo e Produção Pro somente**), envie um [tíquete de suporte](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket).
1. Em seguida, atualize sua configuração de DNS com os registros `TXT` e `CNAME` fornecidos a você no tíquete de suporte.

**Exemplo de registro `TXT` com ID de conta**:

```text
v=spf1 include:u17504801.wl.sendgrid.net -all
```

**Exemplo `CNAME` registros**:

| Domínio | Aponta para | Tipo de registro |
| ---------- | ---------- | ------------- |
| em.emaildomain.com | uxxxxxx.wl.sendgrid.net | CNAME |
| s1._domainkey.emaildomain.com | s1.domainkey.uxxxxxx.wl.sendgrid.net | CNAME |
| s2._domainkey.emaildomain.com | s2.domainkey.uxxxxxx.wl.sendgrid.net | CNAME |

### Assinaturas do DKIM e segurança automatizada

Você pode escolher entre segurança automática e manual ao configurar um domínio autenticado. Se você escolher a segurança automatizada, o SendGrid gerenciará automaticamente seus registros DKIM e SPF. Quando você adiciona um novo endereço IP de envio dedicado à sua conta, o SendGrid atualiza as configurações de DNS e a assinatura do DKIM imediatamente. Se você desativar a segurança automática, será responsável por atualizar sua assinatura DKIM sempre que alterar seu domínio de envio.

**Exemplo de segurança automatizada habilitada**:

```text
subdomain.mydomain.com. | CNAME | uxxxxxx.wl.sendgrid.net
s1._domainkey.mydomain.com. | CNAME | s1.domainkey.uxxxxxx.wl.sendgrid.net
s2._domainkey.mydomain.com. | CNAME | s2.domainkey.uxxxxxx.wl.sendgrid.net
```

**Exemplo de segurança automatizada desabilitada**:

```text
me12345.mydomain.com | MX | mx.sendgrid.net
me12345.mydomain.com | TXT | v=spf1 include:sendgrid.net ~all
m1._mydomain.com | TXT | k=rsa; t=s; p=<public-key>
```

Após a configuração da autenticação de domínio, o SendGrid manipula automaticamente os registros SPF (Estrutura de Política de Segurança) e DKIM para você. Depois que SendGrid fornecer os registros `CNAME` para serem adicionados aos seus registros DNS, você poderá adicionar endereços IP dedicados e fazer outras atualizações de conta sem precisar gerenciar os registros SPF manualmente. Consulte [Segurança automatizada e sua assinatura do DKIM](https://www.twilio.com:443/docs/sendgrid/ui/account-and-settings/dkim-records#automated-security-and-your-dkim-signature).

Para testar a configuração do DNS:

```
dig CNAME em.domain_name
dig CNAME s1._domainkey.domain_name
dig CNAME s2._domainkey.domain_name
```

## Limite de email transacional

O limite de email transacional se refere ao número de mensagens de email transacionais que você pode enviar de ambientes Pro em um período específico, como 12.000 emails por mês de ambientes não relacionados à produção. O limite foi projetado para proteger contra o envio de spam e possíveis danos à reputação do email.

Não há limites rígidos para o número de emails que podem ser enviados no ambiente de Produção, desde que a pontuação de reputação do envio de email seja de 95% ou superior. O número de emails devolvidos ou rejeitados e se os registros de spam baseados em DNS sinalizaram seu domínio como uma possível fonte de spam afetam a pontuação. Consulte [Emails não enviados quando os créditos do SendGrid forem excedidos no Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-25701) na _Base de Dados de Conhecimento de Suporte da Commerce_.

Cada nó da Web grava somente os emails enviados desse nó em seu próprio arquivo `/var/log/mail.log`. O arquivo não é agregado entre nós e não pode ser exportado para o New Relic, portanto, você deve verificar o arquivo `mail.log` diretamente em cada nó da Web.

**Para verificar se o máximo de créditos foi excedido**:

1. Na estação de trabalho local, altere para o diretório do projeto.

1. Use SSH para se conectar a cada nó da Web no ambiente.

   Use o comando a seguir para listar o URL SSH de cada nó e, em seguida, conecte-se a cada nó. Você também pode usar a opção `--instance` para selecionar um nó específico. Consulte [`environment:ssh`](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/dev-tools/cloud-cli/cloud-cli-reference#environmentssh) na referência à CLI da nuvem.

   ```bash
   magento-cloud ssh --all
   ```

1. Em cada nó da Web, verifique se há `authentication failed : Maximum credits exceeded` entradas no arquivo `/var/log/mail.log`.

   Se você vir quaisquer `authentication failed` entradas de log e a pontuação de reputação do envio de email for de 95% ou superior, [envie um tíquete de Suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) para solicitar um aumento de alocação de crédito.

>[!IMPORTANT]
>
>O arquivo `/var/log/mail.log` é um *log em execução* que não contém as últimas 24 horas de atividade de email. À medida que novas entradas são adicionadas, as entradas mais antigas são removidas do arquivo e não são arquivadas ou retidas. Verifique o arquivo `mail.log` em cada nó da Web assim que alguém relatar um email ausente ou não entregue. Não é possível exportar o arquivo `mail.log` para o New Relic.

### Reputação de envio de email

Uma reputação de envio de email é uma pontuação atribuída por um provedor de serviços de Internet (ISP) a uma empresa que envia mensagens de email. Quanto maior a pontuação, mais provável um ISP entregará mensagens na caixa de entrada de um recipient. Se a pontuação cair abaixo de um determinado nível, o ISP poderá rotear mensagens para a pasta de spam dos recipients ou rejeitar mensagens completamente. Vários fatores, como uma média de 30 dias de classificação de seus endereços IP em relação a outros endereços IP e a taxa de reclamação de spam, determinam a pontuação de reputação. Consulte [8 Maneiras de Verificar a Reputação do Envio de Emails](https://www.twilio.com/en-us/blog/insights/5-ways-check-sending-reputation).

### Listas de supressão de email

Uma lista de supressão de email bloqueia a entrega para endereços listados, ajudando a proteger a reputação e a capacidade de entrega do remetente. O SendGrid aplica a lista ao enviar emails de saída, mas não valida nem restringe domínios de destinatários durante o registro do cliente. O Adobe Commerce não tem um recurso integrado para impedir que os clientes criem contas com endereços de email de domínios específicos, portanto, a validação personalizada é necessária no processo de registro.

Para evitar que emails sejam enviados para a pasta de spam, siga o artigo de práticas recomendadas do Sendgrid, [Por que Meus Emails Estão Indo para o Spam?](https://www.twilio.com/en-us/blog/insights/10-tips-to-keep-email-out-of-the-spam-folder).

Se alguns destinatários não estiverem recebendo seus emails, você poderá [Enviar um tíquete de Suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket) para solicitar uma revisão das listas de supressão e remover destinatários, se necessário.

Para obter mais detalhes, consulte [O que é uma Lista de Supressão?](https://www.twilio.com/en-us/blog/insights/what-is-a-suppression-list)
