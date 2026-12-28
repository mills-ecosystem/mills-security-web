# Mills JWT

Pacote `mills.security.web.jwt`. Perfil restrito de JWT em Moi com HS256 e cabeçalho fixo. A implementação é experimental e não passou por auditoria criptográfica independente.

```moi
let jwt = Jwt(keyBytes,"site","account")
let token = jwt.issue(payloadJson,nowSeconds)
let verified = jwt.verify(token,nowSeconds)
```

Configure uma chave aleatória de 32 a 4096 bytes fora do código e use um relógio confiável em segundos Unix. Não reutilize chaves entre aplicações. A chave fixa dos testes é pública. issue recebe JSON, limita a carga a 6.000 bytes e retorna string vazia em falha. verify limita a entrada a 8.192 bytes e retorna Option vazio em falha. O perfil requer o cabeçalho exato `{"alg":"HS256","typ":"JWT"}`, sem campos adicionais. A audiência deve ser uma string. iss, aud, sub e exp são obrigatórios. nbf e iat, quando presentes, são verificados. Datas são inteiros não negativos de até 12 dígitos. Não há tolerância de relógio, rotação, revogação ou suporte a outros algoritmos.

A assinatura é validada antes de interpretar o payload. A comparação percorre todos os 43 caracteres de assinatura. Não há garantia de tempo constante no código de máquina. O teste verifica um resultado HMAC independente, adulteração, expiração, audiência incorreta, duplicação de chave JSON e chave curta. Consulte [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html) e [RFC 7518](https://www.rfc-editor.org/rfc/rfc7518.html).

## Compilar e testar

Use o SDK Moil com a biblioteca padrão instalada. Este subpacote tem manifesto próprio e pode ser compilado sem o roteador ou a política de autenticação.

```sh
mkdir -p build
(cd tests && moil run Contracts.moi)
(cd compile && moil build Exports.moi --opt speed --emit-mon mills.security.web.jwt -o ../build/mills.security.web.jwt.mlbc)
```

[Licença Apache 2.0](LICENSE)

O microbenchmark em [Benchmark.moi](tests/Benchmark.moi) verifica o resultado de cada iteração em memória. Para medir a execução, compile em modo speed e cronometre o executável separadamente da compilação. Compare apenas execuções com o mesmo compilador, alvo e carga.
