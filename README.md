fruits = {"Apple", "Banana", "Orange" , "Kiwi",  "Berry"}
fruits.add("Mango")
fruits.remove("Apple")
print(fruits)

number1 = {1,2,3,4,5}
number2 = {5,6,7,8}
print(number1 | number2)
print(number1 &  number2)
print(number1 - number2)

print("Kiwi" in fruits)

a = list(fruits)
print(a)

fruits.clear()
number1.clear()
number2.clear()

print(fruits)
print(number1)
print(number2)
