```C#
namespace Example5
{
    internal class Program
    {
        static void Main(string[] args)
        {
            char choice;

            Console.WriteLine("Main Menu");
            Console.WriteLine("=-=-=-=-=");
            Console.WriteLine();
            Console.WriteLine("A. \t Burger");
            Console.WriteLine("B. \t Pizza");
            Console.WriteLine("C. \t Salad");
            Console.Write("Enter your choice: ");

            choice = char.Parse(Console.ReadLine());

            switch (choice)
            {
                case 'A' or 'a':
                    Console.WriteLine("Enjoy your Burger!");
                    break;
                case 'B' or 'b':
                    Console.WriteLine("Enjoy your Pizza!");
                    break;
                case 'C' or 'c':
                    Console.WriteLine("Enjoy your Salad!");
                    break;
                default:
                    Console.WriteLine("Please choose a valid option (A/B/C)");
                    break;
            }
        }
    }
}
```