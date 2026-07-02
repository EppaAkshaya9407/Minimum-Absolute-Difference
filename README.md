# Minimum-Absolute-Difference
n=int(input("Enter the number of elements:"))
arr=list(map(int,input("Enter the elements:").split()))
arr.sort()
mindiff=float('inf')
r=[]
for i in range(n-1):
    diff=arr[i+1]-arr[i]
    if diff<mindiff:
        mindiff=diff
        r=[[arr[i],arr[i+1]]]
    elif diff==mindiff:
        r.append([arr[i],arr[i+1]])
print("Pairs with minimum absolute difference:")
print(r)
