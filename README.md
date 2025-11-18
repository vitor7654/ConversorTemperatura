import java.util.Scanner;

public class ConversorTemperatura {

    public static void main(String[] args) {
        // 1. Solicitar a temperatura em Celsius ao usuário
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite a temperatura em graus Celsius (°C): ");
        double celsius = scanner.nextDouble();

        // 2. Realizar a conversão para Fahrenheit e Kelvin
        // Fórmula: °F = (°C × 9/5) + 32
        double fahrenheit = (celsius * 9/5) + 32;
        // Fórmula: K = °C + 273.15
        double kelvin = celsius + 273.15;

        // 3. Exibir os resultados
        System.out.println("\n--- Conversão de Temperatura ---");
        System.out.println("Temperatura em Celsius: " + celsius + " °C");
        System.out.println("Temperatura em Fahrenheit: " + fahrenheit + " °F");
        System.out.println("Temperatura em Kelvin: " + kelvin + " K");

        scanner.close();
    }
}
