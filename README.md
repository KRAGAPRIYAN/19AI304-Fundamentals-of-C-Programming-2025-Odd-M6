# 19AI304 – Fundamentals of C Programming – 2025 Odd – M6
# IAPR-6 – Module 6 – FoC

## Name : K RAGAPRIYAN
## Reg.No: 212225040323

## 11. Implementation of the Concept of Pointer to Function
## 12. Implementation of Programs Using Structure and Union
## 13. Implementation of Programs for Different Storage Classes

---

# Ex.No: 26

**Date:** 04/12/2026

**Problem Statement:**

Develop a C program using static storage class in a function with a parameter and without a return value to display the incremental float values as indicated in the following output.

| Input | Output |
|---|---|
| 1 | 101.25  201.50  301.75  402.00  502.75 |

### Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:**
- **a.** Declare an integer variable `input` to store the user's number.
- **b.** Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.

**Step 4:** Read an integer from the user and store it in `input`.

**Step 5:** Call the function `display(input)` five times.

**Step 6:** Inside the `display()` function, for each call:
- **a.** Calculate the sum of `base` and `n`.
- **b.** Display the value.
- **c.** Increase the value of `base` by 100.25.

**Step 7:** Repeat Step 6 for all function calls.

**Step 8:** Stop.

### Program:

```c
#include <stdio.h>

void display(int n)
{
    static float base = 100.25;

    printf("%.2f  ", base + n);

    base = base + 100.25;
}

int main()
{
    int input, i;

    printf("Enter an integer: ");
    scanf("%d", &input);

    for (i = 0; i < 5; i++)
    {
        display(input);
    }

    return 0;
}
```

### Output:

```text
Enter an integer: 1
101.25  201.50  301.75  402.00  502.25
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M6
# IAPR-6 – Module 6 – FoC

# Ex.No: 27

**Date:** 04/12/2026

**Problem Statement:**

Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.

### Aim:
To implement a C program that uses function pointers to perform arithmetic operations (addition, subtraction, multiplication, and division) on two integers based on the user's choice.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Declare four functions to perform arithmetic operations:
- `add(int a, int b)`
- `subtract(int a, int b)`
- `multiply(int a, int b)`
- `divide(int a, int b)`

**Step 4:** Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.

**Step 5:** Input two integers from the user (`num1` and `num2`).

**Step 6:** Display a menu for the user to choose an operation:
- Add
- Subtract
- Multiply
- Divide

**Step 7:** Read the user's choice.

**Step 8:** Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user's choice.
- **Step 8.1:** If the choice is 4 (divide), check whether the second number is zero. If yes, display an error and terminate.
- **Step 8.2:** If the choice is invalid, display an error and terminate.

**Step 9:** Call the function using the function pointer and store the result in a variable `result`.

**Step 10:** Display the result.

**Step 11:** Stop.

### Program:

```c
#include <stdio.h>

int add(int a, int b)
{
    return a + b;
}

int subtract(int a, int b)
{
    return a - b;
}

int multiply(int a, int b)
{
    return a * b;
}

int divide(int a, int b)
{
    return a / b;
}

int main()
{
    int num1, num2, choice, result;
    int (*operation)(int, int);

    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    printf("\n1. Addition");
    printf("\n2. Subtraction");
    printf("\n3. Multiplication");
    printf("\n4. Division");

    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    switch (choice)
    {
        case 1:
            operation = add;
            break;

        case 2:
            operation = subtract;
            break;

        case 3:
            operation = multiply;
            break;

        case 4:
            if (num2 == 0)
            {
                printf("Division by zero is not possible.\n");
                return 0;
            }
            operation = divide;
            break;

        default:
            printf("Invalid choice.\n");
            return 0;
    }

    result = operation(num1, num2);

    printf("Result = %d\n", result);

    return 0;
}
```

### Output:

```text
Enter two integers: 20 10

1. Addition
2. Subtraction
3. Multiplication
4. Division
Enter your choice: 1
Result = 30
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M6
# IAPR-6 – Module 6 – FoC

# Ex.No: 28

**Date:** 04/12/2026

**Problem Statement:**

Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.

### Aim:
To develop and implement a C program that uses a structure to store employee details (employee number, employee name, and salary) and determine the employee(s) with the highest salary.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Define a structure `employee` with the following members:
- `eno` (employee number)
- `ename` (employee name)
- `salary` (employee salary)

**Step 4:** Declare an array of structures to store details of multiple employees.

**Step 5:** Input the number of employees, `n`.

**Step 6:** For each employee (`i = 0` to `n-1`), do the following:
- **Step 6.1:** Input employee number.
- **Step 6.2:** Input employee name (allow spaces).
- **Step 6.3:** Input employee salary.
- **Step 6.4:** Print the entered details for verification (optional).

**Step 7:** Initialize a variable `high` with the salary of the first employee.

**Step 8:** For each employee (`i = 1` to `n-1`), do the following:
- **Step 8.1:** Compare the employee's salary with `high`.
- **Step 8.2:** If the salary is greater than `high`, update `high` with that salary.

**Step 9:** Print the details of employee(s) whose salary matches `high`:
- **Step 9.1:** Loop through all employees.
- **Step 9.2:** If an employee's salary equals `high`, print the employee number, name, and salary.

**Step 10:** Stop.

### Program:

