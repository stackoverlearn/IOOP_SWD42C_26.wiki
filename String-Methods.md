```C#
namespace Example2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter your name: ");
            string name = Console.ReadLine();

            // Uppercase the name
            string nameUpper = name.ToUpper();

            // Lowercase the name
            string nameLower = name.ToLower();

            Console.WriteLine($"Your name is {name}");
            Console.WriteLine($"In uppercase {nameUpper}");
            Console.WriteLine($"In lowercase {nameLower}");

            Console.WriteLine($"The first character of your name is {name[0]}");

            // Part 2
            Console.WriteLine();

            Console.Write($"Enter char to search in {name}: ");
            char charSearch = char.Parse(Console.ReadLine());

            // charIndex will hold the index of the character found in the 
            // string. If not found, charIndex is -1
            // Example if charSearch is 'o' and name is 'Joe'
            // -> charIndex is 1

            int charIndex = name.IndexOf(charSearch);

            // If charIndex is not -1 -> the character was found in the name
            // Otherwise not found
            if (charIndex == -1)
            {
                Console.WriteLine($"Character {charSearch} not found inside {name}");
            } else
            {
                Console.WriteLine($"Character {charSearch} was found at position {charIndex + 1}");
            }

            // Part 3
            Console.Write($"Enter a name with trailing and leading spaces: ");
            // Example: "   James   "
            string nameWithSpaces = Console.ReadLine();
            string nameTrimmed = nameWithSpaces.Trim();

            Console.WriteLine($"You have input: {nameWithSpaces}");
            Console.WriteLine($"Trimmed version: {nameTrimmed}");
        }
    }
}
 ```