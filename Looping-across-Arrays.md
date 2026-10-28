```C#
namespace Example1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // Create a 4 element array
            // that stores a list of cars
            string[] carsArray = new string[4]; // Create a 4 element empty array
            carsArray[0] = "Toyota";
            carsArray[1] = "BMW";
            carsArray[2] = "Mazda";
            carsArray[3] = "Polo";

            // Create and assign a 4 element array in one go
            string[] anotherCarsArray = { "Fiat", "VW", "Lamborghini", "Bugatti" };

            Console.WriteLine($"First Car: {carsArray[0]}");
            Console.WriteLine($"Second Car: {carsArray[1]}");
            Console.WriteLine("Replace first car with Ferrari");
            carsArray[0] = "Ferrari";
            Console.WriteLine($"First Car updated: {carsArray[0]}");

            Console.WriteLine();
            // Length of array is Array.Length (length = 4 in this case)
            Console.WriteLine($"The length of carsArray[] is {carsArray.Length}");

            Console.WriteLine();

            // Exercise 1
            // Iterate from i = 0, 1, 2, 3
            Console.WriteLine("Array looped with for:");
            for (int i = 0; i < carsArray.Length; i++)
            {
                Console.WriteLine($"Car {i + 1}: {carsArray[i]}");
            }

            Console.WriteLine();

            // Exercise 2
            // Iterate in reverse (from i = 3, 2, 1, 0)
            Console.WriteLine("Array in reverse:");
            for (int i = carsArray.Length - 1; i >=0; i--)
            {
                Console.WriteLine($"Car {i + 1}: {carsArray[i]}");
            }

            // Exercise 3
            // Loop both carsArray and anotherCarsArray
            // Expected output to be:
            // Toyota or Ferrari?
            // BMW or VW?
            // Mazda or Lambo?
            Console.WriteLine();
            Console.WriteLine("Compare vehicles");
            for (int i = 0; i < carsArray.Length; i++)
            {
                Console.WriteLine($"{carsArray[i]} or {anotherCarsArray[i]}?");
            }

            Console.WriteLine();
            Console.WriteLine("Looping the carsArray[] using foreach loop...");
            foreach (string car in carsArray)
            {
                Console.WriteLine($"{car}");
            }

        }
    }
}
 
```