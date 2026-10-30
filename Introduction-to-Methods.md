```C#

namespace Example1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            HelloWorld();
            Console.WriteLine("Sum of two numbers:");
            Console.WriteLine("-------------------");
            Console.WriteLine();
            Console.WriteLine("Enter 10p to continue");
            Console.WriteLine();

            Console.Write("Enter your name: ");
            string userName = Console.ReadLine();

            Console.Write("Enter first number: ");
            int userNum1 = int.Parse(Console.ReadLine());
            Console.Write("Enter second number: ");
            int userNum2 = int.Parse(Console.ReadLine());

            Console.WriteLine();

            int sum = SumNumbers(userNum1, userNum2, userName);
            Console.WriteLine($"Hello {userName}. The sum of {userNum1} and {userNum2} is {sum}");

        }

        private static void HelloWorld()
        {
            Console.WriteLine("Hello World!");
        }

        private static int SumNumbers(int num1, int num2, string name)
        {
            return num1 + num2;
        }
    }
}
 
```