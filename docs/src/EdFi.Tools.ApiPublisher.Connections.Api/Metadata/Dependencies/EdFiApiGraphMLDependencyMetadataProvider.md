# EdFiApiGraphMLDependencyMetadataProvider

**Purpose**: Provides functionality to convert Ed-Fi API dependency information from JSON format into GraphML XML, representing resource dependencies as a directed graph.

**Architectural Role**: Utility / Helper Class

**Design Patterns**: None explicitly recognized.

**Key Responsibilities**:
* Deserializing JSON dependency data into a structured object model.
* Constructing a directed graph representing resource dependencies based on order values.
* Generating GraphML XML output from the constructed graph.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following external libraries for JSON serialization and XML manipulation:
* `Newtonsoft.Json`: For deserializing JSON strings.
* `System.Xml.Linq`: For constructing XML documents.
* `System.Xml`: For XML writing.
* `System.IO`: For memory stream operations.
* `System.Text`: For encoding.

It also depends on the `ResourceItem` internal class to model the structure of the incoming JSON.

## API REFERENCE

### `CreateResourceGraphFromJson` Method Summary

| Method | Description |
|---|---|
| `CreateResourceGraphFromJson(string json)` | Converts a JSON-formatted dependency list into a GraphML XML string. |

## METHOD DOCUMENTATION

### `CreateResourceGraphFromJson(string json)`
<!-- METHOD: CreateResourceGraphFromJson -->

**Purpose**: Converts a JSON-formatted dependency list representing Ed-Fi resources and their relationships into a GraphML XML string. The JSON input is expected to be a flat or structured list of resource items, each with a resource identifier and an order value indicating dependency level. The method generates GraphML nodes for each resource and creates directed edges from resources with lower order values to those with higher order values to represent dependencies.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| json | `string` | Dependency List (JSON) Ed-Fi flat or structured list showing resources and their relations. |

**Returns**: `string` - A GraphML XML string representing the Ed-Fi resource dependencies.

**Throws**:
- `JsonReaderException`: If the provided `json` string is not valid JSON.
- `Exception`: For any other unexpected errors during graph construction or XML generation.

**Example**:
```csharp
var jsonDependencies = @"
[
  { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/educationOrganizations"", ""Order"": 1, ""Operations"": [""GET""] },
  { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/educationOrganizationCategories"", ""Order"": 1, ""Operations"": [""GET""] },
  { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/schools"", ""Order"": 2, ""Operations"": [""GET""] },
  { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/schoolCategories"", ""Order"": 2, ""Operations"": [""GET""] }
]";

var graphMlOutput = EdFiApiGraphMLDependencyMetadataProvider.CreateResourceGraphFromJson(jsonDependencies);
Console.WriteLine(graphMlOutput);
```

**Notes**:
- The method excludes resources ending with "schoolYearTypes" from the graph.
- Dependencies are established by creating directed edges from resources with a lower `Order` value to resources with a higher `Order` value.
- If multiple resources share the same `Order` value, they are grouped together, and edges are created from all resources in a lower order group to all resources in subsequent higher order groups.
- The generated GraphML is formatted with indentation for readability.

<!-- END_METHOD: CreateResourceGraphFromJson -->

## USAGE EXAMPLES

### Generating GraphML from JSON Dependency Data

This example demonstrates how to use the `CreateResourceGraphFromJson` method to generate a GraphML representation of Ed-Fi API resource dependencies.

