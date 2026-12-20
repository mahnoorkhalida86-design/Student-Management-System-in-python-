# Student-Management-System-in-python-
import sqlite3

# 1. Database Connect Karna
conn = sqlite3.connect("School.db")
cursor = conn.cursor()

# 2. Tables Banana
cursor.execute('''CREATE TABLE IF NOT EXISTS Classes (
    class_id INTEGER PRIMARY KEY AUTOINCREMENT,
    class_name TEXT,
    room_no TEXT
)''')

cursor.execute('''CREATE TABLE IF NOT EXISTS Students (
    student_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    father_name TEXT,
    class_id INTEGER,
    phone TEXT,
    address TEXT,
    FOREIGN KEY (class_id) REFERENCES Classes(class_id)
)''')

cursor.execute('''CREATE TABLE IF NOT EXISTS Fees (
    fee_id INTEGER PRIMARY KEY AUTOINCREMENT,
    student_id INTEGER,
    amount INTEGER,
    status TEXT,
    month TEXT,
    FOREIGN KEY (student_id) REFERENCES Students(student_id)
)''')
conn.commit()

# 3. Student Add Karna
def add_student():
    name = input("Enter Name: ")
    father = input("Enter Father Name: ")
    class_id = input("Enter Class ID: ")
    phone = input("Enter Phone: ")
    address = input("Enter Address: ")
    cursor.execute("INSERT INTO Students (name, father_name, class_id, phone, address) VALUES (?,?,?,?,?)",
                   (name, father, class_id, phone, address))
    conn.commit()
    print("Student Added Successfully!")

# 4. Sab Students Dikhana
def show_students():
    cursor.execute("SELECT * FROM Students")
    rows = cursor.fetchall()
    if not rows:
        print("No Student Found!")
        return
    for r in rows:
        print(f"ID: {r[0]} | Name: {r[1]} | Father: {r[2]} | Class ID: {r[3]} | Phone: {r[4]}")

# 5. Search Karna
def search_student():
    sid = input("Enter Student ID to Search: ")
    cursor.execute("SELECT * FROM Students WHERE student_id=?", (sid,))
    row = cursor.fetchone()
    if row:
        print(f"Found: {row[1]} - Father: {row[2]} - Phone: {row[4]}")
    else:
        print("Not Found!")

# 6. Delete Karna
def delete_student():
    sid = input("Enter Student ID to Delete: ")
    cursor.execute("DELETE FROM Students WHERE student_id=?", (sid,))
    conn.commit()
    print("Deleted!")

# 7. Fee Add Karna
def add_fee():
    sid = input("Enter Student ID: ")
    amount = input("Enter Amount: ")
    status = input("Paid / Unpaid: ")
    month = input("Enter Month: ")
    cursor.execute("INSERT INTO Fees (student_id, amount, status, month) VALUES (?,?,?,?)",
                   (sid, amount, status, month))
    conn.commit()
    print("Fee Record Added!")

# 8. Main Menu
while True:
    print("\n--- SCHOOL MANAGEMENT SYSTEM ---")
    print("1. Add Student")
    print("2. Show All Students")
    print("3. Search Student")
    print("4. Delete Student")
    print("5. Add Fee")
    print("6. Exit")
    choice = input("Enter Choice: ")

    if choice == "1":
        add_student()
    elif choice == "2":
        show_students()
    elif choice == "3":
        search_student()
    elif choice == "4":
        delete_student()
    elif choice == "5":
        add_fee()
    elif choice == "6":
        break
    else:
        print("Wrong Choice!")

conn.close()