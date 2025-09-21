# Prime number in an interval
num = int(input("Enter a number: "))

if num == 1:
    print("It is not a prime number")
elif num > 1:
    for i in range(2, num):
        if num % i == 0:
            print("Not a prime number")
            break
    else:
        # This else belongs to the for-loop (executes if no break)
        print("It is a prime number")

>>lower = int(input("lower:"))
upper = int(input("upper:"))
for num in range(lower, upper + 1):
    if num>1:
        for i in range(2,num):
            if num%i==0:
                break
        else:
            print(num)
