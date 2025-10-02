# ADS QUIZ (CODE SNIPPETS)

## Topics 

1. Stack & Queue 
2. HashMap 
3. LinkedList I
4. Bubble Sort 
5. BST Inorder Traversal



---------------------------------------------------------------------

## 1. What will be the output? 
```
Stack<Integer> st = new Stack<>();
Queue<Integer> q = new LinkedList<>();

st.push(1); 
st.push(2);
q.add(1); 
q.add(2);

System.out.print(st.pop()+" ");
System.out.print(q.remove());
```

1. 1 1  
2. 2 2  
3. 2 1  
4. 1 2  


---








## 2. Output? 
```
HashMap<Integer,String> map = new HashMap<>();

map.put(1,"X");
map.put(2,"Y");
map.put(1,"Z");

System.out.println(map.size()+" "+map.get(1));
```

1. 3 X  
2. 3 Z  
3. 2 X  
4. 2 Z  



---








## 3. Output?
```
LinkedList<Integer> list = new LinkedList<>();
list.add(10);
list.add(30);
list.add(1,20);
System.out.println(list);
```

1. [10, 20, 30]  
2. [20, 10, 30]  
3. [10, 30, 20]  
4. Compilation error  

---








## 4. Output? 

```
int[] arr = {4,2,3,10,9,18};
for(int i=0; i<arr.length; i++)
{
    for(int j=0; j<arr.length-1; j++)
    {
        if(arr[j] > arr[j+1])
        {
            int t = arr[j];
            arr[j] = arr[j+1];
            arr[j+1] = t;
        }
    }
}
System.out.println(Arrays.toString(arr));
```



1. [4, 3, 2, 10, 9, 18]
2. [2, 3, 4, 9, 10, 18]
3. [3, 2, 4, 10, 9, 18]
4. Compilation error



---








## 5.What will be the output?  
```
class Node {
    int data;
    Node left, right;
    Node(int d) {
     data=d; 
    }
}

public class Test {
    static void inorder(Node root)
    {
        if(root==null) return;
        inorder(root.left);
        System.out.print(root.data+" ");
        inorder(root.right);
    }
    public static void main(String[] args)
    {
        Node root = new Node(10);
        root.left = new Node(5);
        root.right = new Node(15);
        inorder(root);
    }
}
```

1. 10 5 15  
2. 5 10 15  
3. 15 10 5  
4. Compilation error  
 

---



















---


