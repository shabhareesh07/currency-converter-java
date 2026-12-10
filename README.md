import java.util.Scanner;
import java.util.HashMap;
import java.util.Map;

/**
 * A simple Currency Converter project for GitHub.
 * This application allows users to convert between different currencies 
 * using a set of pre-defined exchange rates.
 */
public class CurrencyConverter {

    private static final Map<String, Double> exchangeRates = new HashMap<>();

    static {
        // Exchange rates relative to 1 USD (Base)
        exchangeRates.put("USD", 1.0);
        exchangeRates.put("EUR", 0.92);
        exchangeRates.put("GBP", 0.79);
        exchangeRates.put("JPY", 151.62);
        exchangeRates.put("INR", 83.29);
        exchangeRates.put("CAD", 1.35);
        exchangeRates.put("AUD", 1.52);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("--- Welcome to the Java Currency Converter ---");
        displayAvailableCurrencies();

        try {
            System.out.print("\nEnter the currency code to convert FROM (e.g., USD): ");
            String fromCurrency = scanner.next().toUpperCase();

            System.out.print("Enter the currency code to convert TO (e.g., EUR): ");
            String toCurrency = scanner.next().toUpperCase();

            if (!exchangeRates.containsKey(fromCurrency) || !exchangeRates.containsKey(toCurrency)) {
                System.out.println("Error: One or both currency codes are invalid.");
                return;
            }

            System.out.print("Enter the amount to convert: ");
            double amount = scanner.nextDouble();

            if (amount < 0) {
                System.out.println("Error: Amount cannot be negative.");
                return;
            }

            double convertedAmount = convert(fromCurrency, toCurrency, amount);
            System.out.printf("\nResult: %.2f %s = %.2f %s%n", amount, fromCurrency, convertedAmount, toCurrency);

        } catch (Exception e) {
            System.out.println("Error: Invalid input. Please enter numerical values for the amount.");
        } finally {
            scanner.close();
            System.out.println("\nThank you for using the Currency Converter!");
        }
    }

    private static void displayAvailableCurrencies() {
        System.out.println("Supported Currencies: " + String.join(", ", exchangeRates.keySet()));
    }

    private static double convert(String from, String to, double amount) {
        // Convert source currency to USD, then USD to target currency
        double amountInUsd = amount / exchangeRates.get(from);
        return amountInUsd * exchangeRates.get(to);
    }
}
