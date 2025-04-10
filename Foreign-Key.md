### **Foreign Key in SQLite**

A **Foreign Key** is an important concept in relational databases, including SQLite. It is used to create relationships between two tables by ensuring that the values in one table match values in another table. This allows you to maintain **data integrity** and ensure that relationships between different pieces of data are consistent.

Let's dive into what foreign keys are, how they work in SQLite, and how to use them in a simple, easy-to-understand way! 🧑‍💻📊

---

## 📚 **What is a Foreign Key?**

A **Foreign Key** is a field (or a collection of fields) in one table that uniquely identifies a row of another table. It is used to **link** two tables together. This helps you to organize your data in a more efficient and meaningful way.

### **How it Works:**

- **Primary Table:** The table that contains the **primary key**, which is a unique identifier for each record in the table.
  
- **Related Table:** The table that contains the **foreign key**, which points to the primary key in the primary table.

The foreign key ensures that only valid data (that exists in the primary table) is inserted into the related table. If you try to insert a record in the related table that doesn't have a corresponding record in the primary table, SQLite will prevent it.

---

## 🔑 **Why Use Foreign Keys?**

Foreign keys help you organize your data and create **relationships** between tables, making your database more structured. For example:

- **Data Integrity:** You ensure that the data in your tables is consistent. For instance, you cannot have an order in an `Orders` table without a corresponding `Customer` in the `Customers` table.
  
- **Data Normalization:** Helps avoid duplication of data. Instead of storing customer information in every order, you store it once in the `Customers` table and refer to it in the `Orders` table using a foreign key.

---

## 🛠️ **Creating Foreign Keys in SQLite**

SQLite supports foreign keys, but **foreign key constraints** are **disabled** by default. To enable foreign keys, you must execute a special command when the database is created or opened.

### **Step 1: Enabling Foreign Key Constraints**

To enable foreign key constraints, you must use the `PRAGMA foreign_keys` command every time you open a database connection.

```sql
PRAGMA foreign_keys = ON;
```

This ensures that SQLite will enforce foreign key constraints in the database.

---

### **Step 2: Creating Tables with Foreign Keys**

Let’s create two tables: `Customers` and `Orders`.

1. **Customers Table** (Primary Table):
   - This table will have a `customer_id` as the **primary key**.
   
2. **Orders Table** (Related Table):
   - This table will have an `order_id` and a `customer_id` as a **foreign key** that links back to the `Customers` table.

#### Example:

```sql
-- Create the Customers table with a primary key
CREATE TABLE Customers (
    customer_id INTEGER PRIMARY KEY,
    name TEXT,
    email TEXT
);

-- Create the Orders table with a foreign key that references Customers
CREATE TABLE Orders (
    order_id INTEGER PRIMARY KEY,
    order_date TEXT,
    amount REAL,
    customer_id INTEGER,
    FOREIGN KEY (customer_id) REFERENCES Customers (customer_id)
);
```

- In this example, `customer_id` in the `Orders` table is a **foreign key** that links to `customer_id` in the `Customers` table.
- If you try to insert an order with a `customer_id` that doesn't exist in the `Customers` table, SQLite will reject the insertion to maintain data integrity.

---

## 🧑‍💻 **Inserting Data with Foreign Keys**

When inserting data, the foreign key ensures that only valid references are made between tables.

### Example: Inserting Data into the `Customers` and `Orders` Tables

1. First, insert data into the `Customers` table:

```sql
-- Insert a customer into the Customers table
INSERT INTO Customers (name, email) 
VALUES ('Alice', 'alice@example.com');
```

2. Now, insert an order that references the customer:

```sql
-- Insert an order into the Orders table
INSERT INTO Orders (order_date, amount, customer_id) 
VALUES ('2025-04-11', 99.99, 1);  -- Referencing customer_id = 1
```

- Here, `customer_id = 1` in the `Orders` table refers to the `customer_id = 1` in the `Customers` table. If you try to insert an order with a `customer_id` that does not exist in the `Customers` table, it will fail.

---

## 📋 **Foreign Key Actions**

Foreign keys also define **actions** that should be performed when the referenced data is updated or deleted. These actions are specified using the `ON DELETE` and `ON UPDATE` clauses.

### **Actions:**
- **CASCADE:** Automatically delete or update the corresponding rows in the child table (related table).
- **SET NULL:** Set the foreign key to `NULL` in the child table when the referenced row is deleted or updated.
- **NO ACTION:** Do nothing. This is the default behavior.
- **RESTRICT:** Prevent the delete or update if there are dependent rows in the child table.

### **Example: Using Foreign Key Actions**

Let's modify the `Orders` table to add a `ON DELETE CASCADE` action.

```sql
-- Create the Orders table with a CASCADE delete action
CREATE TABLE Orders (
    order_id INTEGER PRIMARY KEY,
    order_date TEXT,
    amount REAL,
    customer_id INTEGER,
    FOREIGN KEY (customer_id) 
        REFERENCES Customers (customer_id) 
        ON DELETE CASCADE
);
```

Now, if a **customer** is deleted from the `Customers` table, all their **orders** in the `Orders` table will automatically be deleted due to the `ON DELETE CASCADE` rule.

---

## 🔄 **Foreign Key Example: DELETE and UPDATE**

### **CASCADE Example:**

1. **Delete a Customer:**

```sql
-- Delete a customer from the Customers table
DELETE FROM Customers WHERE customer_id = 1;
```

Since we set `ON DELETE CASCADE`, this will **automatically delete** all orders associated with that customer in the `Orders` table.

2. **Update a Customer:**

```sql
-- Update a customer's email
UPDATE Customers 
SET email = 'newemail@example.com' 
WHERE customer_id = 1;
```

If we had set `ON UPDATE CASCADE`, this would automatically **update** all related orders in the `Orders` table (if necessary). But in our case, no such action was specified, so only the customer record would update.

---

## 🚨 **Common Errors with Foreign Keys**

1. **Foreign Key Constraint Failed:**
   This error occurs if you try to insert a value into a foreign key column that does not exist in the referenced table. For example, trying to insert an order with a `customer_id` that doesn’t exist in the `Customers` table will result in this error.

   ```sql
   -- This will fail because there is no customer with customer_id = 99
   INSERT INTO Orders (order_date, amount, customer_id) 
   VALUES ('2025-04-11', 50.0, 99);
   ```

2. **Disabling Foreign Key Constraints:**
   If foreign key constraints are disabled (i.e., `PRAGMA foreign_keys = OFF;`), SQLite will not enforce foreign key relationships, which could result in inconsistent data.

   - Always make sure that foreign key constraints are enabled using the `PRAGMA foreign_keys = ON;` command.

---

## 💡 **Key Takeaways**
- **Foreign Keys** link two tables and ensure that data is consistent across them.
- **Foreign Key Constraints** are disabled by default, so you must enable them using `PRAGMA foreign_keys = ON;`.
- Foreign key actions (like `ON DELETE CASCADE`) define what happens when the referenced data is updated or deleted.
- **File-level integrity** helps ensure that relationships between tables are maintained automatically by SQLite.
