* [Who needs Graphviz when you can build it yourself?](https://spidermonkey.dev/blog/2025/10/28/iongraph-web.html)

# Graphviz DOT 
## cluster point to cluster
* [Point an edge to a cluster](http://www.graphviz.org/content/point-edge-cluster)
* https://stackoverflow.com/questions/2012036/graphviz-how-to-connect-subgraphs

```
digraph G {
  compound=true;
  subgraph cluster0 {
    a -> b;
    a -> c;
    b -> d;
    c -> d;
  }
  subgraph cluster1 {
    e -> g;
    e -> f;
  }
  b -> f [lhead=cluster1];
  d -> e;
  c -> g [ltail=cluster0,lhead=cluster1];
  c -> e [ltail=cluster0];
  d -> h;
}
```

## node with multi-colors
* [Nodes of more than one color](http://www.graphviz.org/content/nodes-more-one-color)
* https://stackoverflow.com/questions/13106328/graphviz-nodes-of-different-colors

# Mermaid

# D2
* https://d2lang.com/tour/intro/