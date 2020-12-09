## Problem Statement: 
We propose to augment Rego's type system to take into account the schemas for inputs and data documents. This will add precision to type checking and help prevent errors when writing Rego code. It will help users by rejecting erroneous code statically and helps in developer productivity. We adopt JsonSchema as the format for providing schemas.

This work entails the following steps:

1. Augmenting the OPA infrastructure to accept schemas in a variety of usage scenarios.
2. Transformation of JsonSchema to Rego Object types. JsonSchemas can be complex descriptions with references, definitions, conditionals, disjunction. They need to be resolved before being transformed to Rego types. We leverage an existing open-source code base for schema resolution.
3. Augmenting Rego with schema annotations on rules to address issue with schemas overloading. This happens when a rule can be applied to inputs having different schemas, or schemas that are parametrized by another schema (e.g. Kubernetes admission review that applies to resources of different types).
4. Augmenting OPA type checking to integrate Rego types obtained from JsonSchemas.

Our development branch: https://github.com/aavarghese/opa/tree/schemaSupport

## Usage Scenarios

We support various usage scenarios to accommodate different ways in which users may want to take advantage of this feature. When performing a query, the user always needs to upload input data. So the first scenario is to support uploading a schema together with that input. We support this by adding an additional flag `-s` to OPA `eval` and `run` (Sections 1 and 2 below) . We also support wrapping the schema in the same JSON object as input (Section 3).

Another supported usage scenario is to upload schemas as base documents using OPA's Data APIs. The schemas are then like any other base document and can be read from storage during type checking. In this scenario, the user relies on annotations in the Rego code to associate schemas with Rego expresions. This feature can be used to give a schema to input, as well as base data documents (Section 4).


#### 1. **OPA eval**

Added a new query argument to `eval` to support uploading of a single `input` schema json file 
(TODO: uploading a directory or zip file of input/data schemas)

`-s, --schema string                                 set schema file path`

ex: 
`"args": ["eval", "data.envoy.authz.allow", "-i", "example/envoy/input.json", "-d", "example/envoy/policy.rego", "-s", "example/envoy/input-schema.json" ]`

(TODO: Support adding input/data schema files into --bundle)

(TODO: Support uploading `data` schema json files via eval arg)

#### 2.  **OPA run (interactive)** (TODO)

Load `input` schema files into the REPL by passing them on the command line. Need to prefix the filepath for schema.

ex: 
`opa run example.rego repl.input:input.json repl.input.schema:input-schema.json`

(TODO: Support uploading `data` schema json files)

#### 3.  **OPA run (server)**

There are three ways of uploading `input/data` schema information when running OPA as a server:

##### i) Added a new query argument to `run` to support uploading of a single `input` schema json file 

(TODO: uploading a directory or zip file of schemas)

```
-S, --schema string                        set path of schema directory or file
```

ex: 
`"args": ["run", "--server", "--addr=localhost:8181", "--diagnostic-addr=0.0.0.0:8282", "--ignore=.*", "example/envoy/policy.rego", "--schema=example/envoy/input-schema.json" ] 
`

##### ii) Upload `data` schema files using Data REST APIs

```
http PUT localhost:8181/v1/data/somedata < pod.json
http PUT localhost:8181/v1/data/schemas/somedata < pod-schema.json
```

##### iii) Wrap `input` schema in the same JSON object as input 

```
{
    "input": {<value>},
    "schema": {<value>}
}
```

```
curl localhost:8181/v1/data/envoy/authz/allow -d @v1-data-inputWithSchema.json -H 'Content-Type: application/json'"
```

(TODO: Support adding schema files into --bundle)

#### 4. **OPA as GO library** 

(TODO) Note: should work as-is after all of above is supported, but needs testing

### II. Annotations for specifying schema information 

#### a. **Rule level schema annotation**

When a rule is annotated with `@rulesSchema={pathToDataDocuments}`, the schema(s) listed is/are processed and added to the type AST.

Both input and data doc schemas can be specified in the annotation by using appropriate prefixes.

```
@ruleSchema = input.request:data.schemas.io.k8s.admission.v1.pod
```
```
@ruleSchema = data.XYZ:data.schemas.ABC
```

Example:
```
package kubernetes.admission                                                # line 1

#@rulesSchema=input:data.schemas.admissionreview
deny[msg] {                                                                 # line 2
  input.request.kind.kind == "Pod"                                          # line 3
  image := input.request.object.spec.containers[_].image                    # line 4
  not startswith(image, "hooli.com/")                                       # line 5
  msg := sprintf("image '%v' comes from untrusted registry", [image])       # line 6
}
```

### III. Envoy use case

Envoy's input schema: https://github.com/aavarghese/opa/blob/schemaSupport/example/envoy/input-schema.json

Application pod from simple tutorial example (https://github.com/open-policy-agent/opa-envoy-plugin/blob/master/quick_start.yaml) was modified to use our built OPA image (with type checking) as sidecar with a `--schema` input argument, where the schema json file is loaded via a volume-mounted ConfigMap.

```        - name: opa-envoy
          image: avarghese23/opa:0.24.0-envoy-16
          securityContext:
            runAsUser: 1111
          volumeMounts:
            - readOnly: true
              mountPath: /policy
              name: opa-policy
            - readOnly: true
              mountPath: /schema
              name: opa-schema
            - readOnly: true
              mountPath: /config
              name: opa-envoy-config
          args:
            - "run"
            - "--server"
            - "--config-file=/config/config.yaml"
            - "--addr=localhost:8181"
            - "--schema=/schema/input-schema.json"
            - "--diagnostic-addr=0.0.0.0:8282"
            - "--ignore=.*"
            - "/policy/policy.rego"
```
```############################################################
# Example schema to type check the above policy
############################################################
apiVersion: v1
kind: ConfigMap
metadata:
  name: opa-schema
data:
  input-schema.json: |
    {
    "$schema": "http://json-schema.org/draft-07/schema",
    "$id": "http://example.com/example.json",
    "type": "object",
    "title": "The root schema",
    "description": "The root schema comprises the entire JSON document.",
    "properties": {
        "attributes": {
...
```

**TODO:** **"For production deployments, OPA Envoy recommends serving policy Bundles from a remote HTTP server." Hence, we will need to implement type checking support when schemas are part of a Bundle, instead of loading via a volume-mounted ConfigMap.**

### IV. Kubernetes use case [TODO]

We are using this example: https://github.com/aavarghese/opa/tree/schemaSupport/example/kubernetes

Our goal is to add type checking support for https://github.com/open-policy-agent/gatekeeper
Gatekeeper's admission review input schema: https://github.com/aavarghese/opa/blob/schemaSupport/example/kubernetes/admission-schema.json (source: ??)

Overloading of K8 resources: @ruleSchema annotation helps take care of this partially. More to say here....[TODO]

### V. JSON schema evaluation/compilation

Open source code being looked into for compiling JSON schemas and resolving schema properties:
1. https://github.com/xeipuuv/gojsonschema

List of JSON schema features that will be supported/resolved by this work will be documented here, as we learn more: https://github.com/aavarghese/opa/blob/schemaSupport/example/UnderstandingJSONSchema.md

## References:
1. Discussion from OPA community:- https://github.com/open-policy-agent/opa/issues/1449
2. Kubernetes JSON Schemas library:- https://github.com/instrumenta/kubernetes-json-schema
3. Envoy plugin example:- https://github.com/open-policy-agent/opa-envoy-plugin/blob/master/quick_start.yaml
4. User friendly HTTP client:- https://httpie.io/
4. JSON to JSON schema online tool:- https://jsonschema.net/