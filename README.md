# print-the-pattern-2
n=int(input("Enter the limit :"))
for i in range(1,n+1):
    for k in range(n-1,0,-1):
        print('',end='')
    for j in range(1,i+1):
        print ("*",end='')
    print("")    




OUTPUT

Enter the limit :5
*
**
***
****
*****
