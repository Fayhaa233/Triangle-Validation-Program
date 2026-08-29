a = float(input("Enter side a: "))
b = float(input("Enter side b: "))
c = float(input("Enter side c: "))

print("Not a valid triangle" if (a < 0 or a == 0) or (b < 0 or b == 0) or (c < 0 or c == 0) else "Valid triangle")
