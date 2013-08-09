# [(graph? g)](../blob/master/modules/graph/graph.scm)

This function returns `#t` if the argument is a graph, otherwise `#f`.

This is the description

|Parameter | Description |
|:--------:|-------------|
| g | graph context |

### Example

```
(define g (graph-new 100 100))
(graph? g)
#t
(graph? "g")
#f
```

