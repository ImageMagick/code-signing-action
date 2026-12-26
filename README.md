# Code Signing Action

A GitHub composite action that signs executable and library files with Azure Artifact Signing.

This action is maintained for internal ImageMagick use. It is not a general-purpose code-signing action because the Azure Artifact Signing account and certificate profile are hard-coded to ImageMagick resources.

The action is intended for Windows GitHub Actions runners. It signs files only when `client-id`, `tenant-id`, and `subscription-id` are all provided and `disable-code-signing` is not `true`.

## Internal usage

Configure an Azure federated identity credential for the workflow, grant it access to the Azure Artifact Signing account and certificate profile, and set the workflow-level Azure values. This setup is for ImageMagick workflows that are authorized to use the configured account and profile.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - name: Sign files
    uses: ImageMagick/code-signing-action@main
    with:
      client-id: ${{ secrets.AZURE_CLIENT_ID }}
      tenant-id: ${{ secrets.AZURE_TENANT_ID }}
      subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      disable-code-signing: ${{ vars.DISABLE_CODE_SIGNING }}
      directory: ${{ github.workspace }}\files-to-sign
      files: '*.exe *.dll'
```

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `client-id` | Yes | Azure application (client) ID. |
| `tenant-id` | Yes | Azure tenant ID. |
| `subscription-id` | Yes | Azure subscription ID. |
| `disable-code-signing` | No | Set to `true` to skip signing. Defaults to `false`. |
| `directory` | Yes | Base directory containing the files to sign. |
| `files` | Yes | Space-separated file patterns to sign, such as `*.exe *.dll`. |

The Azure login and signing steps are skipped when any Azure identity input is missing or when `disable-code-signing` is `true`. As shown above, the calling workflow can pass the `DISABLE_CODE_SIGNING` Actions configuration variable, configured at the organization, repository, or environment level.

## Azure configuration

The workflow must run with:

- `permissions.id-token: write` for Azure login with a federated credential.
- Access to the Azure Artifact Signing account `ImageMagick`.
- Access to the certificate profile `ImageMagick2028`.

The action connects to the Azure Artifact Signing endpoint `https://wus2.codesigning.azure.net`.

## License

This project is licensed under the [ImageMagick License](LICENSE).
