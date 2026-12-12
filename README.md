# CGPA_calculator

# DATE : 12.12.2026
# REG NO : 212225040092 - GAYATHRI C , 212225040460 - TAMILSELVI P

# CGPA CALCULATOR USING FLEX AND BISON

## AIM

To develop a menu-driven CGPA Calculator using Flex and Bison that accepts grades and credits for multiple semesters, calculates semester-wise GPA, and computes the final CGPA.

## ALGORITHM

1. Start the program.
2. Initialize semester number, total credits and total grade points.
3. Display the menu with three options: Add Subject, Next Semester and Finish Program.
4. If the user selects option 1, accept the subject grade and credit.
5. Convert the grade into numerical grade points using the `grade_to_point()` function.
6. Calculate the product of grade points and credits.
7. Update the semester and overall totals.
8. If the user selects option 2, calculate and display the semester GPA and move to the next semester.
9. If the user selects option 3, calculate and display the final CGPA.
10. Stop the program.

## FORMULA

GPA = Σ (Grade Point × Credit) / Σ Credit

CGPA = Total Grade Points / Total Credits

## PROGRAM

### FLEX FILE (activity_0092.l)

```c
%{
#include "activity_0092.tab.h"
#include <string.h>
#include <stdlib.h>
%}

%x SUBJECT

%%
<INITIAL>[ \t\r\n]+ ;

<INITIAL>"1" {
    BEGIN(SUBJECT);
    return '1';
}

<INITIAL>"2" {
    return '2';
}

<INITIAL>"3" {
    return '3';
}

<SUBJECT>"O" {
    strcpy(yylval.grade, "O");
    return GRADE;
}

<SUBJECT>"A+" {
    strcpy(yylval.grade, "A+");
    return GRADE;
}

<SUBJECT>"A" {
    strcpy(yylval.grade, "A");
    return GRADE;
}

<SUBJECT>"B+" {
    strcpy(yylval.grade, "B+");
    return GRADE;
}

<SUBJECT>"B" {
    strcpy(yylval.grade, "B");
    return GRADE;
}

<SUBJECT>"C" {
    strcpy(yylval.grade, "C");
    return GRADE;
}

<SUBJECT>"P" {
    strcpy(yylval.grade, "P");
    return GRADE;
}

<SUBJECT>"F" {
    strcpy(yylval.grade, "F");
    return GRADE;
}

<SUBJECT>[0-9]+ {
    yylval.credit = atoi(yytext);
    BEGIN(INITIAL);
    return NUMBER;
}

<SUBJECT>[ \t\r\n]+ ;

. {
    return yytext[0];
}
%%

int yywrap()
{
    return 1;
}
```

### BISON FILE (activity_0092.y)

```c
%{
#include <stdio.h>
#include <string.h>

int yylex(void);
void yyerror(const char *s);

int sem = 1;
int totalCredits = 0;
float totalPoints = 0;
int semCredits = 0;
float semPoints = 0;

char currentGrade[10];
int currentCredit;

int grade_to_point(char grade[])
{
    if(strcmp(grade,"O")==0) return 10;
    if(strcmp(grade,"A+")==0) return 9;
    if(strcmp(grade,"A")==0) return 8;
    if(strcmp(grade,"B+")==0) return 7;
    if(strcmp(grade,"B")==0) return 6;
    if(strcmp(grade,"C")==0) return 5;
    if(strcmp(grade,"P")==0) return 4;
    if(strcmp(grade,"F")==0) return 0;
    return 0;
}

void addSubject(char grade[], int credit)
{
    int point = grade_to_point(grade);

    semPoints += point * credit;
    semCredits += credit;

    totalPoints += point * credit;
    totalCredits += credit;

    printf("Subject added: Grade %s, Credit %d\n",
           grade, credit);
}

void nextSemester()
{
    if(semCredits > 0)
    {
        printf("Semester %d GPA = %.2f\n",
               sem, semPoints / semCredits);

        sem++;
        semPoints = 0;
        semCredits = 0;
    }
    else
    {
        printf("No subjects entered!\n");
    }
}

void finishProgram()
{
    if(semCredits > 0)
        printf("Semester %d GPA = %.2f\n",
               sem, semPoints / semCredits);

    if(totalCredits > 0)
        printf("Final CGPA = %.2f\n",
               totalPoints / totalCredits);
    else
        printf("No subjects entered!\n");
}
%}

%union {
    char grade[10];
    int credit;
}

%token <grade> GRADE
%token <credit> NUMBER

%%

program:
    menu
    ;

menu:
      /* Empty */

    | menu '1' subject
      {
          addSubject(currentGrade, currentCredit);
      }

    | menu '2'
      {
          nextSemester();

          printf("\n1. Add Subject\n");
          printf("2. Next Semester\n");
          printf("3. Finish Program\n");
      }

    | menu '3'
      {
          finishProgram();
          YYACCEPT;
      }
    ;

subject:
    GRADE NUMBER
    {
        strcpy(currentGrade, $1);
        currentCredit = $2;
    }
    ;

%%

void yyerror(const char *s)
{
    printf("Invalid input: %s\n", s);
}

int main()
{
    printf("===== CGPA CALCULATOR =====\n");

    printf("1. Add Subject\n");
    printf("2. Next Semester\n");
    printf("3. Finish Program\n");

    yyparse();

    return 0;
}
```

## OUTPUT
<img width="1917" height="1078" alt="Screenshot 2026-12-12 101223" src="https://github.com/user-attachments/assets/b25253cd-ce8c-401d-94b9-94d6122403c9" />


## RESULT

Thus, the CGPA Calculator was successfully implemented using Flex and Bison. The program accepts grades and credits for multiple semesters, calculates semester-wise GPA, and displays the final CGPA using a menu-driven interface.
