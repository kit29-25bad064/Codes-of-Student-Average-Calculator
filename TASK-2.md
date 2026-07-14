**SOURCE CODE:**



package intern;



import java.util.Scanner;



public class StudentGradeCalculator {

&#x20;   public static void main(String\[] args) {



&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.print("Enter the number of subjects: ");

&#x20;       int subjects = sc.nextInt();



&#x20;       int totalMarks = 0;

&#x20;       for (int i = 1; i <= subjects; i++) {

&#x20;           System.out.print("Enter marks for Subject " + i + " (out of 100): ");

&#x20;           int marks = sc.nextInt();



&#x20;           while (marks < 0 || marks > 100) {

&#x20;               System.out.print("Invalid marks! Enter marks between 0 and 100: ");

&#x20;               marks = sc.nextInt();

&#x20;           }



&#x20;           totalMarks += marks;

&#x20;       }



&#x20;       double averagePercentage = (double) totalMarks / subjects;



&#x20;       char grade;



&#x20;       if (averagePercentage >= 90) {

&#x20;           grade = 'A';

&#x20;       } else if (averagePercentage >= 80) {

&#x20;           grade = 'B';

&#x20;       } else if (averagePercentage >= 70) {

&#x20;           grade = 'C';

&#x20;       } else if (averagePercentage >= 60) {

&#x20;           grade = 'D';

&#x20;       } else {

&#x20;           grade = 'F';

&#x20;       }



&#x20;       System.out.println("\\n----- RESULT -----");

&#x20;       System.out.println("Total Marks: " + totalMarks);

&#x20;       System.out.printf("Average Percentage: %.2f%%\\n", averagePercentage);

&#x20;       System.out.println("Grade: " + grade);



&#x20;       sc.close();

&#x20;   }

}

