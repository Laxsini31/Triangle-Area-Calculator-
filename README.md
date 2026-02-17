import math

print("==== Triangle Area Calculator ====")
a = float(input("Enter the length of side a: "))
b = float(input("Enter the length of side b: "))
c = float(input("Enter the length of side c: "))

s = (a + b + c) / 2
area = math.sqrt(s * (s - a) * (s - b) * (s - c))
print("Area of the triangle is:", area)

 OUTPUT:
 ==== Triangle Area Calculator ====
Enter the length of side a: 7
Enter the length of side b: 8
Enter the length of side c: 9
Area of the triangle is: 26.832815729997478

