# Hr-application
import psycopg2

# Database connection details
DB_NAME = "hr_analytics"
DB_USER = "postgres"  # Replace with your PostgreSQL username
DB_PASS = "Bhavika@12345"  # Replace with your PostgreSQL password
DB_HOST = "localhost"
DB_PORT = "5432"

def get_db_connection():
    """Establishes and returns a connection to the PostgreSQL database."""
    try:
        conn = psycopg2.connect(
            dbname=DB_NAME,
            user=DB_USER,
            password=DB_PASS,
            host=DB_HOST,
            port=DB_PORT
        )
        return conn
    except psycopg2.OperationalError as e:
        print(f"Error connecting to the database: {e}")
        return None

# --- CRUD Principles: READ Operations ---

def read_all_employees(department_filter=None, sort_by=None, sort_order='DESC'):
    """
    Fetches employee data with optional filtering and sorting.
    
    Args:
        department_filter (str): Filters employees by department. If None, all departments are included.
        sort_by (str): Column name to sort by ('salary' or 'hire_date').
        sort_order (str): Sort order ('ASC' or 'DESC').
    """
    conn = get_db_connection()
    if not conn:
        return []

    try:
        cur = conn.cursor()
        query = "SELECT employee_id, first_name, last_name, department, hire_date, salary FROM employees"
        
        params = []
        if department_filter and department_filter != "All":
            query += " WHERE department = %s"
            params.append(department_filter)
        
        if sort_by in ['salary', 'hire_date']:
            query += f" ORDER BY {sort_by} {sort_order}"
        
        cur.execute(query, params)
        employees = cur.fetchall()
        cur.close()
        return employees
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error while reading employee data: {error}")
        return []
    finally:
        if conn:
            conn.close()

def get_unique_departments():
    """Fetches a list of all unique departments."""
    conn = get_db_connection()
    if not conn:
        return []
    try:
        cur = conn.cursor()
        cur.execute("SELECT DISTINCT department FROM employees ORDER BY department")
        departments = [row[0] for row in cur.fetchall()]
        cur.close()
        return ["All"] + departments
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error fetching departments: {error}")
        return ["All"]
    finally:
        if conn:
            conn.close()

# --- Aggregation & Business Insights ---

def get_employee_count():
    """Returns the total number of employees."""
    conn = get_db_connection()
    if not conn:
        return 0
    try:
        cur = conn.cursor()
        cur.execute("SELECT COUNT(*) FROM employees")
        count = cur.fetchone()[0]
        cur.close()
        return count
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error fetching employee count: {error}")
        return 0
    finally:
        if conn:
            conn.close()

def get_total_salary_expense():
    """Returns the sum of all employee salaries."""
    conn = get_db_connection()
    if not conn:
        return 0
    try:
        cur = conn.cursor()
        cur.execute("SELECT SUM(salary) FROM employees")
        total_salary = cur.fetchone()[0]
        cur.close()
        return total_salary if total_salary else 0
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error fetching total salary: {error}")
        return 0
    finally:
        if conn:
            conn.close()

def get_average_salary():
    """Returns the average salary of all employees."""
    conn = get_db_connection()
    if not conn:
        return 0
    try:
        cur = conn.cursor()
        cur.execute("SELECT AVG(salary) FROM employees")
        avg_salary = cur.fetchone()[0]
        cur.close()
        return avg_salary if avg_salary else 0
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error fetching average salary: {error}")
        return 0
    finally:
        if conn:
            conn.close()

def get_min_max_salaries():
    """Returns the minimum and maximum salaries."""
    conn = get_db_connection()
    if not conn:
        return (None, None)
    try:
        cur = conn.cursor()
        cur.execute("SELECT MIN(salary), MAX(salary) FROM employees")
        min_salary, max_salary = cur.fetchone()
        cur.close()
        return (min_salary, max_salary)
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error fetching min/max salaries: {error}")
        return (None, None)
    finally:
        if conn:
            conn.close()
