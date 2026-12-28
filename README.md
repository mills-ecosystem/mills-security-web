# Mills Security Web

O pacote `mills.security.web` aplica políticas a rotas de [Mills Web](https://github.com/mills-ecosystem/mills-web) com autenticação por [mills.security.web.jwt](jwt/README.md). Mantenha os dois repositórios lado a lado para usar os caminhos de fontes do manifesto.

```moi
let security = WebSecurity(jwt,"https://shop.example",now,logger)
let router = Router().withLogger(logger)
let registered = router.on(
    HttpRoute.POST("/orders",security.protect("orders.write",orders)),
    HttpRoute.GET("/health",(request: HttpRequest) -> HttpResponse.Ok("ok"))
)
```

O handler protegido recebe `HttpRequest` e `Principal` e retorna `HttpResponse`. A rota de saúde deste exemplo é pública. A função now deve fornecer segundos Unix atuais em int64. Use um emissor, audiência e chave específicos da aplicação. Consulte [o exemplo executável](tests/Contracts.moi). A chave e o relógio do exemplo servem apenas para testes.

## Política

- Exige um cabeçalho Authorization com prefixo exato Bearer seguido de espaço ou o cookie __Host-session. Rejeita múltiplas autorizações e a presença simultânea de Authorization e qualquer Cookie.
- Para cookies fora de GET, HEAD e OPTIONS, exige um único Origin idêntico à origem HTTPS configurada. Configure uma origem fixa e confiável, sem barra final. Não faça mutações nos métodos dispensados. O transporte deve validar o host de destino e garantir HTTPS.
- Valida o JWT e exige correspondência exata de um escopo na string scope separada por espaços. Usa 400 para credenciais ambíguas, 401 para credencial inválida e 403 para origem ou escopo negados.
- protect aplica nosniff, no-referrer e, na ausência de Cache-Control, no-store. authorize fornece a decisão isolada para integração própria.
- O módulo não fornece rotação ou revogação de chaves, armazenamento de sessões, limitação de taxa ou configuração CORS. O JWT HS256 usado é experimental.

## Logs

Injete `moilang.library.logging.Logger` com o LogSink da aplicação. Autorizações usam DEBUG e recusas usam WARN. Os eventos têm identificadores fixos. Não incluem token, cookie, identidade ou conteúdo do pedido. Configure o mesmo logger em Router para registrar o código final da resposta.

Referências de implementação incluem [OWASP sobre CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) e [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750).

## Compilar e testar

```sh
set -e
mkdir -p build
(cd tests && for test in *.moi; do case "$test" in *Benchmark*) continue ;; esac; moil run "$test"; done)
(cd compile && moil build Exports.moi --opt speed --emit-mon mills.security.web -o ../build/mills.security.web.mlbc)
```

[Licença Apache 2.0](LICENSE)

## JWT isolado

Importe `mills.security.web.jwt.Jwt`. O código e o manifesto próprio ficam em [jwt](jwt/). Para usar apenas assinatura e verificação, aponte library.paths ao diretório jwt e siga as instruções desse subpacote. Não é necessário instalar o Mills Web nesse caso. Ao migrar do antigo repositório independente, atualize o import e remova o caminho antigo.
