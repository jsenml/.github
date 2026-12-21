<h1 align="center">JSenML</h1>

<p align="center">
  <b>SenML for Java.</b> Parse sensor data, resolve it, validate it, ship it.
</p>

<p align="center">
  <a href="https://jsenml.github.io">Documentation</a> ·
  <a href="https://jsenml.github.io/docs/getting-started">Getting started</a> ·
  <a href="https://central.sonatype.com/namespace/io.github.jsenml">Maven Central</a> ·
  <a href="https://www.rfc-editor.org/rfc/rfc8428">RFC 8428</a>
</p>

JSenML reads, writes and validates SenML ([RFC 8428](https://www.rfc-editor.org/rfc/rfc8428)), the compact format IoT
devices use to report measurements. It fits into the JSON library or Spring Boot setup you already have.

```java
@RestController
@RequestMapping("/senml/packs")
public class PackController {

    @PostMapping(consumes = {SenmlJsonCodec.MEDIA_TYPE, SenmlCborCodec.MEDIA_TYPE})
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void add(@RequestBody SenmlPack pack) {
        store.add(pack.resolve());
    }
}

@RestControllerAdvice
public class SenmlExceptionHandler {

    @ExceptionHandler(SenmlViolationException.class)
    public ProblemDetail handle(SenmlViolationException e) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, e.getMessage());
        problem.setProperty("violations", e.getViolations());
        return problem;
    }
}
```

A device posts a pack as SenML JSON or CBOR, `resolve()` expands and validates it, and a pack that breaks the rules gets
a `400` with a `violations` list, one entry per problem with the index of its record.

## Repositories

| Repository | What it is |
|---|---|
| [jsenml-spring](https://github.com/jsenml/jsenml-spring) | Spring Boot integration: mappers, HTTP converters and OpenAPI schemas |
| [jsenml-api](https://github.com/jsenml/jsenml-api) | The model: immutable packs and records, resolution and validation |
| [jsenml-facade](https://github.com/jsenml/jsenml-facade) | `SenmlJson` and `SenmlCbor` entry points for JSON and CBOR |
| [jsenml-jackson](https://github.com/jsenml/jsenml-jackson) | Jackson backends |
| [jsenml-gson](https://github.com/jsenml/jsenml-gson) | Gson backend |

## Where to start

| You use | Add |
|---|---|
| Spring Boot | `io.github.jsenml:jsenml-spring-boot-starter` |
| Jackson | `io.github.jsenml:jsenml-json-jackson` |
| Gson | `io.github.jsenml:jsenml-json-gson` |
| Just the model | `io.github.jsenml:jsenml-api` |

Then follow [Getting started](https://jsenml.github.io/docs/getting-started), or see how to
[plug SenML into your `JsonMapper` or `Gson`](https://jsenml.github.io/docs/plug-into-jsonmapper-and-gson).

All projects are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
