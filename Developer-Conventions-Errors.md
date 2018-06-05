# This page will attempt to document some of the conventions used in the project.

## Naming

Error names should start with `Err`. E.G:

```go
var ErrNilLineString = errors.New("geom: nil LineString")
```