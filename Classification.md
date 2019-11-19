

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
