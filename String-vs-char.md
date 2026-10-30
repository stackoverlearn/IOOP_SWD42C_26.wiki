```C#
namespace Example1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            string nameString = "Joe";
            char[] nameCharArray = { 'M', 'a', 'r', 'y' };

            // Try to update the nameCharArray[]
            // Expected: We are allowed to update any element
            // inside of a char[].
            // nameCharArray[3] = 'i';
            nameCharArray[nameCharArray.Length - 1] = 'i';

            Console.WriteLine();
            foreach (char element in nameCharArray)
            {
                Console.Write(element);
            }


            // Try to update any character in nameString
            // Expected: We are NOT allowed to update a specific
            // element. DO NOT CONFUSE WITH UPDATING THE ENTIRE
            // VARIABLE (i.e. Reassigning the value of nameString)
            // nameString[nameString.Length - 1] = 's';

            // This proved that strings are IMMUTABLE
        }
    }
}
 
```