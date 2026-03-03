# TASK-2import java.util.Scanner;

class Student {
    String name;
    float[] marks = new float[3];
    float average;
    String grade;

    Student(String name, float[] marks) {
        this.name = name;
        this.marks = marks;
    }

      void calculateAverage() {
        float sum = 0;
        for (float mark : marks) {
            sum += mark;
        }
        average = sum / marks.length;
    }

    void assignGrade() {
        if (average >= 90) {
            grade = "A";
        } else if (average >= 75) {
            grade = "B";
        } else if (average >= 50) {
            grade = "C";
        } else {
            grade = "Fail";
        }
    }

    void displayReport() {
        System.out.println("\n------ Student Report ------");
        System.out.println("Name   : " + name);
        System.out.print("Marks  : ");
        for (float mark : marks) {
            System.out.print(mark + " ");
        }
        System.out.println();
        System.out.printf("Average: %.2f\n", average);
        System.out.println("Grade  : " + grade);
        System.out.println("-----------------------------");
    }
}

public class StudentGradeManagement {
    public static void main(String[] args) {
        try (Scanner sc = new Scanner(System.in)) {
            System.out.print("Enter student name: ");
            String name = sc.nextLine();
            float[] marks = new float[3];
            for (int i = 0; i < 3; i++) {
                System.out.print("Enter marks for subject " + (i + 1) + ": ");
                marks[i] = sc.nextFloat();
            }
            Student student = new Student(name, marks);
            student.calculateAverage();
            student.assignGrade();
            student.displayReport();
        }
    }
}