```c
#include <stdio.h>

struct employee
{
    int eno;
    char ename[50];
    float salary;
};

int main()
{
    struct employee emp[100];
    int n, i;
    float high;

    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100)
    {
        printf("Invalid number of employees.\n");
        return 0;
    }

    for (i = 0; i < n; i++)
    {
        printf("\nEnter details of employee %d:\n", i + 1);

        printf("Employee number: ");
        scanf("%d", &emp[i].eno);

        printf("Employee name: ");
        scanf(" %49[^\n]", emp[i].ename);

        printf("Salary: ");
        scanf("%f", &emp[i].salary);
    }

    high = emp[0].salary;

    for (i = 1; i < n; i++)
    {
        if (emp[i].salary > high)
        {
            high = emp[i].salary;
        }
    }

    printf("\nEmployee(s) with the highest salary:\n");

    for (i = 0; i < n; i++)
    {
        if (emp[i].salary == high)
        {
            printf("\nEmployee Number: %d\n", emp[i].eno);
            printf("Employee Name: %s\n", emp[i].ename);
            printf("Salary: %.2f\n", emp[i].salary);
        }
    }

    return 0;
}
```

### Output:

```text
Enter the number of employees: 3

Enter details of employee 1:
Employee number: 101
Employee name: Arun Kumar
Salary: 25000

Enter details of employee 2:
Employee number: 102
Employee name: Priya
Salary: 35000

Enter details of employee 3:
Employee number: 103
Employee name: Ravi
Salary: 30000

Employee(s) with the highest salary:

Employee Number: 102
Employee Name: Priya
Salary: 35000.00
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M6
# IAPR-6 – Module 6 – FoC

# Ex.No: 29

**Date:** 04/12/2026

**Problem Statement:**

Create a C program to calculate the present age of a person by passing a structure as a reference.

### Aim:
To create a C program that uses a structure to store the current date and birth date, and to calculate the person's present age in years, months, and days by passing the structure as a reference.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Define a structure named `date` with members to store:
- Current date (`c_date`, `c_month`, `c_year`)
- Birth date (`b_date`, `b_month`, `b_year`)
- Calculated age (`cal_date`, `cal_month`, `cal_year`)

**Step 4:** Initialize a structure variable with the current date and birth date values.

**Step 5:** Pass the structure variable to a function `findAge()` by reference using a structure pointer.

**Step 6:** Inside `findAge()`:
- **a.** Declare an integer array `month[]` to store the number of days in each month.
- **b.** If the birth date is greater than the current date:
  - Add the number of days of the previous month to the current date.
  - Decrease the current month by 1.
- **c.** If the birth month is greater than the current month:
  - Decrease the current year by 1.
  - Add 12 to the current month.
- **d.** Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.

**Step 7:** Return the structure pointer containing the calculated age.

**Step 8:** Display the calculated age (years, months, and days) in the `main()` function.

**Step 9:** Stop.

### Program:

```c
#include <stdio.h>

struct date
{
    int c_date, c_month, c_year;
    int b_date, b_month, b_year;
    int cal_date, cal_month, cal_year;
};

struct date *findAge(struct date *d)
{
    int month[] = {0, 31, 28, 31, 30, 31, 30,
                   31, 31, 30, 31, 30, 31};

    int leap;

    leap = (d->c_year % 400 == 0) ||
           (d->c_year % 4 == 0 && d->c_year % 100 != 0);

    if (leap)
        month[2] = 29;

    if (d->c_date < d->b_date)
    {
        d->c_date += month[d->c_month - 1];
        d->c_month--;
    }

    if (d->c_month < d->b_month)
    {
        d->c_year--;
        d->c_month += 12;
    }

    d->cal_date = d->c_date - d->b_date;
    d->cal_month = d->c_month - d->b_month;
    d->cal_year = d->c_year - d->b_year;

    return d;
}

int main()
{
    struct date d;

    printf("Enter the current date (DD MM YYYY): ");
    scanf("%d %d %d", &d.c_date, &d.c_month, &d.c_year);

    printf("Enter the birth date (DD MM YYYY): ");
    scanf("%d %d %d", &d.b_date, &d.b_month, &d.b_year);

    findAge(&d);

    printf("\nPresent age:\n");
    printf("Years  = %d\n", d.cal_year);
    printf("Months = %d\n", d.cal_month);
    printf("Days   = %d\n", d.cal_date);

    return 0;
}
```

### Output:

```text
Enter the current date (DD MM YYYY): 13 12 2026
Enter the birth date (DD MM YYYY): 20 5 2005

Present age:
Years  = 21
Months = 6
Days   = 23
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

# 19AI304 – Fundamentals of C Programming – 2025 Odd – M6
# IAPR-6 – Module 6 – FoC

# Ex.No: 30

**Date:** 04/12/2026

**Problem Statement:**

Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.

### Aim:
To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character formats.

### Algorithm:

**Step 1:** Start.

**Step 2:** Include the standard input-output library: `#include <stdio.h>`.

**Step 3:** Define a union `abc` with the following members:
- `int a`
- `char b`

**Step 4:** Declare a union variable `var` of type `union abc`.

**Step 5:** Declare a pointer `ptr` of type `union abc *`.

**Step 6:** Assign the address of `var` to `ptr`.

**Step 7:** Store an integer value (e.g., 90) in `var.a`.

**Step 8:** Access and print the value of `a` using the pointer `ptr` in integer format.

**Step 9:** Access and print the same stored value using the pointer `ptr` in character format.

**Step 10:** Stop.

### Program:

```c
#include <stdio.h>

union abc
{
    int a;
    char b;
};

int main()
{
    union abc var;
    union abc *ptr;

    ptr = &var;

    var.a = 90;

    printf("Integer value = %d\n", ptr->a);
    printf("Character value = %c\n", ptr->a);

    return 0;
}
```

### Output:

```text
Integer value = 90
Character value = Z
```

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.