#Matrix Multiplication
```
#Transpose matrix to produce a person x person matrix
D5 <- D4 %*% t(D4)
diag(D5) <- NA
```
#Graphing
```{r}
g <- graph.adjacency(D5,mode="undirected")
plot(g,layout=layout.fruchterman.reingold, vertex.size=3)
```
#Centrality
```{r}
#Calculate the degree centrality of the nodes, showing who has the most connections
degree(g)
#Calculate the betweeness centrality, showing how many "shortest paths" pass through each node. This turns out to be uniformative for this graph as there are a bunch of people who are almost equally connected and a bunch of people who are unconnected.
betweenness(g)
```
![iGraph1](https://user-images.githubusercontent.com/55116585/68522798-9314c180-027d-11ea-9c98-87c549a62209.png)
![iGraph2](https://user-images.githubusercontent.com/55116585/68522795-927c2b00-027d-11ea-907f-2e0987a41299.png)
![iGraph3](https://user-images.githubusercontent.com/55116585/68522796-9314c180-027d-11ea-8c32-28828860d419.png)
![MatrixMultiplication](https://user-images.githubusercontent.com/55116585/68522797-9314c180-027d-11ea-954a-14741f012926.png)