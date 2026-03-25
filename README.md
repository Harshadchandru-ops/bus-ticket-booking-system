# bus-ticket-booking-system
us Ticket Booking System is a program that allows users to book bus tickets easily. Users can select the bus, choose seats, and see the ticket price. It helps to save time and makes booking fast and simple.
# Simple Bus Ticket Booking System

buses = {
    1: ("Chennai to Trichy", 300),
    2: ("Madurai to Coimbatore", 250),
    3: ("Salem to Chennai", 200)
}

total = 0

print("---- Bus Ticket Booking ----")
print("Available Buses:")

for key, value in buses.items():
    print(key, value[0], "- Rs.", value[1])

choice = int(input("Select bus number: "))

if choice in buses:
    seats = int(input("Enter number of seats: "))
    price = buses[choice][1]
    
    total = price * seats
    
    print("Route:", buses[choice][0])
    print("Seats:", seats)
    print("Total Price:", total)
else:
    print("Invalid choice")

print("Thank you for booking! 😊")
