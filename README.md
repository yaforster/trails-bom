# Trails BOM

The BOM manages optional `io.github.yaforster:trails-mcp`. Add it explicitly to a wrapper and enable its read-only
MCP endpoint through `trails.mcp` configuration. Named MCP keys are independent of user authentication.

The BOM also manages `io.github.yaforster:trails-auth-none`. Select it instead of `trails-auth-oidc-jwt` for
credential-free, unrestricted access with one shared profile. Including both fails SDK composition validation.

The Trails BOM provides dependency version alignment for the Trails SDK and adapters. Each Trails artifact has its own version property because components can reach a release independently. Update an artifact's property when that artifact is released; do not infer every component's version from the BOM version.

For BOM `0.4.0`, the SDK, persistence adapters, browser adapters, and PDF printer are at `0.4.0`; unrelated managed adapters retain their existing versions:

| Artifact | Managed version |
| --- | --- |
| `trails-sdk` | `0.4.0` |
| `trails-run-grid` | `0.4.0` |
| `trails-run-local-webdriver` | `0.4.0` |
| `trails-mcp` | `0.0.1` |
| `trails-db-mysql` | `0.4.0` |
| `trails-db-h2` | `0.4.0` |
| `trails-notifier-smtp` | `0.0.1` |
| `trails-printer-pdf` | `0.4.0` |
| `trails-auth-oidc-jwt` | `0.0.1` |
| `trails-auth-none` | `0.0.1` |

This includes `trails-printer-pdf`, the standard zero-configuration implementation of the required printing port.
Dependency management aligns its version; consumers still add the adapter as an explicit dependency.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.github.yaforster</groupId>
            <artifactId>trails-bom</artifactId>
            <version>0.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
For a different release, use the corresponding BOM version. The BOM pins each Trails artifact to its explicitly declared compatible version.
