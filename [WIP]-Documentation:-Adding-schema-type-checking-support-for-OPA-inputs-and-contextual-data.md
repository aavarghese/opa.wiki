# New type-checking support for OPA/Rego

## Problem Statement: 
Writing policies in Rego is error-prone due to subtle nuances of its semantics and its high-level nature. Rego developers can inadvertently write vacuous policies (for which every input data passes), or inconsistent ones (for which no input passes). This new feature will augment the existing gradual type system in Rego by taking into account the schemas of input and data (base documents). This helps Rego give back more precise warnings to users, and can highlight errors in the code when type checking fails.

This work entails the following steps:

1. Augmenting the OPA infrastructure to accept a directory of schemas in various use cases.
2. Transformation of JsonSchema (the input format for schemas) to Rego types. JsonSchemas can be complex descriptions with references, definitions, conditionals, disjunction. They need to be resolved before being transformed to Rego types. We plan to leverage existing open-source code bases for schema resolution.
3. Augmenting Rego with schema annotations on rules to address issue with schemas overloading.
4. Augmenting OPA type checking to integrate Rego types obtained from JsonSchemas.

## References:
1. Discussion from OPA community:- https://github.com/open-policy-agent/opa/issues/1449
2. Kubernetes Json Schemas library:- https://github.com/instrumenta/kubernetes-json-schema
3. Envoy plugin example:- https://github.com/open-policy-agent/opa-envoy-plugin/blob/master/quick_start.yaml