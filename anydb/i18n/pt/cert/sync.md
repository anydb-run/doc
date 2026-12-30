# Recarregamento dinâmico e distribuição para múltiplos endpoints

Após a emissão ou renovação de um certificado, o AnyDB distribui automaticamente o certificado para os serviços internos e os nós de borda externos, evitando a cópia manual da chave privada ou a reinicialização dos processos em produção.

## Integração com reinicialização zero para o serviço de e-mail

O serviço de e-mail do AnyDB (`465` com TLS implícito e `587` com STARTTLS explícito) lê diretamente da tabela de sistema `anydb.tls_cert_store` os certificados e chaves privadas armazenados de forma criptografada:

- Após o fluxo de automação de certificados concluir a emissão ou renovação, o certificado mais recente é gravado em `anydb.tls_cert_store`.
- Ao detectar a atualização da versão do certificado, o serviço de e-mail executa recarregamento dinâmico automaticamente, sem interrupção das conexões ativas nem necessidade de reiniciar o processo.
- Para gravar certificados manualmente ou via pipeline externo, também é possível chamar a interface da porta de administração `POST /api/v1/tls-cert/upsert` (funções SQL criptografadas serão fornecidas em versões futuras; consulte [Divisão do plano de controle e tokens](../deploy/control.md)).

## Vinculação a CDN na nuvem e distribuição via TCP

- Vinculação de CDN: ao adicionar ou atualizar um certificado, os gatilhos geram tarefas da nova geração para todas as vinculações de CDN ativas, com sincronização automática de certificados e limpeza diária de certificados expirados na nuvem, compatível com CDN / ESA da Alibaba Cloud, SaaS da Cloudflare e EdgeOne da Tencent Cloud.
- Distribuição via TCP: suporta o envio de certificados para endpoints externos configurados; ao ativar um destino ou atualizar um certificado, o gatilho `anydb.invoke('/cert/push')` dispara automaticamente o fluxo de distribuição.

## Alertas e solução de problemas

- Quando as tentativas de repetição das tarefas de emissão, distribuição ou limpeza diária se esgotam, o evento é gravado em `ops.err_log` e o gatilho `anydb.invoke('/cert/alert')` desperta a função de alerta para enviar a notificação.
- Se a função estiver temporariamente indisponível, a tarefa de varredura agendada `cert-scan` já registrada assume automaticamente as tarefas pendentes após a recuperação da função.
- Falhas relacionadas à própria entrega do gatilho ou registros de fusível anti-ciclo podem ser consultados em `anydb.trigger_error`, conforme descrito em [Gatilhos que invocam funções](../fn/trigger.md).

## Próximos passos

- [Ativação e implantação](./provision.md): revise as etapas de implantação da tabela de estado de certificados, gatilhos e tarefas agendadas.
- [Ativação de e-mail e verificação de domínio](../mail/provision.md): utilize os certificados de domínio já automaticamente provisionados para habilitar o envio e o recebimento de mensagens com criptografia.
