# C-programming2


1.Write a C program to traverse a 2D matrix and print the values until a negative number is found. Use break statement.

```
#include <stdio.h>

int main() {
    int rows, cols;

    printf("Enter number of rows and columns: ");
    scanf("%d %d", &rows, &cols);

    int matrix[rows][cols];

    printf("Enter matrix elements:\n");
    for(int i = 0; i < rows; i++) {
        for(int j = 0; j < cols; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    printf("Traversed elements until negative number:\n");

    for(int i = 0; i < rows; i++) {
        for(int j = 0; j < cols; j++) {
            if(matrix[i][j] < 0) {
                break;
            }
            printf("%d ", matrix[i][j]);
        }
        if(i < rows) {
            int flag = 0;
            for(int j = 0; j < cols; j++) {
                if(matrix[i][j] < 0) {
                    flag = 1;
                    break;
                }
            }
            if(flag == 1) {
                break; 
            }
        }
    }

    return 0;
}
```
## Output
<img width="1566" height="917" alt="image" src="https://github.com/user-attachments/assets/bd9b73ad-ca6f-43cc-af4b-459ce1116724" />

2.Write a C program to print the numbers from 1 to 100 but avoid printing multiples of 3 and number containing digit 5(5,15,25,35,..). Use continue in the program.

```
#include <stdio.h>

int main() {
    for(int i = 1; i <= 100; i++) {

        if(i % 3 == 0) {
            continue;
        }
        int temp = i;
        int hasFive = 0;

        while(temp > 0) {
            if(temp % 10 == 5) {
                hasFive = 1;
                break;
            }
            temp /= 10;
        }

        if(hasFive) {
            continue;
        }

        printf("%d ", i);
    }

    return 0;
}
```
## Output
<img width="808" height="269" alt="image" src="https://github.com/user-attachments/assets/49e879ef-244d-465e-aa3c-7ecce32d0169" />

3. Write a C program that performs division of two user inputs and uses goto  to handle errors like division by zero or invalid input by redirecting control for re-entry.

```
#include <stdio.h>

int main() {
    float num1, num2, result;
    int status;

start:  

    printf("Enter two numbers: ");

    status = scanf("%f %f", &num1, &num2);

    if(status != 2) {
        printf("Invalid input! Please enter numeric values.\n");

        while(getchar() != '\n');

        goto start;
    }

    if(num2 == 0) {
        printf("Error: Division by zero is not allowed.\n");
        goto start;
    }

    result = num1 / num2;
    printf("Result = %.2f\n", result);

    return 0;
}
```

## Output
<img width="496" height="256" alt="image" src="https://github.com/user-attachments/assets/b821d37b-f854-46d9-9e83-f5dd8544fd04" />

4. Write a C program for a number guessing game where the loop continues for wrong guesses, breaks on a correct guess, and exits the program using return if the user enters -1.

```
#include <stdio.h>

int main() {
    int secret = 7; 
    int guess;

    printf("Number Guessing Game\n");
    printf("Guess the number (Enter -1 to exit):\n");

    while(1) { 
        printf("Enter your guess: ");
        scanf("%d", &guess);

        if(guess == -1) {
            printf("Game exited by user.\n");
            return 0;
        }

        if(guess == secret) {
            printf("Congratulations! You guessed correctly.\n");
            break;
        }

        printf("Wrong guess! Try again.\n");
    }

    return 0;
}
```

## Output
<img width="613" height="358" alt="image" src="https://github.com/user-attachments/assets/a5e13cfd-8e24-41e4-89ad-d9f498601c5b" />


5. Write a C program that iterates through an array and, within a loop, uses continue  to skip negative elements, break when a zero is encountered, and return to exit the program if an element greater than 100 is found, then print the resulting behavior for the array {10, -5, 20, 0, 150, 30}.

```
#include <stdio.h>

int main() {
    int arr[] = {10, -5, 20, 0, 150, 30};
    int n = 6;

    printf("Processing array elements:\n");

    for(int i = 0; i < n; i++) {

        if(arr[i] < 0) {
            continue;
        }

        if(arr[i] > 100) {
            printf("Element greater than 100 found (%d). Exiting program.\n", arr[i]);
            return 0;
        }

        if(arr[i] == 0) {
            printf("Zero encountered. Stopping loop.\n");
            break;
        }

        printf("%d ", arr[i]);
    }

    return 0;
}
```

## Output
<img width="677" height="406" alt="image" src="https://github.com/user-attachments/assets/646df302-3cc1-46ef-b07d-ee8f1a93d5da" />

