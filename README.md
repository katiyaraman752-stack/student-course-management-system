# student-course-management-system
this code is for entring roll number 
import java.util.*;
import java.io.*;
import java.util.concurrent.*;

// Custom Exception
class InvalidInputException extends Exception {
    public InvalidInputException(String message) {
        super(message);
    }
}

class Student {
    private int studentId;
    private String name;
    private String email;

    public Student(int studentId, String name, String email) {
        this.studentId = studentId;
        this.name = name;
        this.email = email;
    }

    public int getStudentId() { return studentId; }
    public String getName() { return name; }
    public String getEmail() { return email; }

    @Override
    public String toString() {
        return "Student ID: " + studentId + ", Name: " + name + ", Email: " + email;
    }
}

class Course {
    private int courseId;
    private String courseName;
    private double fee;

    public Course(int courseId, String courseName, double fee) {
        this.courseId = courseId;
        this.courseName = courseName;
        this.fee = fee;
    }

    public int getCourseId() { return courseId; }
    public String getCourseName() { return courseName; }
    public double getFee() { return fee; }

    @Override
    public String toString() {
        return "Course ID: " + courseId + ", Name: " + courseName + ", Fee: ₹" + fee;
    }
}

// Enrollment Processor using Thread
class EnrollmentProcessor implements Runnable {
    private Student student;
    private Course course;
    private Map<Integer, List<Course>> enrollments;

    public EnrollmentProcessor(Student student, Course course, Map<Integer, List<Course>> enrollments) {
        this.student = student;
        this.course = course;
        this.enrollments = enrollments;
    }

    @Override
    public void run() {
        try {
            System.out.println("\n[Processing] Enrolling " + student.getName() + " in " + course.getCourseName() + "...");
            Thread.sleep(1500); // Simulate processing time

            enrollments.computeIfAbsent(student.getStudentId(), k -> new ArrayList<>()).add(course);
            System.out.println("✓ Success: " + student.getName() + " enrolled in " + course.getCourseName());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            System.out.println("✗ Enrollment processing interrupted!");
        }
    }
}

public class StudentCourseManagementSystem {
    private static List<Student> students = new ArrayList<>();
    private static List<Course> courses = new ArrayList<>();
    private static Map<Integer, List<Course>> enrollments = new HashMap<>();
    private static Scanner scanner = new Scanner(System.in);
    private static int studentCounter = 1;
    private static int courseCounter = 1;

    public static void main(String[] args) {
        System.out.println("========================================");
        System.out.println("   STUDENT & COURSE MANAGEMENT SYSTEM   ");
        System.out.println("========================================");

        loadData(); // Load from file if exists (Bonus)

        while (true) {
            printMenu();
            try {
                int choice = Integer.parseInt(scanner.nextLine().trim());

                switch (choice) {
                    case 1: addStudent(); break;
                    case 2: addCourse(); break;
                    case 3: enrollStudent(); break;
                    case 4: viewStudents(); break;
                    case 5: viewEnrollments(); break;
                    case 6: processEnrollmentAsync(); break;
                    case 7: saveAndExit(); break;
                    default: System.out.println("❌ Invalid choice! Please select 1-7.");
                }
            } catch (NumberFormatException e) {
                System.out.println("❌ Please enter a valid number!");
            } catch (Exception e) {
                System.out.println("❌ Error: " + e.getMessage());
            }
        }
    }

    private static void printMenu() {
        System.out.println("\n------------------- MENU -------------------");
        System.out.println("1. Add Student");
        System.out.println("2. Add Course");
        System.out.println("3. Enroll Student (Immediate)");
        System.out.println("4. View All Students");
        System.out.println("5. View Enrollments");
        System.out.println("6. Process Enrollment (Async - Thread)");
        System.out.println("7. Exit");
        System.out.print("Enter your choice: ");
    }

    private static void addStudent() throws InvalidInputException {
        System.out.print("Enter Student Name: ");
        String name = scanner.nextLine().trim();
        if (name.isEmpty()) throw new InvalidInputException("Name cannot be empty!");

        System.out.print("Enter Email: ");
        String email = scanner.nextLine().trim();
        if (!email.contains("@")) throw new InvalidInputException("Invalid email format!");

        Student student = new Student(studentCounter++, name, email);
        students.add(student);
        System.out.println("✓ Student added successfully! ID: " + student.getStudentId());
    }

    private static void addCourse() throws InvalidInputException {
        System.out.print("Enter Course Name: ");
        String courseName = scanner.nextLine().trim();
        if (courseName.isEmpty()) throw new InvalidInputException("Course name cannot be empty!");

        System.out.print("Enter Course Fee: ₹");
        double fee = Double.parseDouble(scanner.nextLine().trim());
        if (fee <= 0) throw new InvalidInputException("Fee must be positive!");

        Course course = new Course(courseCounter++, courseName, fee);
        courses.add(course);
        System.out.println("✓ Course added successfully! ID: " + course.getCourseId());
    }

