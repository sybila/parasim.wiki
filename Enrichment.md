The Parasim Core provides you the [`Enrichment`](https://github.com/sybila/parasim/blob/master/core/src/main/java/org/sybila/parasim/core/extension/enrichment/api/Enrichment.java) object which allows you to enrich instances using [`Enricher`](https://github.com/sybila/parasim/blob/master/core/src/main/java/org/sybila/parasim/core/extension/enrichment/spi/Enricher.java) service.

When `enrichment.enrich(instance)` or `enrichment.resolve(method, context)` are invoked, all suitable enrichers are called.

Type of your enricher has to be parametrized by type you want to enrich. E.g.

    public class ComputationEnricher implements Enricher<Computation> {
        ...
    }

Of course you have to register the enricher in your [loadable extension](https://github.com/sybila/parasim/wiki/Descriptor-Loader):

    builder.service(Enricher.class, ComputationEnricher.class);

### Default Enrichers

Default enricher are already registered services which are called whenever the enrichment is used.

#### Providing Enricher

This enricher bind fields annotated by [`@Provide`](https://github.com/sybila/parasim/blob/master/core/src/main/java/org/sybila/parasim/core/annotations/Provide.java) annotation to the given context.

#### Injecting Enricher

This enricher tries to inject values resolved by the given context to the fields annotated [`@Inject`](https://github.com/sybila/parasim/blob/master/core/src/main/java/org/sybila/parasim/core/annotations/Inject.java) annotation to the given context. It also tries to resolve method parameters.
