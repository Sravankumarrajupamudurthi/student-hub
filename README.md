#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX 100

// Structure for Student
struct Student {
    char name[50];
    char course[30];
    int year;
    float sgpa;
    char enrollmentNo[20];
};

struct Student students[MAX];
int count = 0;  // how many students added so far

// Function to add a student
void addStudent() {
    if(count >= MAX) {
        printf("\nDatabase full! Cannot add more students.\n");
        return;
    }

    printf("\n--- Enter details of Student %d ---\n", count + 1);

    getchar(); // clear input buffer
    printf("Enter Name: ");
    fgets(students[count].name, sizeof(students[count].name), stdin);
    students[count].name[strcspn(students[count].name, "\n")] = 0;

    printf("Enter Course: ");
    fgets(students[count].course, sizeof(students[count].course), stdin);
    students[count].course[strcspn(students[count].course, "\n")] = 0;

    printf("Enter Year: ");
    scanf("%d", &students[count].year);

    printf("Enter SGPA: ");
    scanf("%f", &students[count].sgpa);

    getchar(); // consume leftover newline
    printf("Enter Enrollment Number: ");
    fgets(students[count].enrollmentNo, sizeof(students[count].enrollmentNo), stdin);
    students[count].enrollmentNo[strcspn(students[count].enrollmentNo, "\n")] = 0;

    count++;
    printf("\nStudent added successfully!\n");
}

// Function to display all students
void displayStudents() {
    if(count == 0) {
        printf("\nNo student records available.\n");
        return;
    }

    printf("\n===== Student Records =====\n");
    for(int i = 0; i < count; i++) {
        printf("\nStudent %d:\n", i+1);
        printf("Name: %s\n", students[i].name);
        printf("Course: %s\n", students[i].course);
        printf("Year: %d\n", students[i].year);
        printf("SGPA: %.2f\n", students[i].sgpa);
        printf("Enrollment No: %s\n", students[i].enrollmentNo);
    }
}

int main() {
    int choice;

    while(1) {
        printf("\n==== Student Management Menu ====\n");
        printf("1. Add Student\n");
        printf("2. View All Students\n");
        printf("3. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1: addStudent(); break;
            case 2: displayStudents(); break;
            case 3: printf("\nExiting... Goodbye!\n"); exit(0);
            default: printf("\nInvalid choice! Try again.\n");
        }
    }

    return 0;
}