    private static void enrollStudent() throws InvalidInputException {
        if (students.isEmpty() || courses.isEmpty()) {
            System.out.println("❌ No students or courses available!");
            return;
        }

        viewStudents();
        System.out.print("Enter Student ID to enroll: ");
        int studentId = Integer.parseInt(scanner.nextLine().trim());

        Student student = findStudentById(studentId);
        if (student == null) throw new InvalidInputException("Student not found!");

        viewCourses();
        System.out.print("Enter Course ID: ");
        int courseId = Integer.parseInt(scanner.nextLine().trim());

        Course course = findCourseById(courseId);
        if (course == null) throw new InvalidInputException("Course not found!");

        // Immediate enrollment
        enrollments.computeIfAbsent(studentId, k -> new ArrayList<>()).add(course);
        System.out.println("✓ Student enrolled successfully in " + course.getCourseName());
    }

    private static void processEnrollmentAsync() throws InvalidInputException {
        if (students.isEmpty() || courses.isEmpty()) {
            System.out.println("❌ No students or courses available!");
            return;
        }

        viewStudents();
        System.out.print("Enter Student ID: ");
        int studentId = Integer.parseInt(scanner.nextLine().trim());

        Student student = findStudentById(studentId);
        if (student == null) throw new InvalidInputException("Student not found!");

        viewCourses();
        System.out.print("Enter Course ID: ");
        int courseId = Integer.parseInt(scanner.nextLine().trim());

        Course course = findCourseById(courseId);
        if (course == null) throw new InvalidInputException("Course not found!");

        // Asynchronous processing using Thread
        Thread thread = new Thread(new EnrollmentProcessor(student, course, enrollments));
        thread.start();
    }

    private static void viewStudents() {
        if (students.isEmpty()) {
            System.out.println("No students found.");
            return;
        }
        System.out.println("\n--- All Students ---");
        for (Student s : students) {
            System.out.println(s);
        }
    }

    private static void viewCourses() {
        if (courses.isEmpty()) {
            System.out.println("No courses found.");
            return;
        }
        System.out.println("\n--- Available Courses ---");
        for (Course c : courses) {
            System.out.println(c);
        }
    }

    private static void viewEnrollments() {
        if (enrollments.isEmpty()) {
            System.out.println("No enrollments found.");
            return;
        }
        System.out.println("\n--- Enrollments ---");
        for (Map.Entry<Integer, List<Course>> entry : enrollments.entrySet()) {
            Student student = findStudentById(entry.getKey());
            if (student != null) {
                System.out.println("\nStudent: " + student.getName() + " (ID: " + student.getStudentId() + ")");
                System.out.println("Enrolled Courses:");
                for (Course c : entry.getValue()) {
                    System.out.println("   • " + c.getCourseName() + " (₹" + c.getFee() + ")");
                }
            }
        }
    }

    private static Student findStudentById(int id) {
        return students.stream()
                .filter(s -> s.getStudentId() == id)
                .findFirst()
                .orElse(null);
    }

    private static Course findCourseById(int id) {
        return courses.stream()
                .filter(c -> c.getCourseId() == id)
                .findFirst()
                .orElse(null);
    }

    // ====================== FILE HANDLING (Bonus) ======================
    private static void saveAndExit() {
        saveData();
        System.out.println("\nThank you for using the Student Management System!");
        System.exit(0);
    }

    private static void saveData() {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("student_data.dat"))) {
            oos.writeObject(students);
            oos.writeObject(courses);
            oos.writeObject(enrollments);
            System.out.println("Data saved successfully!");
        } catch (IOException e) {
            System.out.println("Warning: Could not save data.");
        }
    }

    @SuppressWarnings("unchecked")
    private static void loadData() {
        File file = new File("student_data.dat");
        if (!file.exists()) return;

        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(file))) {
            students = (List<Student>) ois.readObject();
            courses = (List<Course>) ois.readObject();
            enrollments = (Map<Integer, List<Course>>) ois.readObject();

            // Update counters
            if (!students.isEmpty()) studentCounter = students.stream().mapToInt(Student::getStudentId).max().orElse(0) + 1;
            if (!courses.isEmpty()) courseCounter = courses.stream().mapToInt(Course::getCourseId).max().orElse(0) + 1;

            System.out.println("Previous data loaded successfully!");
        } catch (Exception e) {
            System.out.println("Warning: Could not load previous data.");
        }
    }
}
