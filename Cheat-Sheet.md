This page contains short code snippets that demonstrate usage of Pulumock. 
TODO: Create a builder, mocks things, build, assert.

All of the below except you to have a Fixture builder defined:
```
Fixture fixture = await TestBase.GetBaseFixtureBuilder()
  // Chain your mocks here before BuildAsync()
  .BuildAsync(async () => await CoreStack.DefineResourcesAsync());
```

For example:
```
Fixture fixture = await TestBase.GetBaseFixtureBuilder()
  .WithMockResource(new MockResourceBuilder<ResourceGroup>()
      .WithOutput(x => x.AzureApiVersion, "2021-04-01")
      .Build())
  .BuildAsync(async () => await CoreStack.DefineResourcesAsync());
```

## Arrange

### Stack Configuration

Pulumi programs that rely on [Stack Configuration](https://www.pulumi.com/docs/iac/concepts/config/) (e.g., `new Pulumi.Config("azure-native").Require("location")`) must ensure these values are mocked during test execution. By default, Pulumi retrieves configuration from the `PULUMI_CONFIG` environment variable, which must be set manually using a JSON structure: `{ "project:myvar": "myvalue" }`. Pulumock hides this complexity behind a fluent API, while still using the same underlying concepts internally.

**Note:** Since `PULUMI_CONFIG` is a global environment variable, tests that use mocked configuration *cannot safely run in parallel*. This *aligns with Pulumi’s own constraints*, as its test methods do not support parallel execution.

#### Adding or Updating

You can mock stack configuration values using the `WithMockStackConfiguration()` method. This allows you to specify a namespace, a colon-separated key, and a mocked value. You can use either a strongly typed namespace or a raw string, it doesn't really matter. If you provide the same key multiple times, the last value specified will override any previous ones.

Given this example configuration:
```
config:
  azure-native:location: "swedencentral"
  stackReferenceProjectName: "StackReference"
```

- You can mock the values in code using a namespace:
  ```
  .WithMockStackConfiguration(PulumiConfigurationNamespace.AzureNative, "location", "swedencentral")
  .WithMockStackConfiguration(PulumiConfigurationNamespace.Default, "stackReferenceOrgName", "hoolit")
  ```

- Or by using raw string keys, which have to include the namespace as a raw string:
  ```
  .WithMockStackConfiguration("azure-native:location", "swedencentral")
  .WithMockStackConfiguration("project:stackReferenceOrgName", "hoolit")
  ```

#### Removing

To remove a mocked configuration entry, use the `WithoutMockStackConfiguration()` method. This can be useful when reusing a base `FixtureBuilder` and modifying configuration for specific test cases.

- Using a namespace:
  ```
  .WithoutMockStackConfiguration(PulumiConfigurationNamespace.AzureNative, "location")
  ```

- Or without a namespace:
  ```
  .WithoutMockStackConfiguration("azure-native:location")
  ```

You can also clear the entire mocked configuration object with the `ClearMockStackConfigurations` method:
```
.ClearMockStackConfigurations()
```

### Stack Reference

When testing Pulumi programs that rely on [Stack References](https://www.pulumi.com/docs/iac/concepts/stacks/#stackreferences), you must mock those references to ensure the test can run without accessing real stacks.

#### Adding or Updating

Use the `.WithMockStackReference()` method to add or update a mock stack reference. This method takes a `MockStackReferenceBuilder`, which allows you to define mocked outputs by chaining `.WithOutput()` and finalize the setup with `.Build()`.

You identify the stack reference by its fully qualified name: `org/project/stack`. If the same reference is added multiple times, the last one will override the previous definition.

For example, mocking a reference to the `acme/vault/dev` stack that provides a `keyVaultUri` for use in the Pulumi program under test:
```
.WithMockStackReference(new MockStackReferenceBuilder("acme/vault/dev")
    .WithOutput("keyVaultUri", "https://mocked.vault.azure.net/")
    .Build())
```

If you want to run the same test against different stacks, you can pass the stack name through `TestOptions` and mock the corresponding stack reference dynamically.
```
[Theory]
[InlineData("dev")]
[InlineData("prod")]
public async Task Test(string stackName)
...
.WithMockStackReference(new MockStackReferenceBuilder($"acme/vault/{stackName}")
    .WithOutput("keyVaultUri", "https://mocked.vault.azure.net/")
    .Build())
.BuildAsync(async () => await ..., new TestOptions { IsPreview = false, StackName = stackName });

...
```

#### Removing

To remove a mock stack reference, use `.WithoutMockStackReference()` and provide the fully qualified reference name:
```
.WithoutMockStackReference("acme/vault/dev")
```

### Resource

[https://www.pulumi.com/docs/iac/concepts/resources/](Resources) come in many forms in Pulumi: CustomResource is a cloud resource managed by a provider such as Azure or AWS, a ComponentResource is a logical grouping of multiple CustomResources. StackReference is also considered a CustomResource. However, when saying Resource, we refer to a CustomResource.

Since unit tests remove any communication with external resource providers, we have to mock the [Outputs](https://www.pulumi.com/docs/iac/concepts/inputs-outputs/#outputs) from these resources. Since these outputs are passed as inputs to other resources in the dependency graph. We also have to consider that some Inputs are implicitly returned as the Output, and any conflicts here have to be resolved where the mocked Output is 

#### Adding or Updating

#### Removing

### ComponentResource

### Call (Provider Function)

## Act

Uses the "dev" stack by default. But can be overridden with `new TestOptions { IsPreview = false, StackName = stackName }`

Stack, ComponentResource, CustomResource

## Assert

### Resource
Resources, stack references, and component resources are all types of resources and are available in the StackResources. Additional info is available in EnrichedStackResources

### ComponentResource

Parent-child

### Call

### Stack Output