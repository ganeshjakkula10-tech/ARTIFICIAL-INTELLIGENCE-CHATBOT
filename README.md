import java.util.*;

public class AIChatbot {

    // Predefined training dataset (FAQ + responses)
    private static HashMap<String, String> knowledgeBase = new HashMap<>();

    // Normalize user input for simple NLP
    public static String normalize(String text) {
        return text.toLowerCase().trim().replaceAll("[^a-zA-Z0-9 ]", "");
    }

    // Load training data
    public static void trainBot() {
        knowledgeBase.put("hello", "Hello! How can I assist you today?");
        knowledgeBase.put("hi", "Hi there! What can I do for you?");
        knowledgeBase.put("how are you", "I'm just code, but I'm functioning perfectly! 😄");

        knowledgeBase.put("what is your name", "I am a Java-based AI Chatbot.");
        knowledgeBase.put("who created you", "I was created as part of a Java AI chatbot project.");

        knowledgeBase.put("bye", "Goodbye! Have a great day!");
        knowledgeBase.put("thank you", "You're welcome! Happy to help.");

        // Academic FAQs
        knowledgeBase.put("what is ai", "AI stands for Artificial Intelligence — machines that can think or learn.");
        knowledgeBase.put("what is machine learning", "Machine Learning is a subset of AI where systems learn from data.");
        knowledgeBase.put("what is nlp", "NLP means Natural Language Processing, used for understanding human language.");
    }

    // Get best response using simple NLP + keyword matching
    public static String getResponse(String userInput) {
        String input = normalize(userInput);

        // Exact matches
        if (knowledgeBase.containsKey(input)) {
            return knowledgeBase.get(input);
        }

        // Keyword based matching
        for (String key : knowledgeBase.keySet()) {
            if (input.contains(key)) {
                return knowledgeBase.get(key);
            }
        }

        // Default fallback
        return "I'm not sure about that. Could you ask something else?";
    }

    public static void startChat() {
        Scanner sc = new Scanner(System.in);
        System.out.println("🤖 AI Chatbot Started! Type 'exit' to quit.");

        while (true) {
            System.out.print("\nYou: ");
            String userText = sc.nextLine();

            if (userText.equalsIgnoreCase("exit")) {
                System.out.println("Bot: Goodbye! 👋");
                break;
            }

            String reply = getResponse(userText);
            System.out.println("Bot: " + reply);
        }
        sc.close();
    }

    public static void main(String[] args) {
        trainBot();
        startChat();
    }
}
