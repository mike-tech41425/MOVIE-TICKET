day = input("Day (weekday/weekend): ").lower()
customer = input("Customer (regular/student/senior): ").lower()
time = int(input("Time (hour in 24-hour format): "))
tickets = int(input("Number of tickets: "))

if day == "weekday":
    price = 200
elif day == "weekend":
    price = 300
else:
    print("Invalid day input!")
    exit()
total = price * tickets

student_dis = 0
senior_dis = 0
matinee_dis = 0
group_dis = 0

if customer == "student":
    student_dis = total * 0.20
elif customer == "senior":
    senior_dis = total * 0.30
elif customer == "regular":
    regular = total
else:
    print("Invalid customer input!")
    exit()
if time <= 11:
    matinee_dis = total * 0.10
elif time >= 25 or time <= 0:
    print("Invalid time input!")
    exit()
if tickets >= 5:
    group_dis = total * 0.05

subtotal = total - student_dis - senior_dis - matinee_dis - group_dis
print(f"The total price of your tickets is {subtotal}.")

print("HERE IS YOUR RECIEPT!\n")
print(f"Base price: weekday {price}, weekend {price}")
print(f"Type of customers: {customer}")
print(f"Time: 9:45 ")
print("---THANKYOU---")
