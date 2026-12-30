# Ativação e Implantação

O módulo de automação de certificados do AnyDB é baseado em「tabelas de estado do banco de dados + gatilhos SQL + varredura agendada + tempo de execução de funções」para realizar a emissão e a renovação automatizadas de ponta a ponta, gravando os certificados em `anydb.tls_cert_store` para carregamento a quente sem reinicialização no serviço de e-mail e no banco de dados.

O código-fonte do módulo está localizado em `proto/cert/`, e todo o estado do fluxo é persistido em tabelas do banco de dados, sem dependência de memória para salvar o estado das tarefas, permitindo recuperação automática após reinicialização do processo.

## Componentes e Dependências

- `pg_cron`: após habilitar `cron.nt`, use tarefas agendadas para despertar periodicamente a varredura completa (`worker:///cert/scan`).
- Tempo de execução de funções: habilitar `worker.nt`, implantar as funções de automação de certificados e vinculá-las ao banco de dados.
- Interface DNS de domínios: suporta leitura, escrita e limpeza automáticas de registros `TXT` de verificação `DNS-01` do ACME por meio das APIs de DNS em nuvem da Alibaba Cloud, Huawei Cloud e Tencent Cloud.

## Etapas de Implantação

1. Importe os scripts de inicialização localizados em `proto/cert/sql/` no banco de dados de destino (criação de tabelas, funções de estado, gatilhos e tarefas de varredura agendada).
   - Os gatilhos despertam as funções por meio de `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` e `anydb.invoke('/cert/alert')`; consulte [Gatilhos chamam funções](../fn/trigger.md) para mais detalhes.
   - O script de tarefa agendada `50_cron.sql` registra uma tarefa de varredura por minuto:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Implante as funções de automação de certificados (`proto/cert/package/worker/`), garantindo que o caminho utilizado por `anydb.invoke` esteja mapeado para a mesma entrada de função e configurando as chaves de função conforme [Ativação e Implantação](../fn/provision.md) (as credenciais de DNS em nuvem e a chave da conta ACME são armazenadas com criptografia por envelope e não são incluídas no pacote de código).
3. Registre nos estados `cert.*` os domínios que exigem gestão automatizada de certificados e as contas DNS correspondentes.

`proto/cert/deploy.js` já encapsula o fluxo de importação SQL e implantação de funções descrito acima e pode ser usado diretamente como referência para a entrada de implantação automatizada.

## Máquina de Estados de Emissão e Limpeza

- Emissão de certificados: percorre sequencialmente a criação do pedido, a espera da entrada em vigor do desafio DNS, a consulta periódica do pedido ACME, o envio do CSR e a salvaguarda do certificado; em caso de falha, entra em backoff exponencial e, esgotadas as tentativas, grava em `ops.err_log` e dispara a função de alerta.
- Limpeza de desafios DNS: ao expirar o registro de verificação, ele é automaticamente enfileirado para limpeza; antes de modificar o DNS, verifique o registro de propriedade para evitar a exclusão acidental de registros `TXT` não gerenciados por este sistema.

## Próximos Passos

- [Carregamento a quente e push para múltiplos destinos](./sync.md): entenda como os certificados são carregados a quente no serviço de e-mail e enviados para CDNs em nuvem ou destinos TCP.
- [Ativação de e-mail e verificação de domínio](../mail/provision.md): reutilize certificados TLS emitidos automaticamente no serviço de e-mail.
