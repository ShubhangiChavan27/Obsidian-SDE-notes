```java
// <https://leetcode.com/problems/counting-words-with-a-given-prefix/>
class Node
{
    boolean isEOW;
    int count;
    Node [] children;
    Node()
    {
        isEOW = false;
        children = new Node[26];
        count=0;
    }

}
class Trie {

    Node root;
    public Trie() {
        root= new Node();
    }
    
    public void insert(String word) {
        Node cur = root;
        int size= word.length();
        for(int i=0; i< size; i++)
        {
            int index = word.charAt(i) -'a'; //d==99
            // check if index is null, and if true create a new node
            if(cur.children[index]==null)
            {
                cur.children[index]= new Node();
            }
            //cur.count+=1;
            cur = cur.children[index];
            cur.count+=1;
        }
        cur.isEOW = true;
    }
    
    public int search(String word) {
        Node cur = root;
        int size = word.length();
        for(int i=0 ;i<size;i++)
        {
            int index = word.charAt(i)-'a';
            if(cur.children[index]==null) return 0; // fail fast
            cur = cur.children[index];
        }
        return cur.count;
    }
    
}
class Solution {
    public int prefixCount(String[] words, String pref) {
        Trie trie = new Trie();
        for(int i=0;i<words.length;i++)
        {
            trie.insert(words[i]);
        }
        return trie.search(pref);
    }
}
```

```java
//https://www.geeksforgeeks.org/problems/shortest-unique-prefix-for-every-word/1
class Node
{
    boolean isEOW;
    int count;
    Node [] children;
    Node()
    {
        isEOW = false;
        count=0;
        children = new Node[26];
    }

}
class Trie {

    Node root;
    public Trie() {
        root= new Node();
    }

    public void insert(String word) {
        Node cur = root;
        int size= word.length();
        for(int i=0; i< size; i++)
        {
            int index = word.charAt(i) -'a'; //d==99
            // check if index is null, and if true create a new node
            if(cur.children[index]==null)
            {
                cur.children[index]= new Node();
            }
            cur = cur.children[index];
            cur.count+=1;
        }
        cur.isEOW = true;
    }

    public String acronym(String prefix) {
        StringBuilder sb  = new StringBuilder();
        Node cur = root;
        int size = prefix.length();
        for(int i=0 ;i<size;i++)
        {
            char ch = prefix.charAt(i);
            int index = ch-'a';
            cur = cur.children[index];
            sb.append(ch);
            if(cur.count==1)// got the unique smallest prefix
            {
                return sb.toString();
            }
        }
        return prefix;// sb.toString();
    }
}
class Solution {
    public ArrayList<String> findPrefixes(String[] arr) {
        // code here
        ArrayList<String> ans = new ArrayList<>();
        Trie trie = new Trie();
        for(String str: arr) trie.insert(str);
        for(int i=0;i<arr.length;i++)
        {
            ans.add(trie.acronym(arr[i]));
        }
        return ans;
    }
}
```

```java
//https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/
class Node
{
    Node [] children;
    Node()
    {
        children = new Node[2];
    }
}
class Trie
{
    Node head;
    Trie()
    {
        head = new Node();
    }
    void insert(int num)
    {
        Node cur = head;
        for(int i=30;i>=0;i--)
        {
            int bit = (num>>i)&1; 
            if(cur.children[bit]==null) cur.children[bit]=new Node();
            cur= cur.children[bit];
        }
    }
    int getMaxXor(int num)
    {
        Node cur = head;
        int ans=0;
        for(int i=30;i>=0;i--)
        {
             int bit = (num>>i)&1;//0 ->1-0==1|| 1 ->1-1==0
             if(cur.children[1-bit]!=null)
             {
                //ans+=Math.pow(2,i);
                ans+= (1<<i);
                cur=cur.children[1-bit];
             }  
             else cur = cur.children[bit];
        }
        return ans;
    }
}
class Solution {
    public int findMaximumXOR(int[] nums) {
        int ans=0;
        Trie trie = new Trie();
        for(int i=0;i<nums.length;i++)
        {
            trie.insert(nums[i]); // pair
            ans= Math.max(ans,trie.getMaxXor(nums[i]));
        }
        // 3,10,5,25,2,8
        // for(int i=0;i<nums.length;i++)
        // {
        //     ans= Math.max(ans,trie.getMaxXor(nums[i]));
        // }
        return ans;
    }
}
// factors of 36
// 1,2 3, 4, 6,9,12, 18, 36
```