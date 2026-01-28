Given an array arr[] and an integer k, find the count of subsets whose sum is equals to k.

Note: It is guaranteed that the no of valid subsets will fit within a 32-bit integer.

Examples:
```
Input: arr[] = [1, 3, 2], k = 3
Output: 2
Explanation: The two subsets whose sum is equals to k are [1, 2] and [3].
```
```
Input: arr[] = [4, 2, 3, 1, 2], k = 4
Output: 3
Explanation: The three subsets whose sum is equals to k are [4], [2, 2] and [3, 1].
```
```
Input: arr[] = [10, 20, 30], k = 25
Output: 0
Explanation: No subsets exits with sum equals to k.
```
Constraints:
1 ≤ arr.size() ≤ 40
-107 ≤ arr[i], k ≤ 107


```cpp

class Solution {
  public:
     private:
  
  vector<int> subsetsum(vector<int>& v)
  {
      int n,mask,i,sum,j;
      vector<int> sum_subset;
      n=v.size();
      for(i=0;i<(1<<n);i++)
      {   sum=0;
          mask=i;
          for(j=0;j<32;j++)
          {
              if(mask&(1<<j))sum+=v[j];
          }
          sum_subset.push_back(sum);
      }
      return sum_subset;
      
  }
  public:
    int countSubset(vector<int> &arr, int k) {
        // code here
        int n,n1,n2,n3,n4,i,temp,ans=0;
        n=arr.size();
        n1=n/2;
        n2=n-n1;
        vector<int> v1,v2,sum_subset1,sum_subset2;
        for(i=0;i<n1;i++)
        {
            v1.push_back(arr[i]);
        }
        for(i=0;i<n2;i++)
        {
            v2.push_back(arr[i+n1]);
        }
        sum_subset1= subsetsum(v1);
        sum_subset2= subsetsum(v2);
        n3=sum_subset1.size();
        n4=sum_subset2.size();
        sort(sum_subset2.begin(),sum_subset2.end());
        for(i=0;i<n3;i++)
        {
            temp=k-sum_subset1[i];
            ans+=upper_bound(sum_subset2.begin(),sum_subset2.end(),temp)-lower_bound(sum_subset2.begin(),sum_subset2.end(),temp);
        }
        return ans;
    }
};
```


