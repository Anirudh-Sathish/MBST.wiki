### Example 1
Vertex 1 : (2, 3) (3, 5)  
Vertex 2 : (1, 3) (3, 2) (4, 7)  
Vertex 3 : (1, 5) (2, 2)   
Vertex 4 : (2, 7)  
Brute MBST  
Edge: 2-1 Weight: 3  
Edge: 3-2 Weight: 2  
Edge: 4-2 Weight: 7  
Obtained optimal weight: 12  
Edge: 4-2 Weight: 7  
Edge: 1-2 Weight: 3  
Edge: 1-3 Weight: 5  
Obtained weight: 15  

### Example 2
Graph Adjacency List
Vertex 1 : (2, 3) (3, 5) 
Vertex 2 : (1, 3) (3, 2) (4, 7) (6, 1) 
Vertex 3 : (1, 5) (2, 2) 
Vertex 4 : (2, 7) (6, 8) 
Vertex 6 : (4, 8) (2, 1) 
Brute MBST
Edge: 2-1 Weight: 3
Edge: 3-2 Weight: 2
Edge: 6-4 Weight: 8
Edge: 6-2 Weight: 1
Obtained optimal weight: 14
Edge: 1-2 Weight: 3
Edge: 1-3 Weight: 5
Edge: 4-2 Weight: 7
Edge: 4-6 Weight: 8
Obtained weight: 23
Approximate Ratio: 1.64286

Vertex 1 : (2, 3) (3, 5) 
Vertex 2 : (1, 3) (3, 2) (4, 7) 
Vertex 3 : (1, 5) (2, 2) 
Vertex 4 : (2, 7)

Brute MBST
Edge: 2-1 Weight: 3
Edge: 3-2 Weight: 2
Edge: 4-2 Weight: 7
Obtained optimal weight: 12
Edge: 4-2 Weight: 7
Edge: 1-2 Weight: 3
Edge: 1-3 Weight: 5
Obtained weight: 15
