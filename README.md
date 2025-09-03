# Hotel Management System (Java Console Application)

This is a **console-based Hotel Management System** built in Java.  
It allows hotel staff to manage room bookings, food orders, billing, and checkout with persistent data storage.

---

## Features
-  **Room Details** – View features of Luxury/Deluxe rooms (Single & Double).
-  **Room Availability** – Check available rooms in real time.
-  **Room Booking** – Book single/double rooms with customer details.
-  **Food Ordering** – Order food (Sandwich, Pasta, Noodles, Coke) to rooms.
-  **Billing System** – Generate itemized bill (Room + Food charges).
-  **Checkout/Deallocation** – Checkout customer and free the room.
-  **Persistent Storage** – Data is saved automatically to a `backup` file using Java Serialization.

---

##  Project Structure
- `Food.java` → Represents food items (item no, quantity, price).  
- `Singleroom.java` & `Doubleroom.java` → Customer details for single/double occupancy.  
- `holder.java` → Stores all room objects.  
- `Hotel.java` → Core hotel operations (booking, availability, order, bill, checkout).  
- `write.java` → Thread that saves hotel data (`backup` file).  
- `Main.java` → Console interface and main program logic.

---

##  How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/hotel-management-system.git
   cd hotel-management-system

2. Compile the code:
   ```bash
   javac Main.java

3. Run the program:
   ```bash
   java Main

## Screenshots
<img src="images/booking1.png" alt="App Screenshot" width="400"/>
<img src="images/booking2.png" alt="App Screenshot" width="400"/>
<img src="images/food-order1.png" alt="App Screenshot" width="400"/>
<img src="images/food-order2.png" alt="App Screenshot" width="400"/>
<img src="images/checkout.png" alt="App Screenshot" width="400"/>
<img src="images/final-bill.png" alt="App Screenshot" width="400"/>




##  Future Improvements
- Add admin login for secured access.
- Store data in a database (MySQL/PostgreSQL) instead of file serialization.
- Add date & time tracking for check-in and check-out.
- Implement GUI (JavaFX / Swing) for better user experience.
- Add room service & staff management module.
- Generate PDF bills instead of console output.
- Create a REST API version to use with web or mobile apps.

##  Technologies Used
- Java (Core OOP Concepts, Exception Handling, Serialization)
- IntelliJ IDEA (Development Environment)
