Pulumock is built around a few core components that make it easier to mock resources, run the Pulumi program in test mode, and write assertions.

## Components

Pulumock's architecture is centered around two primary components: `FixtureBuilder` and `Fixture`. The `FixtureBuilder` is responsible for configuring and running tests, while the resulting `Fixture` provides enriched insights into the created resources to be asserted on.

### FixtureBuilder

`FixtureBuilder` is the main entry point for setting up Pulumock-based tests. It simplifies and abstracts the complexity of Pulumi's testing framework by handling:

- **Mocking Resources, Calls and Configuration:** Wraps the Pulumi `IMocks` interface to mock resource creation and function calls using a fluent API. Also provides a fluent way of mocking stack configuration, which currently [lacks an API in the official Pulumi repository](https://github.com/pulumi/pulumi/issues/4472).
- **Test Execution:** Internally invokes `Deployment.TestAsync` to run the Pulumi program in test mode, allowing resource definitions to be evaluated without performing actual deployments.
- **Data Enrichment:** Collects detailed information (e.g., raw input properties) not available through Pulumi’s default testing features.

`FixtureBuilder` uses the Builder pattern and fluent method chaining (`With...()`, `Without...()`) to add, override, or remove mocks. It supports reuse across test methods and classes, with the latest configuration taking precedence.

It also offers strong typing via lambda expressions (`x => x.Property`), allowing developers to define mocks using actual .NET resource types instead of schema token strings and property names.

### Fixture

Once configured, calling `.Build()` on the `FixtureBuilder` executes the test and returns a `Fixture` object that can be asserted on. This object contains:

- **Resources:** All resources created during the test.
- **Registered Outputs:** Declared outputs from the Pulumi component under test (e.g., `Stack` or `ComponentResource`).
- **Enriched Resources:** Additional metadata such as raw input values.
- **Enriched Calls:** Detailed metadata of function calls, including inputs and outputs.

## Mocking 
Instead of writing multiple `IMocks` implementations for different test scenarios and dealing with all the related boilerplate, Pulumock abstracts this away through fluent method chaining on the `FixtureBuilder`. 

This approach enables flexible reuse of mocks, letting you configure them dynamically for each test case as needed. Additionally, it eliminates the need to find and manage schema details manually and allows developers to define mocks using native .NET types.

Without Pulumock:
```
public class Mocks : IMocks
{
  public Task<(string? id, object state)> NewResourceAsync(MockResourceArgs args)
  {
    // ...
    if (string.Equals("azure-native:resources:ResourceGroup", args.Type, StringComparison.Ordinal))
    {
        outputs.Add("azureApiVersion", "2021-04-01");
    }
    // ...
  }
}
```

With Pulumock:
```
new FixtureBuilder()
  .WithMockResource(new MockResourceBuilder<ResourceGroup>()
      .WithOutput(x => x.AzureApiVersion, "2021-04-01")
      .Build())
```

### Inputs and Outputs

By default, Pulumock automatically generates an id for each mocked resource and also mocks the required physical name Output (`name`).

In Pulumi, if a property is defined as both an Input and an Output in the provider schema, the Input is implicitly returned as the Output. Pulumock supports this behavior out of the box during testing, you don't need to configure anything manually. When both Inputs and mocked Outputs provide values for the same property, Pulumock ensures that the mocked Output takes precedence. This is handled by the `OutputMerger`, which merges Inputs and Outputs, including performing a deep merge on nested structures. This works for both resources and calls. 

## Test Execution
By calling `.Build()` or `BuildAsync()` on the FixtureBuilder and passing in the method that defines your stack resources, Pulumi runs the program in test mode and returns a `Fixture` object. In this approach, you get a single `Fixture` object containing all relevant details about the run.

Without Pulumock:
```
(ImmutableArray<Resource> Resources, IDictionary<string, object?> StackOutputs) result = await Deployment.TestAsync(
  new Mocks(), // The IMocks implementation,
  async () => await CoreStack.DefineResourcesAsync());
```

With Pulumock:
```
Fixture fixture = await new FixtureBuilder()
  .WithMockResource(new MockResourceBuilder<ResourceGroup>()
      .WithOutput(x => x.AzureApiVersion, "2021-04-01")
      .Build())
  .BuildAsync(async () => await CoreStack.DefineResourcesAsync());
```

## Assertions

Pulumock makes assertions easier by offering extension methods that let you query resources and their properties using type-safe filtering and lambda expressions.

Without Pulumock:
```
var resourceGroups = result.Resources
  .OfType<ResourceGroup>()
  .ToImmutableArray();
        
var resourceGroupsLocations = await Task.WhenAll(
  resourceGroups.Select(x => OutputUtilities.GetValueAsync(x.Location))
);

resourceGroupsLocations.ShouldAllBe(x => x.Equals("swedencentral"));
```

With Pulumock:
```
var resourceGroups = fixture.Resources.GetMany<ResourceGroup>();
var resourceGroupsLocations = await resourceGroups.GetManyValuesAsync(x => x.Location);

resourceGroupsLocations.ShouldAllBe(x => x.Equals("swedencentral"));
```