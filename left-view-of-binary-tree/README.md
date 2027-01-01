# [Left View of Binary Tree](https://leetcode.com/problems/left-view-of-binary-tree/)

- **Difficulty**: DSA

## Solution (python)
```py
''' Structure of Binary Tree Node
class Node:
    def __init__(self, val):
        self.data = val
        self.right = None
        self.left = None 
'''

class Solution:
    def leftView(self, root: 'Node') -> list:
        # code here
        if not root:
            return []
            
        result=[]
        queue=[root]
        
        while queue:
            n=len(queue)
            
            for i in range(n):
                node=queue.pop(0)
                
                if i==0:
                    result.append(node.data)
                if node.left :
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
        return result
```
