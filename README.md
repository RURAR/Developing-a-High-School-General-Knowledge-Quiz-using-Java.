# Developing-a-High-School-General-Knowledge-Quiz-using-Java.
import java.util.*;
public class Main {
    static class Question {
        String prompt;
        String[] options;
        char answer;
        Question(String prompt, String[] options, char answer) {
            this.prompt = prompt;
            this.options = options;
            this.answer = Character.toUpperCase(answer);
        }
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        List<Question> bank = buildQuestionBank();
        Collections.shuffle(bank);
        System.out.println("\n=== GK Quiz (5 Questions) ===\n");
        int score = 0;
        for (int i = 0; i < bank.size(); i++) {
            Question q = bank.get(i);
            System.out.println("Question " + (i + 1));
            System.out.println(q.prompt);
            char label = 'A';
            for (String opt : q.options) {
                System.out.println(label + ") " + opt);
                label++;
            }

            char user = getUserAnswer(sc);
            if (user == q.answer) {
                System.out.println("Correct!\n");
                score++;
            } else {
                System.out.println("Wrong! Correct answer: " + q.answer + "\n");
            }
        }
        System.out.println("Quiz Finished!");
        System.out.println("Score: " + score + " out of 5");
        double percent = (score * 100.0) / 5;
        System.out.println("Percentage: " + percent + "%");
        System.out.println("Grade: " + grade(percent));
        sc.close();
    }
    private static List<Question> buildQuestionBank() {
        List<Question> q = new ArrayList<>();
        q.add(new Question(
                "Which planet is known as the Red Planet?",
                new String[]{"Venus", "Mars", "Jupiter", "Mercury"},
                'B'
        ));
        q.add(new Question(
                "What is the capital of France?",
                new String[]{"Rome", "Berlin", "Paris", "Madrid"},
                'C'
        ));

        q.add(new Question(
                "What is H2O?",
                new String[]{"Salt", "Oxygen", "Water", "Hydrogen"},
                'C'
        ));
        q.add(new Question(
                "Who is Father of Nation of Bangladesh?",
                new String[]{"Ziaur Rahman", "Sheikh Mujibur Rahman", "Jinnah", "Hasina"},
                'B'
        ));
        q.add(new Question(
                "CPU stands for?",
                new String[]{"Central Process Unit", "Central Processing Unit", "Control Unit", "Computer Unit"},
                'B'
        ));
        return q;
    }
    private static char getUserAnswer(Scanner sc) {
        while (true) {
            System.out.print("Your answer (A/B/C/D): ");
            char ch = Character.toUpperCase(sc.next().charAt(0));
            if (ch >= 'A' && ch <= 'D')
                return ch;
            System.out.println("Invalid input!");
        }
    }

    private static String grade(double p) {
        if (p >= 80) return "A";
        if (p >= 60) return "B";
        if (p >= 40) return "C";
        return "F";
    }
}
