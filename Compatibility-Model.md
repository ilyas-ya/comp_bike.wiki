# Node-Based Compatibility Model

To manage compatibility between bicycle components, comp.bike uses a graph-based data structure implemented with Django models. Each bike component is represented as a node, and compatibility between components is modeled as a directed edge between two nodes.

This system supports many-to-many relationships and captures rich metadata, enabling the platform to:

Suggest compatible parts across brands and standards

Represent adapter requirements or partial compatibility

Traverse and reason about compatibility paths programmatically

## Components as Nodes
Each component (cassette, derailleur, crankset, frame, etc.) is stored as an entry in the Component model:


`class Component(models.Model):`
    `id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)`
    `brand = models.CharField(max_length=100)`
    `model = models.CharField(max_length=100)`
    `type = models.CharField(max_length=50)  # e.g., 'cassette', 'derailleur', 'frame'`
    `speed = models.IntegerField(null=True, blank=True)  # e.g., 11, 12`
    `specs = models.JSONField(default=dict)  # example: {'driver_body': 'XD', 'mount_type': 'flat'}`

    `def __str__(self):`
        `return f"{self.brand} {self.model} ({self.type})"`

This model stores the core identity of each component, its type, speed, and specifications as a structured JSON object.

## Compatibility as Edges

The CompatibilityLink model represents a directed edge from one component to another. It also stores compatibility status and any special requirements.

`class CompatibilityLink(models.Model):`
    `source = models.ForeignKey(Component, related_name="compatible_with", on_delete=models.CASCADE)`
    `target = models.ForeignKey(Component, related_name="compatible_from", on_delete=models.CASCADE)`
    `type = models.CharField(max_length=50)  # e.g., 'cassette_driver', 'shifter_derailleur'`
    `status = models.CharField(max_length=30, choices=[`
        `("compatible", "Compatible"),`
        `("compatible_with_adapter", "Compatible with Adapter"),`
        `("not_compatible", "Not Compatible")`
    `])`
    `adapter_required = models.BooleanField(default=False)`
    `notes = models.TextField(blank=True)`
    `created_at = models.DateTimeField(auto_now_add=True)`

    `def __str__(self):`
        `return f"{self.source} → {self.target} ({self.status})"`

Example: One Node to Multiple Targets
The component XG 1275 (a 12-speed SRAM cassette) would have outgoing edges to:

XD Driver Body – compatible

XDR Driver Body – compatible_with_adapter

GX Eagle Rear Derailleur – compatible

X01 Eagle Rear Derailleur – compatible

This allows the app to return all compatible driver bodies and derailleurs when the user selects this cassette.

## Querying in Django

`# Get all compatible links from a component`
`cassette = Component.objects.get(model="XG 1275")`
`edges = CompatibilityLink.objects.filter(source=cassette, status="compatible")`

`# Get all components this one is compatible with`
`compatible_components = [edge.target for edge in edges]`

## Benefits of This Model
Scalable: Easily handles thousands of components and relationships

Flexible: Supports adapters, partial compatibility, and future standards

Graph-Friendly: Can be extended with traversal or path-finding logic

Transparent: Tracks metadata like adapter requirements and compatibility notes