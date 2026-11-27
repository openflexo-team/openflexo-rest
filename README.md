# openflexo-rest — REST technology adapter

**Status:** Active <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Connects FML to REST APIs: an access point resource, and endpoints declared in FML whose data is fetched live and mapped on concepts.

| | |
|---|---|
| Technology | HTTP/JSON REST APIs, through rest-assured |
| Libraries | `jackson-core` 2.22.4, `jackson-databind` 2.22.4, `commons-io` 2.22.0, `json-schema-validator` 5.3.0, `rest-assured` 5.3.0, `httpclient` 4.5.14 |
| Family | `SVC` · `R/W` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `RestAccessPointResourceFactory` |
| Test resource center | `http://openflexo.org/rest-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `RestModelSlot` | `RestModelSlot` | — | — | — |

## Example

From the test resource center (`GithubAPITest.fml/GithubAPITest.fml`):

```fml
namespace "http://openflexo.org/rest" as REST_NS;

use org.openflexo.technologyadapter.rest.RestModelSlot as REST;

import [REST_NS + "/API/GithubAPI.fml"];
import org.openflexo.technologyadapter.rest.model.RestAccessPoint;

@URI("http://openflexo.org/rest-test/GithubAPITest.fml")
public model GithubAPITest {
	GithubAPI github with RestModelSlot();

	User sly;
	
	create(Resource<RestAccessPoint> resource) {
	   connect github using resource;
	   log "Retrieve user sylvain-openflexo";
	   sly = select unique User from github where (selected.login=="sylvain-openflexo");
	}

}
```

Scripts: `rest-ta-test-rc/…/RestErrorKinds/`.

## Modules

| Module | Content |
|---|---|
| `rest-ta` | adapter, model slots, resources, domain model, dictionaries |
| `rest-ta-ui` | controller, icons, module views, inspectors |
| `rest-ta-test` | tests |
| `rest-ta-test-rc` | test resource center |
| `rest-ta-rc` | resource center shipped with the adapter |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-rest:rest-ta-test:cleanTest :openflexo-rest:rest-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`REST-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`REST-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-rest/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
