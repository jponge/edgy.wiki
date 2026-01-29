# Roadmap

## Iteration 1

Theme: focus on the programmatic API and common patterns for a edge service to provide foundations.

- [x] Handle regexp-based + parameter-based routings (and inject the named captures in UriTemplate)
- [x] Make sure query parameters are propagated
- [x] Add more request and response transformers (including the tricky case of body transformers)
- [x] Handle and test HTTPS origins
- [x] Handle dynamic origin selectors (e.g., `stork://` URLs), and 
- [x] Add a few fault-tolerance request transformers (e.g., circuit breaker, in-memory rate limiter)
- [x] Add a content length capping for requests and responses

## Iteration 2

Theme: is this going in the right direction?

- [ ] Clean up the code
- [ ] Run a few Hyperfoil tests and assess improvement areas
- [ ] Is this a good enough foundation around `vertx-http-proxy`, or do we need to revisit some fundamental choices?

## Iteration 3

Theme: expose a configuration-based model (recommendation: users should use YAML Quarkus config, not properties...)

- [ ] Explore observability / metrics for that extension
- [ ] Implement `DynamicRoutingConfigurationProvider` (the processor logic is already in place to inject only if needed, and `EdgyRoutes` is runtime configuration)
- [ ] Define transformer and predicate factories with a CDI name so they can be config-referenced (e.g., use a `remove-header` request transformer, etc) and `DynamicRoutingConfigurationProvider` can be injected all of them. Maybe use a stereotype annotation for such factories?

## Iteration 4

Theme: towards 0.1.0 

- [ ] Clean up the code
- [ ] Define and adopt definite package names
- [ ] Check Quarkus extension metadata
- [ ] Run a few Hyperfoil tests and assess improvement areas
- [ ] Evaluate the path to Quarkiverse
