Geomodelr receives a GeologyJSON file which looks like this:

```
{
type: "GeologyCollection",
    features: [
        {
            type: "FeatureCollection",
            features: [
                {
                    type: "Feature",
                    geometry: {
                        "type": "Point",
                        "coordinates": [125.6, 10.1]
                    }
                    properties: {
                        unit: "A"
                    }
                }
            ],
            geology_type: "map" | "section" | "boreholes" | "dips",
            transformation: {
                type: "topography",
                point: [x0, y0],
                dims: [nx, ny],
                sample: [dx, dy],
                heights: [[1,2],[3,...]],
            } | transformation: {
                type: "topography",
                initial_position: [x0, y0, z0],
                grid: [nx, ny],
                heights: [1,2,3,],
            } | transformation: {
                type: "plane",
                normal: [nx, ny, nz],
                line: [[x0, y0, z0], [x1, y1, z1]],
                perpendicular: [[x0, y0, z0], [x1, y1, z1]],
            } | transformation: {
                type: "identity"
            }
        }
    ]
}
```

Every feature with type FeatureCollection is a valid GeoJSON file with a set of features as described in [geojson.org](http://geojson.org/).

If the geology type is map, someone should be able to use it directly as a geological map in a GIS program.


