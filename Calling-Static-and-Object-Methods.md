```C#
namespace Example2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // Example 1: Calling static method
            Console.WriteLine("Call a method using static");

            Console.Write("Enter first number: ");
            int userNum1 = int.Parse(Console.ReadLine());
            Console.Write("Enter second number: ");
            int userNum2 = int.Parse(Console.ReadLine());
            int sum = AddTwoNumbers(userNum1, userNum2);
            Console.WriteLine($"The sum of {userNum1} and {userNum2} is {sum}");

            Console.WriteLine();

            Console.WriteLine("Call a method from a different class");
            // Example 2: Calling a method from a different class
            Greeting myGreeting = new Greeting();
            myGreeting.SayHello();
        }

        // Example1 : Call function as a static method
        // This allows us to call the method from anywhere
        // inside the app
        private static int AddTwoNumbers(int num1, int num2)
        {
            return num1 + num2;
        }
    }

    class Greeting
    {
        public void SayHello()
        {
            Console.WriteLine("Hello I am an alien from Greeting class!");
        }
    }
}
 
```