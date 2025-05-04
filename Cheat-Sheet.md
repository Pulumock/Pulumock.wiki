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

## Arrange (Mock)

### Stack Configuration

#### Adding or Updating

You can mock stack configuration values (`Pulumi.<stack>.yaml`) using the `WithMockStackConfiguration()` method. This allows you to specify a namespace, a colon-separated key, and a mocked value. You can use either a strongly typed namespace or a raw string. If you provide the same key multiple times, the last value specified will override any previous ones.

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

- Or by using raw string keys, which have to include the namespace:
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

### Resource

### Call (Provider Function)

## Act (Execute Test)

## Assert