```csharp
using System;
using System.Collections.Generic;
using Newtonsoft.Json;
using System.Xml.Linq;
using System.IO;
using System.Text;
using System.Xml;
using System.Linq;

// Assuming EdFiApiGraphMLDependencyMetadataProvider and ResourceItem are defined as in the source code.
// For demonstration, we'll include them here.

public class EdFiApiGraphMLDependencyMetadataProvider
{
    private static bool IsJson(string content, HttpResponseMessage response)
    {
        return response.Content.Headers.ContentType?.MediaType?.Contains("json", StringComparison.OrdinalIgnoreCase) == true
               && (content.TrimStart().StartsWith('{')
               || content.TrimStart().StartsWith('['));
    }

    /// <summary>
    /// Converts a JSON-formatted dependency list representing Ed-Fi resources and their relationships
    /// into a GraphML XML string. The JSON input is expected to be a flat or structured list of resource items,
    /// each with a resource identifier and an order value indicating dependency level.
    /// The method generates GraphML nodes for each resource and creates directed edges from resources with
    /// lower order values to those with higher order values to represent dependencies.
    /// </summary>
    /// <param name="json">Dependency List (JSON) Ed-Fi flat or structured list showing resources and their relations</param>
    /// <returns></returns>
    public static string CreateResourceGraphFromJson(string json)
    {
        var allDependencies = JsonConvert.DeserializeObject<List<ResourceItem>>(json);

        // exclude schoolYearTypes
        var dependencies = allDependencies
                        .Where(i => !i.Resource.EndsWith("schoolYearTypes"));

        var bidirectionalGraph = new BidirectionalGraph<string, Edge<string>>();

        // Collect all unique resource names
        var resourceNames = dependencies
            .SelectMany(d => new[] { d.Resource })
            .Distinct();

        // Add vertices (resources)
        bidirectionalGraph.AddVertexRange(resourceNames);

        // Add edges (simplified: lower order → higher order)
        var grouped = dependencies.GroupBy(x => x.Order)
                           .OrderBy(g => g.Key)
                           .Select(g => g.OrderBy(x => x.Resource).ToList())
                           .ToList();

        var edges = new List<Edge<string>>();
        for (int i = 0; i < grouped.Count - 1; i++)
        {
            foreach (var source in grouped[i])
            {
                for (int j = i + 1; j < grouped.Count; j++)
                {
                    foreach (var target in grouped[j])
                    {
                        edges.Add(new Edge<string>(source.Resource, target.Resource));
                    }
                }
            }
        }

        bidirectionalGraph.AddEdgeRange(edges);

        XNamespace ns = "http://graphml.graphdrawing.org/xmlns";
        XNamespace xsi = "http://www.w3.org/2001/XMLSchema-instance";

        var graphML = new XElement(ns + "graph",
            new XAttribute("id", "EdFi Dependencies"),
            new XAttribute("edgedefault", "directed")
        );

        // Add nodes
        foreach (var vertex in bidirectionalGraph.Vertices)
        {
            graphML.Add(new XElement(ns + "node", new XAttribute("id", vertex)));
        }

        // Add edges
        foreach (var edge in bidirectionalGraph.Edges)
        {
            graphML.Add(new XElement(ns + "edge",
                new XAttribute("source", edge.Source),
                new XAttribute("target", edge.Target)));
        }

        var doc = new XDocument(
            new XDeclaration("1.0", "UTF-8", null),
            new XElement(ns + "graphml",
                new XAttribute(XNamespace.Xmlns + "xsi", xsi),
                new XAttribute(xsi + "schemaLocation",
                    "http://graphml.graphdrawing.org/xmlns http://graphml.graphdrawing.org/xmlns/1.0/graphml.xsd"),
                graphML
            )
        );

        using var ms = new MemoryStream();
        var settings = new XmlWriterSettings
        {
            Encoding = new UTF8Encoding(false), // No BOM
            Indent = true
        };

        using (var writer = XmlWriter.Create(ms, settings))
        {
            doc.WriteTo(writer);
            writer.Flush();
        }

        return Encoding.UTF8.GetString(ms.ToArray());
    }

    internal class ResourceItem
    {
        public string Resource { get; set; }
        public int Order { get; set; }
        public List<string> Operations { get; set; }
    }

    // Dummy implementations for BidirectionalGraph and Edge for compilation
    public class BidirectionalGraph<TVertex, TEdge> where TEdge : Edge<TVertex>
    {
        public IEnumerable<TVertex> Vertices { get; } = new List<TVertex>();
        public IEnumerable<TEdge> Edges { get; } = new List<TEdge>();

        public void AddVertexRange(IEnumerable<TVertex> vertices) { }
        public void AddEdgeRange(IEnumerable<TEdge> edges) { }
    }

    public class Edge<T>
    {
        public T Source { get; }
        public T Target { get; }
        public Edge(T source, T target) { Source = source; Target = target; }
    }

    // Dummy HttpResponseMessage for compilation
    public class HttpResponseMessage
    {
        public System.Net.Http.Headers.HttpContentHeaders Content { get; set; } = new System.Net.Http.Headers.HttpContentHeaders(new System.Net.Http.StringContent(""));
    }
}

public class ExampleUsage
{
    public static void Main(string[] args)
    {
        var jsonDependencies = @"
        [
          { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/educationOrganizations"", ""Order"": 1, ""Operations"": [""GET""] },
          { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/educationOrganizationCategories"", ""Order"": 1, ""Operations"": [""GET""] },
          { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/schools"", ""Order"": 2, ""Operations"": [""GET""] },
          { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/schoolCategories"", ""Order"": 2, ""Operations"": [""GET""] },
          { ""Resource"": ""edfi-api/v3/metadata/resources/enrollment/gradingPeriods"", ""Order"": 3, ""Operations"": [""GET""] }
        ]";

        try
        {
            var graphMlOutput = EdFiApiGraphMLDependencyMetadataProvider.CreateResourceGraphFromJson(jsonDependencies);
            Console.WriteLine("Generated GraphML:");
            Console.WriteLine(graphMlOutput);
        }
        catch (JsonReaderException ex)
        {
            Console.WriteLine($"Error deserializing JSON: {ex.Message}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"An unexpected error occurred: {ex.Message}");
        }
    }
}
```

## RELATIONSHIPS

### Depends On
- `[Newtonsoft.Json.JsonConvert](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Used for deserializing the JSON dependency data.
- `[System.Xml.Linq.XElement](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Used for constructing the GraphML XML structure.
- `[System.Xml.Linq.XDocument](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Used for creating the complete XML document.
- `[System.Xml.XmlWriter](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Used for writing the XML to a stream.
- `[System.IO.MemoryStream](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Used as a temporary buffer for writing the XML.
- `[System.Text.Encoding](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Used for encoding the XML output.
- `[System.Linq.Enumerable](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Used for LINQ operations on collections.
- `[BidirectionalGraph<string, Edge<string>>](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: An internal representation of the graph structure.
- `[Edge<string>](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Represents a directed edge in the graph.

### Used By
- This class is a static utility and does not appear to be directly instantiated or used by other specific classes within the provided context. Its functionality is likely called directly from other parts of the application that require GraphML generation.

### See Also
- `[IGraphMLDependencyMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\IGraphMLDependencyMetadataProvider.md)`: An interface that likely defines contracts for GraphML dependency metadata providers.