### Updating golden tests

```console
cd iterative && go get && go test ./... -update
```

### Releasing a new version

Just [draft a new release](https://github.com/iterative/terraform-provider-iterative/releases/new), write the new tag version and publish it. Builds will start immediately after, and then Terraform will detect the release and make it available through the registry.