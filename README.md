# BIT1123 – Object-Oriented Programming (Java) Tutorials

## Student information
- **Student name:** Mohammed Badr Eldin
- **Student ID:** 202502010003
- **Course:** BIT1123 – Object-Oriented Programming
- **Programme:** BIT
- **Class code:** [Add your class code]

## Course description
This course introduces Java programming and object-oriented programming concepts. The tutorial activities practise basic Java syntax, classes and objects, inheritance, encapsulation, abstraction, collections, and file handling.

## Repository structure
```text
BIT1123_OOP_Assignment/
├── tutorial_1/
│   ├── HelloWorld.java
│   └── StudentGrade.java
├── tutorial_2/
│   ├── Main.java
│   └── Student.java
├── tutorial_3-4/
│   ├── Main.java
│   ├── Person.java
│   ├── Student.java
│   └── Lecturer.java
├── week_5/
│   ├── Main.java
│   ├── Student.java
│   └── documentation.txt
├── week_6/
│   ├── Main.java
│   ├── Employee.java
│   └── Lecturer.java
├── week_7/
│   ├── Main.java
│   ├── Appliance.java
│   ├── WashingMachine.java
│   └── Refrigerator.java
├── week_8-9/
│   └── Main.java
├── myreport.pdf
└── README.md
```

## Tutorial summary
| Tutorial | Main topic | What the activity practises |
|---|---|---|
| Week 1 | Getting started with GitHub Codespaces | Creating a repository, README, Java files, and using Git |
| Week 2 | Coding in Java | Creating a `Student` class, constructor, methods, and an object |
| Weeks 3–4 | Person, Student, and Lecturer | Inheritance and method overriding |
| Week 5 | Student Information System | Encapsulation, private fields, getters, and setters |
| Week 6 | Employee and Lecturer | Inheritance, constructors, and adding a department |
| Week 7 | Smart Home Appliance Management | Abstract classes and different appliance implementations |
| Weeks 8–9 | To-Do List | `ArrayList`, saving tasks to a file, and loading tasks from a file |

The supplied worksheet also includes a short Programming Quiz Battle question asking which Java keyword creates an object. The answer is `new`.

## Technologies and tools
- Java
- JDK
- Git and GitHub
- GitHub Codespaces or a Java IDE (for example, IntelliJ IDEA)
- Terminal / command line

## How to run the projects
Open a terminal in the folder of the tutorial you want to run. Compile the Java files and then run the `Main` class. For example:

```bash
cd tutorial_2
javac Main.java Student.java
java Main
```

For Week 1:
```bash
cd tutorial_1
javac HelloWorld.java
java HelloWorld
```

For Weeks 3–4:
```bash
cd tutorial_3-4
javac *.java
java Main
```

For Week 5:
```bash
cd week_5
javac *.java
java Main
```

For Week 6:
```bash
cd week_6
javac *.java
java Main
```

For Week 7:
```bash
cd week_7
javac *.java
java Main
```

For Weeks 8–9:
```bash
cd week_8-9
javac Main.java
java Main
```
The Week 8–9 program creates `task.txt` in its working directory after tasks are entered.

## Git common command line (Terminal Usage)
```bash
git init
git status
git add file_name
git add .
git commit -m "Add tutorial files"
git push
```
- `git init` initializes a local Git repository.
- `git status` checks the current repository status.
- `git add file_name` stages one file.
- `git add .` stages all changed files in the current directory.
- `git commit -m "message"` records staged changes with a message.
- `git push` uploads committed changes to the remote GitHub repository.

If the GitHub repository has already been created and cloned, do not run `git init` again unnecessarily. Make sure a remote repository is configured before using `git push`.

## Reflection summary
These tutorial activities helped me practise writing Java programs and understand how object-oriented programming is organised. I learned to create classes and objects, use constructors and methods, protect data with encapsulation, and reuse code through inheritance. I also practised abstract classes, collections, and file input/output. The activities showed me how Git and GitHub can be used to organise and submit programming work. I still need to run each program in my own development environment, check the output, and make improvements where necessary.

## AI use and academic responsibility
AI assistance was used to help draft and explain parts of the Java examples, README, and report based on the supplied tutorial worksheet. The student must review the code, compile and test it, understand the logic, make any required personal changes, and follow the lecturer's AI declaration instructions before submission.
