

```{r}
library(rpart)
library(rpart.plot)

# rpart
c.tree <- rpart(action ~ hint.y + complete, method="class", data=D1) #Notice the standard R notion for a formula X ~ Y

# Look at the error of this tree
printcp(c.tree)

# Plot the tree to the file
post(c.tree, file = "tree.ps", title = "Session Completion Action: 1 - Ask teacher, 2 - Start new session, 3 - Give up")

# Plot the tree
plot(c.tree, compress = TRUE)
text(c.tree, use.n = TRUE)

# Plot the tree using rpart.plot
rpart.plot(c.tree)
```
<img width="1024" alt="rpart 1" src="https://user-images.githubusercontent.com/55116585/69193790-961d7680-0af5-11ea-981c-feb81cbdbce8.png">
<img width="1024" alt="rpart 2" src="https://user-images.githubusercontent.com/55116585/69193791-96b60d00-0af5-11ea-9997-1019380284a2.png">
![rpart 3](https://user-images.githubusercontent.com/55116585/69194012-1c39bd00-0af6-11ea-935a-de8a85340e9d.png)
<img width="1024" alt="rpart 3" src="https://user-images.githubusercontent.com/55116585/69193880-d11faa00-0af5-11ea-93ff-43aeaa7c4d35.png">
![rpart 3](https://user-images.githubusercontent.com/55116585/69194012-1c39bd00-0af6-11ea-935a-de8a85340e9d.png)
![rpart 5](https://user-images.githubusercontent.com/55116585/69193786-961d7680-0af5-11ea-828c-7e82a1dfd9df.png)
![rpart 6](https://user-images.githubusercontent.com/55116585/69193787-961d7680-0af5-11ea-8710-15d7a01da7cb.png)
![rpart 7](https://user-images.githubusercontent.com/55116585/69193788-961d7680-0af5-11ea-8979-499ec91fdb7d.png)
![rpart 8](https://user-images.githubusercontent.com/55116585/69193789-961d7680-0af5-11ea-8232-44b9183d1b65.png)