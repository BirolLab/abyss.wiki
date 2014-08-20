# Prepare .dot file in ABySS

PathOverlap is inside-ABySS-executable that creates a `.dot` file out of a matching pair of `.adj` and `.path` files. Syntax is like this:

    PathOverlap --overlap --dot -k KKK example.adj example.path > your_graph.dot

where 'KKK' is your k value.

# Use some filters in Gephi

1. Without using any filter, this is a typical look of your graph :(
![](https://github.com/mimiko/pics/blob/master/gephi/1_none.png)

2. Fruchterman Reingold
![](https://github.com/mimiko/pics/blob/master/gephi/2_Fruchterman_Reingold.png)

3. Yifan Hu
![]( https://github.com/mimiko/pics/blob/master/gephi/3_Yifan_Hu.png)

4. Force_Atlas
![](https://github.com/mimiko/pics/blob/master/gephi/4_Force_Atlas.png)

Now select/move individual chunk and check 'Data Laboratory' details of pairs! 