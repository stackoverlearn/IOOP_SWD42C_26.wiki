```C#
namespace Example5
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Random rnd = new Random();
            char choice;

            do
            {
                Console.WriteLine("Press 'r/R' to roll and 'x/X' to exit");
                // Convert user input to a lower cased character
                choice = char.ToLower(char.Parse(Console.ReadLine()));

                switch (choice)
                {
                    case 'r':
                        int dice = rnd.Next(1, 7);
                        Console.WriteLine($"You rolled {dice}");
                        break;
                    case 'x':
                        Console.WriteLine("Exiting...");
                        break;
                    default:
                        Console.WriteLine("Invalid input. Press 'r' or 'x'");
                        break;
                }

                Console.WriteLine();

            } while (choice != 'x');

            Console.WriteLine("Thank you for playing!");
        }
    }
}
```