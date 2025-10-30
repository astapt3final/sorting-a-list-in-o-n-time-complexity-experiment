the code itself 
i made it in c++ but you can do it in any language
 #include <iostream>

int main()
{
    int n;
    std::cout<<"enter n: ";
    std::cin>>n;
    int a[n]={3,4,2,10,1};
    int max=a[0];
    for(int i=0;i<n;i++){
        if(a[i]>max) max=a[i];
    }
    int b[max+1]={0};
    for(int j=0;j<n;j++){
        b[a[j]]=a[j];
    }
    for(int k=0;k<max+1;k++){         
        if(b[k]!=0) std::cout<<b[k]<<" ";        
    }
    return 0;
} 
