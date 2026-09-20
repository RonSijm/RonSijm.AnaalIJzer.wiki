<!-- Generated from RonSijm.AnaalIJzer repository docs. Do not edit in the wiki; edit docs/ and let the publish-wiki workflow sync it. -->

## ASP.NET Core example pack

AnaalIjzer does not need an ASP.NET Core dependency to enforce many useful Web API rules. Roslyn resolves the symbols in your application; the ordinary matcher and policy vocabulary can then select facts such as `[ApiController]`, `ControllerBase`, action parameters, public return types, and direct method calls.

The runnable [`Example.AspNetCore`](https://github.com/RonSijm/RonSijm.AnaalIJzer/blob/main/Examples/Scenarios/Example.AspNetCore/README.md) pack uses real `Microsoft.NET.Sdk.Web` projects to show four framework-neutral rules:

| Project | Rule demonstrated | Intended finding |
| --- | --- | --- |
| [`LayerBoundaries`](https://github.com/RonSijm/RonSijm.AnaalIJzer/blob/main/Examples/Scenarios/Example.AspNetCore/Example.AspNetCore.LayerBoundaries/README.md) | `<Class withAttribute="ApiController" />` classifies endpoints, then ordinary layer edges keep controllers from injecting repositories directly. | `ARCH_DEP_001` |
| [`ModelBindingNames`](https://github.com/RonSijm/RonSijm.AnaalIJzer/blob/main/Examples/Scenarios/Example.AspNetCore/Example.AspNetCore.ModelBindingNames/README.md) | `RequireDeclarationNameMatchesType` protects selected honest-type action parameters from misleading names. | `ARCH_NAME_008` |
| [`OperationContracts`](https://github.com/RonSijm/RonSijm.AnaalIJzer/blob/main/Examples/Scenarios/Example.AspNetCore/Example.AspNetCore.OperationContracts/README.md) | An explicit `<Operations>` rule requires selected controller actions to directly invoke one application owner with a selected request and response shape. | `ARCH_OPCT_002` |
| [`ApiSurface`](https://github.com/RonSijm/RonSijm.AnaalIJzer/blob/main/Examples/Scenarios/Example.AspNetCore/Example.AspNetCore.ApiSurface/README.md) | `<ApiSurface>` prevents an endpoint from exposing `IQueryable<T>` even when ordinary dependency rules permit use of it. | `ARCH_API_001` |

For example, a controller layer can be classified solely from its real attribute:

```xml
<Layer name="Endpoint">
  <Class withAttribute="ApiController" />
</Layer>

<Layer name="Application">
  <Class endsWith="Service" />
</Layer>

<AllowedDependency from="Endpoint" to="Application" />
```

These rules examine explicit source semantics. They do **not** infer route templates, compare a `"{patientId}"` token to a parameter, discover minimal-API handlers from `MapGet`, inventory route groups, or compare source with generated OpenAPI. Those are genuinely ASP.NET-specific concerns and are deliberately outside this generic pack.

