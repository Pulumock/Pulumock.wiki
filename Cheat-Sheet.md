This page provides concise code snippets that demonstrate how to use Pulumock, from setting up a `FixtureBuilder`, configuring mocks, running the test, and asserting on the results.

## Arrange

You start by arranging your test using a `FixtureBuilder`, which acts as the container for defining your mocks. This includes stack configuration, stack references, resources, and function calls.

1. Define a `FixtureBuilder` anywhere in your test suite:
    ```csharp
    Fixture fixture = new FixtureBuilder()
      // Chain your mocks here
    ```

2. Add mocks by chaining configuration methods onto the `FixtureBuilder`. For example, to mock a `ResourceGroup` with a specific output:
    ```csharp
    var fixtureBuilder = new FixtureBuilder()
      .WithMockResource(new MockResourceBuilder<ResourceGroup>()
          .WithOutput(x => x.AzureApiVersion, "2021-04-01")
          .Build());
    ```

See the sections below for detailed examples on mocking specific components:

<details> 
<summary>Stack Configuration</summary>

### Stack Configuration

Pulumi programs that rely on [Stack Configuration](https://www.pulumi.com/docs/iac/concepts/config/) (e.g., `new Pulumi.Config("azure-native").Require("location")`) must ensure these values are mocked during test execution. By default, Pulumi retrieves configuration from the `PULUMI_CONFIG` environment variable, which must be set manually using a JSON structure: `{ "project:myvar": "myvalue" }`. Pulumock hides this complexity behind a fluent API, while still using the same underlying concepts internally.

**Note:** Since `PULUMI_CONFIG` is a global environment variable, tests that use mocked configuration *cannot safely run in parallel*. This *aligns with Pulumi’s own constraints*, as its test methods do not support parallel execution.

#### ➕ Adding

You can mock stack configuration values using the `WithMockStackConfiguration()` method. This allows you to specify a namespace, a colon-separated key, and a mocked value. You can use either a strongly typed namespace or a raw string, it doesn't really matter.

Given this example configuration:
```csharp
config:
  azure-native:location: "swedencentral"
  stackReferenceProjectName: "StackReference"
```

- You can mock the values in code using a namespace:
  ```csharp
  .WithMockStackConfiguration(PulumiConfigurationNamespace.AzureNative, "location", "swedencentral")
  .WithMockStackConfiguration(PulumiConfigurationNamespace.Default, "stackReferenceOrgName", "hoolit")
  ```

- Or by using raw string keys, which have to include the namespace as a raw string:
  ```csharp
  .WithMockStackConfiguration("azure-native:location", "swedencentral")
  .WithMockStackConfiguration("project:stackReferenceOrgName", "hoolit")
  ```

#### 🔄 Updating

The same methods used for adding are also used for updating. If the same key is provided multiple times, the most recent value will override the previous ones.

#### ➖ Removing

To remove a mocked configuration entry, use the `WithoutMockStackConfiguration()` method. This can be useful when reusing a base `FixtureBuilder` and modifying configuration for specific test cases.

- Using a namespace:
  ```csharp
  .WithoutMockStackConfiguration(PulumiConfigurationNamespace.AzureNative, "location")
  ```

- Or without a namespace:
  ```csharp
  .WithoutMockStackConfiguration("azure-native:location")
  ```

You can also clear the entire mocked configuration object with the `ClearMockStackConfigurations` method:
```csharp
.ClearMockStackConfigurations()
```

</details>

<details> 
<summary>Stack Reference</summary>

### Stack Reference

When testing Pulumi programs that rely on [Stack References](https://www.pulumi.com/docs/iac/concepts/stacks/#stackreferences), you must mock those references to ensure the test can run without accessing real stacks.

#### ➕ Adding

Use the `.WithMockStackReference()` method to add or update a mock stack reference. This method takes a `MockStackReference` that can be built using the `MockStackReferenceBuilder(fullyQualifiedStackName)`, where the stack reference is identified by its fully qualified name: `org/project/stack`. The builder allows you to define mocked outputs by chaining `.WithOutput()` and finalize the setup with `.Build()`.

For example, mocking a reference to the `acme/vault/dev` stack that provides a `keyVaultUri` for use in the Pulumi program under test:
```csharp
.WithMockStackReference(new MockStackReferenceBuilder("acme/vault/dev")
    .WithOutput("keyVaultUri", "https://mocked.vault.azure.net/")
    .Build())
```

If you want to run the same test against different stacks, you can pass the stack name through `TestOptions` and mock the corresponding stack reference dynamically.
```csharp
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

#### 🔄 Updating

The same methods used for adding are also used for updating. If the same stack reference (same fully qualified name) is mocked multiple times, the last one will override the previous definition.

#### ➖ Removing

To remove a mock stack reference, use `.WithoutMockStackReference()` and provide the fully qualified reference name:
```csharp
.WithoutMockStackReference("acme/vault/dev")
```

</details> 

<details> 
<summary>Resource</summary>

### Resource

In Pulumi, [resources](https://www.pulumi.com/docs/iac/concepts/resources/) come in various forms. A `CustomResource` represents a cloud resource managed by a provider such as Azure or AWS. A `ComponentResource` is a logical grouping of multiple resources. Even a `StackReference` is considered a resource, although it is mocked separately by Pulumock. 

Since unit tests bypass communication with real cloud providers, we need to mock the [Outputs](https://www.pulumi.com/docs/iac/concepts/inputs-outputs/#outputs) of these resources. This is essential because those outputs are often passed as inputs to other resources in the dependency graph, and some of those inputs may expect valid values.

#### ➕ Adding

To mock resources, use the `.WithMockResource()` method. It accepts a `MockResource` which can be built with the `MockResourceBuilder<T>(string? logicalName = null)`, where `T` is the type of resource you're mocking. You can optionally provide a [logical name](https://www.pulumi.com/docs/iac/concepts/resources/names/#logicalname) (the internal Pulumi identifier) to scope the mock to a specific resource instance, rather than applying it to all resources of that type. You define mocked outputs using `.WithOutput()` methods, which use lambda expressions to infer output property types. Finalize the mock by calling `.Build()`. 

- For example, mocking all `ResourceGroup` resources with `Location` and `AzureApiVersion` outputs:
  ```csharp
  .WithMockResource(new MockResourceBuilder<ResourceGroup>()
    .WithOutput(x => x.Location, "swedencentral")
    .WithOutput(x => x.AzureApiVersion, "2021-04-01")
    .Build())
  ```

- Mocking a specific `ResourceGroup` by its **logical name**:
  ```csharp
  .WithMockResource(new MockResourceBuilder<ResourceGroup>("rg-name")
    .WithOutput(x => x.Location, "swedencentral")
    .WithOutput(x => x.AzureApiVersion, "2021-04-01")
    .Build())
  ```

- You can also mock nested output properties. In the example below, we mock the `Properties` output of the `Vault` resource, which is of type `VaultPropertiesResponse`. Within that object, we set the value of the `VaultUri` property, which is a `string`.
  ```csharp
  .WithMockResource(new MockResourceBuilder<Vault>()
    .WithOutput<VaultPropertiesResponse, string>(
      x => x.Properties, 
      x => x.VaultUri, 
      "https://mocked.vault.azure.net/")
  ```

#### 🔄 Updating

The same methods used for adding are also used for updating. If multiple mocks are added for the same resource, the most recent one overrides the previous. However, named mocks (with logical names) cannot be overridden by non-named mocks, and vice versa.

#### ➖ Removing

To remove a resource mock, use `.WithoutMockResource()` and pass in a `MockResource` instance, which you can create using `MockResourceBuilder`.

- To remove all mocks for a given resource type:
  ```csharp
  .WithoutMockResource(new MockResourceBuilder<ResourceGroup>().Build())
  ```

- To remove a specific mock by resource type and logical name:
  ```csharp
  .WithoutMockResource(new MockResourceBuilder<ResourceGroup>("rg-name").Build())
  ```

</details> 

<details> 
<summary>Call</summary>

### Call

[Pulumi provider function calls](https://www.pulumi.com/docs/iac/concepts/resources/functions/) return outputs that other resources may depend on. These outputs must be mocked during testing.

#### ➕ Adding

Use `.WithMockCall()` to add or update a mock for a provider function call. This method takes a `MockCall` instance, which you build using `MockCallBuilder`. You define mocked outputs using `.WithOutput<T>()`, where `T` is the result type of the function call. Because the result type cannot be inferred automatically, you must explicitly pass it.

To finalize the mock, call either:

- `.Build(Type type)`: a typed version that uses the result class (e.g., typeof(GetRoleDefinition)), or
- `.Build(string token)`: a string-based fallback using the Pulumi function token (e.g., "azure-native:authorization:getRoleDefinition"). The string-based version is useful when type-to-token mapping isn't reliable due to naming inconsistencies in provider libraries.

- Example of a `GetRoleDefinition` call which outputs a `GetRoleDefinitionResult`, using the **Typed** variant.
  ```csharp
  .WithMockCall(new MockCallBuilder()
    .WithOutput<GetRoleDefinitionResult>(x => x.Id, "13a8e88e-f45f-432b-8b45-019997c19f27")
    .Build(typeof(GetRoleDefinition)))
  ```

- Same example using a **string token**:
  ```csharp
  .WithMockCall(new MockCallBuilder()
    .WithOutput<GetRoleDefinitionResult>(x => x.Id, "13a8e88e-f45f-432b-8b45-019997c19f27")
    .Build("azure-native:authorization:getRoleDefinition"))
  ```

Pulumock also supports nested Outputs:
```csharp
.WithMockCall(new MockCallBuilder()
  .WithOutput<GetRoleDefinitionResult, PermissionResponse, string>(
      x => x.Permissions, 
      p => p.Condition, 
      "condition")
  .Build(typeof(GetRoleDefinition)))
```

#### 🔄 Updating

The same methods used for adding are also used for updating. If multiple mocks are defined for the same call, the last one takes precedence. Pulumock also handles deduplication between typed and string-based mocks, treating them as equivalent when they refer to the same call.

#### ➖ Removing

To remove a mock for a function call, use `.WithoutMockCall()`. You can use either the **typed** or **string token** approach, and Pulumock will treat them interchangeably.

- ```csharp
  .WithoutMockCall(new MockCallBuilder().Build(typeof(GetRoleDefinition)))
  ```

- ```csharp
  .WithoutMockCall(new MockCallBuilder().Build("azure-native:authorization:getRoleDefinition"))
  ```

</details> 

## Act

Once all your mocks are arranged, you execute the test by calling `.Build()` or `.BuildAsync()` on the `FixtureBuilder`: 
```csharp
Fixture fixture = await new FixtureBuilder()
  // Your mocks here
  .BuildAsync(async () => await // Your resource creation function here);
```

Internally, this invokes `Deployment.TestAsync`, which runs the Pulumi program in test mode, evaluating your resource definitions without actually deploying them. Both methods return a `Fixture` object that captures the result of the run, which is then used for assertions. Test execution differs slightly depending on whether you're testing an entire `Stack` or a `ComponentResource`, see the sections below for further details:


<details> 
<summary>Stack Test</summary>

### Stack Test

To test an entire Pulumi stack, use the `.BuildAsync()` method:

```csharp
Fixture fixture = await new FixtureBuilder()
  // Your mocks here
  .BuildAsync(async () => await CoreStack.DefineResourcesAsync());
```

It accepts the following parameters:

- `createResourcesFunc`: A function that defines your stack resources. This is what gets passed to `Deployment.RunAsync()` in your Pulumi program, if you are using the modern syntax:
  ```csharp
  return await Deployment.RunAsync(async () => await CoreStack.DefineResourcesAsync());
  ```
- `testOptions` (optional): Use this to override default settings like `IsPreview` or `StackName`. 
  ```csharp
  .BuildAsync(async () => await CoreStack.DefineResourcesAsync(),
      new TestOptions { IsPreview = false, StackName = "prod" });
  ```
  - By default, Pulumock uses `IsPreview = false` and `StackName = "dev"`.

</details>

<details> 
<summary>ComponentResource Test</summary>

### ComponentResource Test

To test a `ComponentResource`, use the `.Build()` method:
```csharp
Fixture fixture = await new FixtureBuilder()
  // Your mocks here
  .Build(() =>
  {
      var componentResource = new MyVaultComponentResource("logical-name", new()
      {
         // Inputs
      });
                
      // Outputs
      return new Dictionary<string, object?>
      {
         { "keyVault", componentResource.KeyVault }
      };
  });
```

It accepts the following parameters:

- `createResourcesFunc`: an instance of the `ComponentResource` which creates other resources within it.
- `testOptions` (optional): Same usage as in stack tests.

</details>

## Assert

After test execution, Pulumock returns a `Fixture` object that contains detailed information about the test run, including created resources, function calls, and registered outputs:

- **Resources:** All resources created during the test.
- **Enriched Resources:** Additional metadata of resources, such as raw input values.
- **Enriched Calls:** Detailed metadata of function calls, including inputs and outputs.
- **Registered Outputs:** Declared outputs from the Pulumi component under test (e.g., `Stack` or `ComponentResource`).

Pulumock offers a range of extension methods to help you access test data and perform assertions, see the sections below for further details:

<details> 
<summary>Resources</summary>

### Resources

Resource (_CustomResource_, _ComponentResource_, and _StackReference_) instances, are accessible via the `Fixture.Resources` property. This contains the regular data provided by Pulumi, usually limited to Outputs. 
For more advanced inspection, `Fixture.EnrichedResources` provides additional metadata, such as raw Inputs.

The typical workflow involves retrieving a resource from the `Fixture` and extracting its Output values for assertions.

#### Retrieve resources

You can retrieve a resource either by type alone, by type and logical name, or fetch multiple resources of a given type.
Two access methods are available: `Require()` (throws if the resource is not found) and `Get()` (returns null if the resource is missing).

- Single by type:
    ```csharp
    ResourceGroup resourceGroup = fixture.Resources.Require<ResourceGroup>();
    ResourceGroup? resourceGroupNullable = fixture.Resources.Get<ResourceGroup>();
    ```
- Single by type and logical name:
    ```csharp
    ResourceGroup resourceGroup = fixture.Resources.Require<ResourceGroup>("rg-name");
    ResourceGroup? resourceGroupNullable = fixture.Resources.Get<ResourceGroup>("rg-name");
    ```
- Many by type:
    ```csharp
    ImmutableArray<ResourceGroup> resourceGroups = fixture.Resources.GetMany<ResourceGroup>();
    ```

#### Extract Outputs

After retrieving the resources, you can access their Output values: both plain and nested values, and values wrapped in `Output<T>`.

- Extracting a single value wrapped in `Output<T>` using `GetValueAsync()`:
  ```csharp
  ResourceGroup resourceGroup = fixture.Resources.Require<ResourceGroup>();
  string location = await resourceGroup.Location.GetValueAsync();
  ```

- Extracting many values from many resources:
  ```csharp
  ImmutableArray<ResourceGroup> resourceGroups = fixture.Resources.GetMany<ResourceGroup>();
  string[] locations = await resourceGroups.GetManyValuesAsync(x => x.Location);
  ```

#### Parent-Child

Pulumock also include methods for navigating parent-child relationships, which are common in `ComponentResource` setups:

- `.IsChildOf()`: checks if a resource is a child of another
- `.HasChildren()`: checks if a resource has any children

Example:
```
var componentResource = fixture.Resources.Require<KeyVaultWithSecretsComponentResource>();
var keyVault = fixture.Resources.Require<Vault>();
        
componentResource.HasChildren([keyVault]).ShouldBeTrue();
keyVault.IsChildOf(componentResource).ShouldBeTrue();
```

</details> 

<details> 
<summary>Enriched Resources</summary>

### Enriched Resources

Use `Fixture.EnrichedResources` to access additional metadata not available in `Fixture.Resources`. For example, you can use it to assert against the raw Input values passed to resources. The usage pattern is similar to what was previously shown, but the returned items are `EnrichedResource` instances, which have slightly different behavior compared to regular resources.

#### Retrieve resources

- Single by type:
    ```csharp
    EnrichedResource enrichedResourceGroup = fixture.EnrichedResources.Require<ResourceGroup>();
    EnrichedResource? enrichedResourceGroupNullable = fixture.EnrichedResources.Get<ResourceGroup>();
    ```
- Single by type and logical name:
    ```csharp
    EnrichedResource enrichedResourceGroup = fixture.EnrichedResources.Require<ResourceGroup>("rg-name");
    EnrichedResource? enrichedResourceGroupNullable = fixture.EnrichedResources.Get<ResourceGroup>("rg-name");
    ```
- Many by type:
    ```csharp
    ImmutableList<EnrichedResource> enrichedResourceGroups = fixture.EnrichedResources.GetMany<ResourceGroup>();
    ```

#### Extract Inputs

After retrieving enriched resources, you can access their input values. 

While Outputs are exposed directly on the Pulumi `Resource` type, Inputs are provided via a separate `ResourceArgs` type. For example, a `ResourceGroup` receives its Inputs through a `ResourceGroupArgs` object.
In Pulumock, these Inputs are available through the `EnrichedResource.Inputs` property as a plain dictionary which matches the structure of the corresponding `ResourceGroupArgs` type. To simplify working with this data, Pulumock includes a set of extension methods.

- Extracting a single Input value using `RequireInputValue()` (`ResourceGroupArgs` is the Inputs Type and `string` is the type of the returned `ResourceGroupName` value):
  ```csharp
  EnrichedResource enrichedResourceGroup = fixture.EnrichedResources.Require<ResourceGroup>();
  string resourceGroupName = enrichedResourceGroup.RequireInputValue<ResourceGroupArgs, string>(x => x.ResourceGroupName);
  ```

- You can also extract a nested Input value:
  ```csharp
  EnrichedResource enrichedResource = fixture.EnrichedResources.Require<Vault>();
  string vaultTenantId = enrichedResource.RequireInputValue<VaultArgs, VaultPropertiesArgs, string>(
      x => x.Properties, 
      y => y.TenantId);
  ```

</details> 

<details> 
<summary>Enriched Calls</summary>

### Enriched Calls

Use `Fixture.EnrichedCalls` to access metadata on function calls. For example, you can use it to assert against the raw Input values passed to a function, the mocked Outputs, and how many times a function was called.

Each time a function is invoked, it’s captured as an individual `EnrichedCall` instance containing its type, inputs, and outputs. If the same function is called multiple times, each call is recorded separately, resulting in multiple `EnrichedCall` instances within `Fixture.EnrichedCalls`.

#### Retrieve calls

- Single by type (`Require` or `Get` (nullable)):
  ```csharp
  EnrichedCall getRoleDefinitionCall = fixture.EnrichedCalls.Require(typeof(GetRoleDefinition));
  EnrichedCall? getRoleDefinitionCallNullable = fixture.EnrichedCalls.Get(typeof(GetRoleDefinition));
  ```

- Many by type:
  ```csharp
  ImmutableList<EnrichedCall> getRoleDefinitionCalls = fixture.EnrichedCalls.GetMany(typeof(GetRoleDefinition));
  ```

- Many by type and a specific Input value:
  ```csharp
  ImmutableList<EnrichedCall> getRoleDefinitionCallsWithId = fixture.EnrichedCalls.GetManyByValue<GetRoleDefinitionInvokeArgs, string>(
      typeof(GetRoleDefinition),
      x => x.RoleDefinitionId,
      "b24988ac-6180-42a0-ab88-20f7382dd24c");
  ```

#### Extract Inputs

- Value from a single call:
  ```csharp
  EnrichedCall getRoleDefinitionCall = fixture.EnrichedCalls.Require(typeof(GetRoleDefinition));
  string roleDefinitionId = getRoleDefinitionCall
      .RequireInputValue<GetRoleDefinitionInvokeArgs, string>(x => x.RoleDefinitionId);
  ```

- Values from multiple calls:
  ```csharp
  ImmutableList<EnrichedCall> getRoleDefinitionCalls = fixture.EnrichedCalls.GetMany(typeof(GetRoleDefinition));
  ImmutableList<string> roleDefinitionIds = getRoleDefinitionCalls
      .RequireManyInputValues<GetRoleDefinitionInvokeArgs, string>(x => x.RoleDefinitionId);
  ```

#### Extract Outputs

- Values from multiple calls:
  ```csharp
  ImmutableList<EnrichedCall> getRoleDefinitionCallsWithId = fixture.EnrichedCalls.GetMany(typeof(GetRoleDefinition));
  ImmutableList<string> getRoleDefinitionIds = getRoleDefinitionCallsWithId
      .RequireManyOutputValues<GetRoleDefinitionResult, string>(x => x.Id);
  ```

</details> 

<details> 
<summary>Registered Outputs</summary>

### Registered Outputs

The `Fixture.RegisteredOutputs` property contains the Output values returned from the component under test, such as a full `Stack` or a `ComponentResource`. These Outputs are stored in a dictionary, with keys corresponding to those defined in your Pulumi program. The values can be either `Resource` instances or data wrapped in `Output<T>`.
Pulumock provides extension methods to make accessing these outputs easier.

- Extracting output values (`Require` or `Get` (nullable)):
  ```csharp
  string keyVaultUri = await fixture.RegisteredOutputs.RequireValueAsync<string>("keyVaultUri");
  string? keyVaultUriNullable = await fixture.RegisteredOutputs.GetValueAsync<string>("keyVaultUri");
  ```

</details> 