class Solution {
  public:
  bool pages(vector<int> &arr,int mid,int k){
      int actual=1;
      int sum=0;
      for(int i=0;i<arr.size();i++){
          if(sum+arr[i]<=mid){
              sum +=arr[i];
          }
          else{
              actual++;
              sum=arr[i];
          }
      }
      return actual<=k;
  }
    int findPages(vector<int> &arr, int k) {
        // code here
        if(k > arr.size()) return -1;
        int l=*max_element(arr.begin(),arr.end());
        int r=accumulate(arr.begin(),arr.end(),0);
        int ans=-1;
        while(l<=r){
            int mid=l+(r-l)/2;
            if(pages(arr,mid,k)){
                ans=mid;
                r=mid-1;
            }
            else{
                l=mid+1;
            }
        }
        return ans;
    }
};
