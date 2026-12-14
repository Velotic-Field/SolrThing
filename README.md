# SolrThing

SolrThing connects a ThingWorx Thing to Apache Solr. It exposes search, result counts, pagination, highlighting, and document indexing as ThingWorx services.

[Download Solr.zip](https://github.com/Velotic-Field/SolrThing/releases/download/v6.0.137/Solr.zip) from the [v6.0.137 release](https://github.com/Velotic-Field/SolrThing/releases/tag/v6.0.137). The extension declares ThingWorx 8.0.0 as its minimum platform version and bundles SolrJ and Lucene 7.5.0. Compatibility with later Solr and ThingWorx versions has not been verified.

## Install and connect

1. Import `Solr.zip` as a ThingWorx extension in Composer.
2. Create a Thing from the `Solr` Thing Template.
3. Set the `ConnectionInfo` fields and save the Thing.

| Field | What to set |
| --- | --- |
| `serverName` | Solr server hostname or IP address, without the protocol or path. The extension adds `/solr` to the address. |
| `serverPort` | The Solr HTTP or HTTPS port for your deployment. |
| `useSSL` | Set to `true` for HTTPS. |
| `userName` and `password` | Credentials if your Solr endpoint requires them. |
| `timeout` | The HTTP client timeout in milliseconds. |

## Run a first search

1. Use a Solr core that already contains documents. In Composer, create a Data Shape with fields named and typed to match the Solr fields you want returned. For example, add `id` as a `STRING` if your core uses string document IDs.
2. Run `ExecuteQuery` from the Thing?s **Services** tab. Supply the core name and Data Shape, use `*:*` as the query, and set `maxItems` to `10`.
3. Verify that the returned InfoTable contains the fields you selected. To display the next ten results separately, call `ExecutePagedQuery` with `startAtIndex = 10` and `stopAtIndex = 20`. Its start is inclusive and its stop is exclusive.

Use a consistent sort order when paging. [Solr query parameters](https://solr.apache.org/guide/solr/latest/query-guide/common-query-parameters.html)

## Services

| Service | Purpose |
| --- | --- |
| `ExecuteQuery` | Searches a core and maps results to the chosen Data Shape. Its `filterExpression` is a ThingWorx Query applied after Solr returns the results. |
| `GetNumberOfResults` | Returns the number of matches without returning document rows. In v6.0.137, supply a Data Shape as required by the service. |
| `ExecutePagedQuery` | Searches a slice of the result set. Its string filter is sent to Solr as `fq`. |
| `ExecutePHQuery` | Returns paged results with Solr highlight markup. |
| `ExecuteBoostedQuery` | Uses DisMax search options to boost selected fields. |
| `ExecuteFuzzyQuery` | Runs an experimental Lucene fuzzy query. |
| `GetDatashape` | Generates or updates ThingWorx fields from the Solr schema. Use a dedicated demo Data Shape when exploring this service. |
| `IndexDocument` and `IndexMultipleDocuments` | Write one or more documents to a Solr core. |

When INFO logging is enabled, v6.0.137 can write returned documents to the application log. Use non-sensitive sample data when trying the published package.

## Build from source

Use JDK 8 and run `./gradlew clean packageExtension` or `.\gradlew.bat clean packageExtension` on Windows. The build writes `zip/Solr.zip`.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->

The upstream [Solr notices](NOTICE.txt) and [legacy license texts](licenses/legacy-notices.txt) are retained for third-party components.
