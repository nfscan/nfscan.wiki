## Chamadas da API pública no nfscan

Esta wiki foi criada para documentar as chamadas que o servidor do nfscan espera receber e quais respostas ele devolve para cada caso. Os métodos estão em ordem de chamada para facilitar o entendimento.

### POST /fe/taxreceipts/process/auth.action

Gera uma senha e um identificador de transação que deverá ser processado e guardado para as próximas requisições durante uma doação. Caso você esteja no ambiente de desenvolvimento a senha gerada será sempre ```PASS``` e qualquer valor que você enviar como contra senha (nas próximas requisições) ele aceitará prontamente, porém para ambiente de produção se faz necessário que você implemente um padrão de geração de senhas e contra senhas que somente seu servidor e app mobile sabem como entender/validar/processar alterando o este arquivo [aqui](https://github.com/nfscan/nfscan/blob/master/02-Sourcecode/nfscan-server/src/main/java/cc/nfscan/server/utils/SignatureUtils.java).

**Retorno**

```JSON
{
    "transactionId": "xxxxxxxxxxxxxxxxxx",
    "signature": "PASS"
}
```