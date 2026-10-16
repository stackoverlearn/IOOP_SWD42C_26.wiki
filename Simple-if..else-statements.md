```C#
namespace Example4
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
             
            choice =  char.Parse(Console.ReadLine());

            if ((choice == 'A') || (choice == 'a'))
            {
                Console.WriteLine("Enjoy your burger!");
            }
            else if ((choice == 'B') || (choice == 'b'))
            {
                Console.WriteLine("Enjoy your pizza!");
            }
            else if ((choice == 'C') || (choice == 'c'))
            {
                Console.WriteLine("Enjoy (or maybe not) your salad :(");
            }
            else
            {
                Console.WriteLine("Aren't you hungry? Choose A/B/C!");
            }

            Console.WriteLine("Thank you for your order!");
        }
    }
}
```