# program-108
import sqlite3

try:
    # Connect to an in-memory SQLite database
    conn = sqlite3.connect(':memory:')
    print("\nMemory database created and connected to SQLite.")

    # Create a cursor object to execute queries
    cursor = conn.cursor()

    # Execute query to get SQLite version
    cursor.execute("SELECT sqlite_version();")
    version = cursor.fetchone()[0]

    print("\nSQLite Database Version is:", version)

except sqlite3.Error as error:
    print("\nError while connecting to SQLite:", error)

finally:
    if conn:
        conn.close()
        print("\nThe SQLite connection is closed.")
output
Memory database created and connected to SQLite.

SQLite Database Version is: 3.41.2

The SQLite connection is closed.
